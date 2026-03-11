# Connect to EC2
ssh -i key.pem ubuntu@your-ec2-public-ip

# Update packages
sudo apt update

# Install AWS CLI
sudo apt install awscli -y

# Check AWS CLI version
aws --version

# Check IAM role attached to EC2
curl http://169.254.169.254/latest/meta-data/iam/security-credentials/

# Create a sample file
echo "Hello from EC2 instance" > testfile.txt

# Upload file to S3 bucket
aws s3 cp testfile.txt s3://your-bucket-name/

# List files in S3 bucket
aws s3 ls s3://your-bucket-name/

# Download file from S3
aws s3 cp s3://your-bucket-name/testfile.txt .

# Delete file from S3
aws s3 rm s3://your-bucket-name/testfile.txt