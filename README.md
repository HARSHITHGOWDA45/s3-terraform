# Terraform S3 Bucket Project

This project creates an AWS S3 bucket using Terraform with best practice configuration.

## Features

- S3 bucket creation
- Versioning enabled
- Server-side encryption enabled
- Public access blocked
- Reusable Terraform module structure

## Project Structure

terraform-s3/
├── main.tf
├── variables.tf
├── outputs.tf
├── terraform.tfvars
├── provider.tf
├── versions.tf
├── .gitignore
└── modules/
    └── s3/
        ├── main.tf
        ├── variables.tf
        └── outputs.tf

## Prerequisites

- AWS account
- Terraform installed
- AWS CLI configured

## Commands

### Initialize Terraform

terraform init

### Check execution plan

terraform plan

### Apply configuration

terraform apply

### Destroy resources

terraform destroy

## Variables

Example `terraform.tfvars`:

```hcl
aws_region  = "us-east-1"
bucket_name = "your-unique-bucket-name"
environment = "dev"
