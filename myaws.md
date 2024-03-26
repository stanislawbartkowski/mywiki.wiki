# Useful aws cli commands
| Command | Description
| -- | -- | 
| aws configure | Configure access keys and Default region
| aws configure --profile testuser | Configure access non-default profile
| aws s3 ls | List all available S3 buckets
| was s3 mb s3://bucketname | Create a bucket (make bucket)
|  aws s3 ls s3://bucketname | List the content of the bucket
| aws s3 cp localfile s3://bucketname/remotename | Copy from local filesystem to S3 bucket
| aws s3 cp s3://bucketname/remotename localname | Download file from S3 bucket
| aws s3 cp s3://bucketname . --recursive | Download all files from the bucket
| aws s3 cp s3://bucketname s3://bucketname1 --recursive | Copy one bucket to another bucket
| aws s3 presign s3://bucketname/index.html | Generate URL for the bucket object
| aws s3 rm s3://bucketname/remotename | Remove object from the bucket
| aws s3 rm s3://bucketname --recursive | Remove all objects from the bucket
| aws s3 rb s3://bucketname | Delete empty bucket
| aws s3 rb s3://bucketname --force | Delete bucket and the content of the bucket
| aws cloudtrail lookup-events | See latest events
| aws configure list-profiles | Show local configure profiles
| aws sts get-caller-identity --profile default | Details about profile 
| aws ec2 describe-instance-status | 

# The size of the objects in the prefix

```
aws s3 ls s3://bucketname/prefix  --summarize --human-readable --recursive
```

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
# Create public and private subnetworks
```
aws ec2 create-subnet \
  --vpc-id $VPC_ID \
  --cidr-block 10.0.0.0/24 \
  --availability-zone  eu-central-1a \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=subnet-public},{Key=team,Value=educative}]'
```
```
aws ec2 create-subnet \
  --vpc-id $VPC_ID \
  --cidr-block 10.0.1.0/24 \
  --availability-zone eu-central-1a \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=subnet-private},{Key=team,Value=educative}]'
```
# Fetch subnet id by name
```
aws ec2 describe-subnets   --filters "Name=vpc-id,Values=$VPC_ID" "Name=tag:Name,Values=subnet-public"  --query "Subnets[*].SubnetId"   --output text
```
# Create IGW 
```
aws ec2 create-internet-gateway --query InternetGateway.InternetGatewayId --output text
```
# Attach IGW to VPC
```
aws ec2 attach-internet-gateway --vpc-id $VPC_ID --internet-gateway-id $IGW_ID
```
```
aws ec2 describe-internet-gateways --internet-gateway-ids $IGW_ID
```
# Create a route table
```
aws ec2 create-route-table --vpc-id $VPC_ID --query RouteTable.RouteTableId --output text
```
# Create a route in the route table
```
aws ec2 create-route --route-table-id $RT_ID --destination-cidr-block 0.0.0.0/0 --gateway-id $IGW_ID
```
```
aws ec2 describe-route-tables --route-table-id $RT_ID --query 'RouteTables[*].Routes[*].State'
```
# Associate a route table to the subnet
```
aws ec2 associate-route-table  --subnet-id $SUBNET_PUB --route-table-id $RT_ID
```
# Enable Public IPv4 addresses to subnet
```
aws ec2 modify-subnet-attribute --subnet-id $SUBNET_PUB --map-public-ip-on-launch
```
```
aws ec2 describe-subnets --subnet-id $SUBNET_PUB --query 'Subnets[*].MapPublicIpOnLaunch'
```
# Create security groups
ssh-access security group
```
aws ec2 create-security-group \
  --group-name 'ssh-access' \
  --description 'Grant SSH Access to EC2 Instances' \
  --vpc-id $VPC_ID \
  --tag-specifications 'ResourceType=security-group,Tags=[{Key=team,Value=educative}]'
```
https-access security group
```
aws ec2 create-security-group \
  --group-name 'https-access' \
  --description 'Grant SSH Access to EC2 Instances' \
  --vpc-id $VPC_ID \
  --tag-specifications 'ResourceType=security-group,Tags=[{Key=team,Value=educative}]'
```
# Add rule to security groups
ssh-access
```
aws ec2 authorize-security-group-ingress \
    --group-id $SSH_ACCESS \
    --protocol tcp --port 22 --cidr 0.0.0.0/0 \
    --tag-specifications 'ResourceType=security-group-rule,Tags=[{Key=team,Value=educative}]'
```
https-access
```
aws ec2 authorize-security-group-ingress \
    --group-id $HTTPS_ACCESS \
    --ip-permissions 'IpProtocol=tcp,FromPort=80,ToPort=80,IpRanges=[{CidrIp=0.0.0.0/0}]' \
    'IpProtocol=tcp,FromPort=443,ToPort=443,IpRanges=[{CidrIp=0.0.0.0/0}]' \
     --tag-specifications 'ResourceType=security-group-rule,Tags=[{Key=team,Value=educative}]'
```
# Create AWS Key Pair
```
aws ec2 create-key-pair --key-name 'hello_educative' --query 'KeyMaterial' --output text > key_pair.pem
```
# Create EC2 instance
Description:

