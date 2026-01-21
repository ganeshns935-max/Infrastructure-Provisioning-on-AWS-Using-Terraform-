# Infrastructure Provisioning on AWS Using Terraform

## Project Overview
This project demonstrates automated infrastructure provisioning on AWS using Terraform (Infrastructure as Code). The goal is to create repeatable, reliable, and consistent cloud resources while reducing manual configuration and deployment errors.

## Technologies Used
- Terraform (Infrastructure as Code)
- AWS EC2
- AWS VPC and Security Groups
- IAM
- Git (Version Control)
- Linux

## What Was Implemented
- Automated provisioning of AWS EC2 instances using Terraform
- Created reusable Terraform configurations for infrastructure deployment
- Managed infrastructure lifecycle using terraform init, plan, and apply
- Used version-controlled IaC to improve reliability and consistency

## Key Benefits
- Faster infrastructure provisioning
- Reduced manual errors
- Consistent and repeatable deployments
- Improved understanding of Infrastructure as Code concepts

## Learning Outcome
- Hands-on experience with Terraform and AWS
- Practical understanding of Infrastructure as Code (IaC)
- Experience managing cloud infrastructure using code

Practical Steps – Terraform EC2 Infrastructure (USE THIS)
Step 1: Install Required Tools

Installed Terraform on local machine
Configured AWS CLI
Set up AWS credentials using IAM user
aws configure

Step 2: Create Terraform Project Structure

Created separate Terraform files for better organization:
provider.tf
variables.tf
terraform.tfvars

Step 3: Define AWS Provider

provider "aws" {
  region = var.aws_region
}

Step 4: Declare Variables

variable "ami_id" {
  description = "AMI ID for the EC2 instance"
  type        = string
}

variable "instance_type" {
  description = "EC2 instance type"
  type        = string
}

Step 5: Assin the values

ami_id         = "ami-0f5ee92e2d63afc18"
instance_type = "t2.micro"


Step 6: Initialize Terraform
Initialized Terraform to download required providers
terrafoem init

Step 7: Review Execution Plan
Verified planned resources before deployment
terraform plan

Step 8: Apply Configuration
Created AWS infrastructure automatically
terraform apply

Step 9: Verify Infrastructure
Verified EC2 instance in AWS Console
Connected to instance using SSH
Checked public IP from Terraform outputs



