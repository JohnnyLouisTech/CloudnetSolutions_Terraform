# CloudnetSolutions – Secure AWS S3 Bucket with Terraform

Provisioning a private Amazon S3 bucket with Terraform (Infrastructure as Code). The bucket is locked down by default with an S3 Public Access Block, so it can't be exposed through ACLs or bucket policies.

## Architecture
![S3 Terraform Diagram](images/S3_Terraform_Diagram.jpeg)

## What This Deploys
| Resource | Purpose |
|---|---|
| `aws_s3_bucket.my_bucket` | S3 bucket `cloudnetsolutions-terraform-johnnylouis` in `us-east-1` |
| `aws_s3_bucket_public_access_block` | Blocks all public access to the bucket |

### Security Controls
| Setting | Value | Effect |
|---|---|---|
| `block_public_acls` | `true` | Rejects new public ACLs |
| `ignore_public_acls` | `true` | Ignores any existing public ACLs |
| `block_public_policy` | `true` | Rejects bucket policies that grant public access |
| `restrict_public_buckets` | `true` | Limits access to AWS principals and the bucket owner |

## Tools Used
- Terraform
- AWS CLI
- Amazon S3
- Git / GitHub

## Prerequisites
- AWS account with an IAM user that has S3 permissions
- AWS CLI installed and configured (`aws configure`)
- Terraform installed

## Steps

### 1. Configure the AWS CLI
Credentials are kept in the local AWS CLI profile. They are never hard-coded in Terraform.

![AWS CLI](images/AWS_Cli.png)

### 2. Project setup
![Terraform Setup](images/terraform_setup.png)

### 3. Initialize Terraform
```bash
terraform init
```
![Terraform Init](images/terraform_init.png)

### 4. Preview the changes
```bash
terraform plan
```
![Terraform Plan](images/terraform_plan.png)

### 5. Apply the configuration
```bash
terraform apply
```
![Terraform Apply](images/terraform_apply.png)

### 6. Verify: the bucket was created with public access blocked
![S3 Bucket Created](images/s3_bucket_created.png)

## Configuration
```hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_s3_bucket" "my_bucket" {
  bucket = "cloudnetsolutions-terraform-johnnylouis"
}

resource "aws_s3_bucket_public_access_block" "my_bucket_public_access_block" {
  bucket = aws_s3_bucket.my_bucket.id

  block_public_acls       = true
  ignore_public_acls      = true
  block_public_policy     = true
  restrict_public_buckets = true
}
```

## Cleanup
To avoid charges, delete the resources when you're done:
```bash
terraform destroy
```

## Key Takeaways
- Infrastructure as Code makes deployments repeatable and version-controlled
- Least-privilege defaults: the bucket is private from creation
- State files and credentials are excluded from version control with `.gitignore`

## Author
**Johnny Louis**: IAM & Cloud Security Engineer
[GitHub](https://github.com/JohnnyLouisTech) · [LinkedIn](https://linkedin.com/in/johnnylouis)
