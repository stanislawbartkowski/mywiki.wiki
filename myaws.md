# Useful aws cli commands
| Command | Description | Example
| -- | -- | -- |
| aws configure | Configure access keys and Default region

# Display availability zones in the default location
```
aws ec2 describe-availability-zones --query "AvailabilityZones[*].{"RegionName":RegionName,"ZoneName":ZoneName}" --output table 
```
# Create VPC
```
aws ec2 create-vpc \
    --cidr-block 10.0.0.0/16 \
    --query Vpc.VpcId \
    --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=educative-vpc},{Key=team,Value=educative}]' \
    --output text
```
# Enable DNS
```
aws ec2 modify-vpc-attribute --enable-dns-hostnames --vpc-id $VPC_ID
```
# Verify DNS
```
aws ec2 describe-vpc-attribute --vpc-id $VPC_ID --attribute enableDnsHostnames
```