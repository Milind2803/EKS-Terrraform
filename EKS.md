```
###############################################################################
# main.tf – EKS cluster + separate EC2 management instance | ap-south-1
###############################################################################

terraform {
  required_version = ">= 1.6.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.50"
    }
  }
}

provider "aws" {
  region = "ap-south-1"
}

###############################################################################
# Data – default VPC & subnets
###############################################################################

data "aws_vpc" "default" {
  default = true
}

data "aws_subnets" "default" {
  filter {
    name   = "vpc-id"
    values = [data.aws_vpc.default.id]
  }
}

data "aws_ami" "amazon_linux_2023" {
  most_recent = true
  owners      = ["amazon"]

  filter {
    name   = "name"
    values = ["al2023-ami-*-x86_64"]
  }

  filter {
    name   = "virtualization-type"
    values = ["hvm"]
  }
}

###############################################################################
# IAM – EKS Cluster role
###############################################################################

resource "aws_iam_role" "eks_cluster" {
  name = "cluster-eks-cluster-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "eks.amazonaws.com" }
      Action    = "sts:AssumeRole"
    }]
  })
}

resource "aws_iam_role_policy_attachment" "eks_cluster_policy" {
  role       = aws_iam_role.eks_cluster.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKSClusterPolicy"
}

resource "aws_iam_role_policy_attachment" "eks_vpc_resource_controller" {
  role       = aws_iam_role.eks_cluster.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKSVPCResourceController"
}

###############################################################################
# IAM – Node group role
###############################################################################

resource "aws_iam_role" "eks_nodes" {
  name = "cluster-eks-node-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "ec2.amazonaws.com" }
      Action    = "sts:AssumeRole"
    }]
  })
}

resource "aws_iam_role_policy_attachment" "eks_worker_node" {
  role       = aws_iam_role.eks_nodes.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKSWorkerNodePolicy"
}

resource "aws_iam_role_policy_attachment" "eks_cni" {
  role       = aws_iam_role.eks_nodes.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKS_CNI_Policy"
}

resource "aws_iam_role_policy_attachment" "eks_ecr_readonly" {
  role       = aws_iam_role.eks_nodes.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryReadOnly"
}

###############################################################################
# IAM – EC2 management instance role (needs EKS + EC2 describe access)
###############################################################################

resource "aws_iam_role" "mgmt_instance" {
  name = "cluster-mgmt-instance-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "ec2.amazonaws.com" }
      Action    = "sts:AssumeRole"
    }]
  })
}

resource "aws_iam_role_policy_attachment" "mgmt_eks_full" {
  role       = aws_iam_role.mgmt_instance.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKSClusterPolicy"
}

resource "aws_iam_role_policy_attachment" "mgmt_ssm" {
  role       = aws_iam_role.mgmt_instance.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore"
}

resource "aws_iam_instance_profile" "mgmt_instance" {
  name = "cluster-mgmt-instance-profile"
  role = aws_iam_role.mgmt_instance.name
}

###############################################################################
# Security group – management EC2 instance (outbound only; use SSM for access)
###############################################################################

resource "aws_security_group" "mgmt_instance" {
  name        = "cluster-mgmt-instance-sg"
  description = "Management instance – outbound only"
  vpc_id      = data.aws_vpc.default.id

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name      = "cluster-mgmt-instance-sg"
    ManagedBy = "terraform"
  }
}

###############################################################################
# EKS Cluster
###############################################################################

resource "aws_eks_cluster" "cluster" {
  name     = "cluster"
  version  = "1.30"
  role_arn = aws_iam_role.eks_cluster.arn

  vpc_config {
    subnet_ids             = data.aws_subnets.default.ids
    endpoint_public_access = true
  }

  depends_on = [
    aws_iam_role_policy_attachment.eks_cluster_policy,
    aws_iam_role_policy_attachment.eks_vpc_resource_controller,
  ]

  tags = {
    Name      = "cluster"
    ManagedBy = "terraform"
  }
}

###############################################################################
# EKS Node group – worker nodes (c7i-flex.large)
###############################################################################

resource "aws_eks_node_group" "workers" {
  cluster_name    = aws_eks_cluster.cluster.name
  node_group_name = "workers"
  node_role_arn   = aws_iam_role.eks_nodes.arn
  subnet_ids      = data.aws_subnets.default.ids
  instance_types  = ["c7i-flex.large"]

  scaling_config {
    desired_size = 2
    min_size     = 2
    max_size     = 2
  }

  labels = {
    role = "worker"
  }

  depends_on = [
    aws_iam_role_policy_attachment.eks_worker_node,
    aws_iam_role_policy_attachment.eks_cni,
    aws_iam_role_policy_attachment.eks_ecr_readonly,
  ]

  tags = {
    Name      = "cluster-workers"
    ManagedBy = "terraform"
  }
}

###############################################################################
# EC2 – Separate management instance with AWS CLI, Terraform & kubectl
###############################################################################

resource "aws_instance" "mgmt" {
  ami                    = data.aws_ami.amazon_linux_2023.id
  instance_type          = "c7i-flex.large"
  subnet_id              = tolist(data.aws_subnets.default.ids)[0]
  iam_instance_profile   = aws_iam_instance_profile.mgmt_instance.name
  vpc_security_group_ids = [aws_security_group.mgmt_instance.id]

  # Root volume – 30 GB to accommodate tooling
  root_block_device {
    volume_size = 30
    volume_type = "gp3"
  }

  user_data = <<-EOT
    #!/bin/bash
    set -euxo pipefail

    # ---------- System update ----------
    dnf update -y

    # ---------- AWS CLI v2 ----------
    curl -fsSL "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o /tmp/awscliv2.zip
    unzip -q /tmp/awscliv2.zip -d /tmp/awscliv2
    /tmp/awscliv2/aws/install --update
    aws --version

    # ---------- Terraform ----------
    TERRAFORM_VERSION="1.8.5"
    curl -fsSL "https://releases.hashicorp.com/terraform/${TERRAFORM_VERSION}/terraform_${TERRAFORM_VERSION}_linux_amd64.zip" \
      -o /tmp/terraform.zip
    unzip -q /tmp/terraform.zip -d /tmp/terraform_bin
    mv /tmp/terraform_bin/terraform /usr/local/bin/terraform
    chmod +x /usr/local/bin/terraform
    terraform version

    # ---------- kubectl ----------
    KUBECTL_VERSION="$(curl -fsSL https://dl.k8s.io/release/stable.txt)"
    curl -fsSL "https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/amd64/kubectl" -o /usr/local/bin/kubectl
    chmod +x /usr/local/bin/kubectl
    kubectl version --client

    # ---------- Configure kubectl for the EKS cluster ----------
    aws eks update-kubeconfig --region ap-south-1 --name cluster
  EOT

  tags = {
    Name      = "cluster-mgmt-instance"
    ManagedBy = "terraform"
  }
}

###############################################################################
# Outputs
###############################################################################

output "cluster_name" {
  value = aws_eks_cluster.cluster.name
}

output "cluster_endpoint" {
  value = aws_eks_cluster.cluster.endpoint
}

output "mgmt_instance_id" {
  value = aws_instance.mgmt.id
}

output "configure_kubectl_cmd" {
  value = "aws eks update-kubeconfig --region ap-south-1 --name cluster"
}
```
