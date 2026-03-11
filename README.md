# AWS S3 Access from EC2 using IAM Role

## Project Overview
This project demonstrates how to securely access an Amazon S3 bucket from an EC2 instance using an IAM Role instead of access keys.

The EC2 instance is assigned an IAM Role with permissions to read and upload objects to the S3 bucket.

## Services Used
- Amazon EC2
- Amazon S3
- AWS IAM
- AWS CLI

## Architecture
EC2 Instance → IAM Role → S3 Bucket

The EC2 instance uses the IAM role to interact with the S3 bucket securely.

## Steps Performed

### 1. Create S3 Bucket
Create a new S3 bucket to store files.

### 2. Create IAM Role
Create an IAM Role with the following permissions:
- AmazonS3ReadOnlyAccess
- PutObject permission

### 3. Attach Role to EC2
Attach the IAM Role to the EC2 instance during launch.

### 4. Connect to EC2
SSH into the EC2 instance.

### 5. Install AWS CLI
Install AWS CLI to interact with AWS services.

### 6. Upload File to S3
Use AWS CLI to upload files from EC2 to the S3 bucket.

## Benefits
- No need to store AWS access keys
- Secure access using IAM Role
- Best practice for AWS resource access

## Commands Used
See `commands.txt` for the complete command list.

## Outcome
Successfully accessed S3 bucket from EC2 and uploaded files using IAM Role authentication.

## Author
Sahil Dhiman