* Image: Amazon Linux AMI (ami-0a261c0e5f51090b1)
* Instance type: t2.micro
* Key pair: hello_educative
* Subnet: subnet-public
* Security groups: ssh-access & https-access
* User data: /usercode/user_data.txt
* Tags:
* * Resource type: instance
* * * Key: team
* * * Value: educative
* * Resource type: volume1. 
* * * Key: team
* * * Value: educative
```
aws ec2 run-instances --image-id $AMI_ID --instance-type t2.micro \
--key-name hello_educative --subnet-id $SUBNET_PUB --security-group-ids $SSH_ACCESS $HTTPS_ACCESS \
--user-data file:///home/aws/ex1/user_data.txt \
--tag-specifications 'ResourceType=instance,Tags=[{Key=team,Value=educative}]' 'ResourceType=volume,Tags=[{Key=team,Value=educative}]'
```
```
aws ec2 describe-instances --instance-ids $INSTANCE_ID
```
# Access
```
ssh -i /home/aws/ex1/key_pair.pem ec2-user@18.156.128.42
```
# Terminate EC2 instance
```
aws ec2 terminate-instances --instance-ids $INSTANCE_ID
```
# Delete resources
| Resource | Command |
| ----- | ---- |
| Delete the key pair | aws ec2 delete-key-pair --key-name hello_educative |
| Delete security groups| aws ec2 delete-security-group --group-id <SECURITY_GROUP_ID>
| Delete a route | aws ec2 delete-route --route-table-id $RT_ID --destination-cidr-block 0.0.0.0/0
| Delete subnets | aws ec2 delete-subnet --subnet-id <SUBNET_ID> 
| Delete route table | aws ec2 delete-route-table --route-table-id $RT_ID 
| Detach internet gateway | aws ec2 detach-internet-gateway --internet-gateway-id $IGW_ID --vpc-id $VPC_ID
| Delete IGW | aws ec2 delete-internet-gateway --internet-gateway-id $IGW_ID
| Delete VPC | aws ec2 delete-vpc --vpc-id $VPC_ID
# ECR
| Command | Description
| --- | ---- |
| aws ecr describe-repositories | List repositories
| aws ecr list-images --repository-name mytestrepository | List images in repositories
| aws ecr create-repository --repository-name ecs-container-repo | Create repository

Login using podman and password<br/>
> aws ecr get-login-password | podman login --username AWS --password-stdin 584988680494.dkr.ecr.eu-central-1.amazonaws.com/mytestrepository 
# VPC
| Command | Description
| --- | ---- |
|  aws ec2 describe-vpcs | List all VPCs