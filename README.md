# oddball-code-challenge-repo-1773175109929-bergman-devops

# Coding Challenge

## Problem Description
Hello Josh, this coding challenge is designed for the Devops position you are applying for. The challenge is set at an intermediate level and will test your skills in managing AWS resources using Terraform.

## Requirements
1. You will be provided with starter files that define an AWS infrastructure using Terraform.
2. Your task is to identify and fix the issues in the provided starter files to successfully create an S3 bucket and an EC2 instance.
3. Ensure that the resources are properly configured to allow public access to the S3 bucket.
4. Document any changes you make and explain how you resolved the issues.

## Technical Specifications  
- Use Terraform version 1.0 or higher.
- The AWS provider should be configured to use your own AWS account credentials.
- Ensure the S3 bucket name is globally unique.
- The EC2 instance should be of type `t2.micro` and use the Amazon Linux 2 AMI.

## Starter Files

### File 1: `main.tf`
```hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_s3_bucket" "my_bucket" {
  bucket = "my-unique-bucket-name"
  acl    = "public-read"
}

resource "aws_instance" "my_instance" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t2.micro"

  tags = {
    Name = "MyDevOpsInstance"
  }
}
```

### File 2: `variables.tf`  
```hcl
variable "bucket_name" {
  description = "The name of the S3 bucket"
  type        = string
  default     = "my-unique-bucket-name"
}

variable "instance_type" {
  description = "Type of EC2 instance"
  type        = string
  default     = "t2.micro"
}
```

### File 3: `outputs.tf`
```hcl
output "bucket_url" {
  value = aws_s3_bucket.my_bucket.website_endpoint
}

output "instance_public_ip" {
  value = aws_instance.my_instance.public_ip
}
```

## Sample Data (if applicable)
No additional sample data is required for this challenge.

## Evaluation Criteria
- Successful creation of the S3 bucket and EC2 instance.
- Correct configuration settings for both resources.
- Quality and clarity of documentation on the changes made.
- Understanding of AWS services and Terraform syntax.

## Submission Instructions
Please submit your updated Terraform files (`main.tf`, `variables.tf`, `outputs.tf`) in a zip file format. Ensure your code can be executed to create the resources as specified.