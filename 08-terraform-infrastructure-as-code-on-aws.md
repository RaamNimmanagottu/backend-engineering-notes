# Terraform: Infrastructure as Code on AWS

Clicking through the AWS console doesn't scale and can't be reviewed. With Terraform, infrastructure is code — versioned, reviewed, and repeatable across environments.

## Project layout

~~~text
infra/
├── main.tf
├── variables.tf
├── outputs.tf
├── versions.tf
└── envs/
    ├── dev.tfvars
    └── prod.tfvars
~~~

## Provider and remote state

~~~hcl
terraform {
  required_version = ">= 1.6"
  required_providers {
    aws = { source = "hashicorp/aws", version = "~> 5.0" }
  }
  backend "s3" {
    bucket         = "my-terraform-state"
    key            = "monitoring-app/terraform.tfstate"
    region         = "ap-south-1"
    dynamodb_table = "terraform-locks"
    encrypt        = true
  }
}

provider "aws" {
  region = var.region
}
~~~

> Remote state in S3 with DynamoDB locking lets a whole team work safely.

## Variables

~~~hcl
variable "region"      { default = "ap-south-1" }
variable "environment" { type = string }
variable "db_password" {
  type      = string
  sensitive = true
}
~~~

## Resources: S3 bucket and RDS

~~~hcl
resource "aws_s3_bucket" "documents" {
  bucket = "monitoring-docs-${var.environment}"
}

resource "aws_s3_bucket_public_access_block" "documents" {
  bucket                  = aws_s3_bucket.documents.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}
~~~

~~~hcl
resource "aws_db_instance" "main" {
  identifier          = "monitoring-db"
  engine              = "postgres"
  engine_version      = "16"
  instance_class      = "db.t3.medium"
  allocated_storage   = 50
  username            = "app"
  password            = var.db_password
  multi_az            = var.environment == "prod"
  skip_final_snapshot = var.environment != "prod"
  publicly_accessible = false
}

output "db_endpoint" {
  value = aws_db_instance.main.endpoint
}
~~~

## The workflow

~~~bash
terraform init
terraform fmt && terraform validate
terraform plan  -var-file=envs/dev.tfvars
terraform apply -var-file=envs/dev.tfvars
~~~

Always review **plan** output before **apply** — it shows exactly what will be created, changed, or destroyed.

## Best practices

- Use **modules** for repeated patterns (VPC, RDS, ECS service)
- Never commit secrets or .tfstate files
- Run plan in CI on every pull request
- Tag every resource with environment and owner

---
*Part of my [Backend Engineering Notes](./README.md) series.*
