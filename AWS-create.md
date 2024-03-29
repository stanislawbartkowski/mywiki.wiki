# Simplistic VPC with 2 subnets
## Create VPC
* Console -> VPC -> Your VPCs
* VPC only
* Name tag
* IPV4 CIDR: 10.0.0.0/24
* Enable DNS resolution
* Enable DNS hostnames
## Create Internet Gateway and attach to VPC
* Console->VPC->Internet gateways
* Actions -> Attach to VPC
## Create public subnets
* Select VPC
* Add name
* IPv4 subnet CIDR block: 10.0.0.0/25
* The second IPv4 subnet CIDR block: 10.0.0.128/25
* Two different AZs
## Update Route Table and Subnet Association
* Route tables -> Edit routes -> 
* * Add route -> Destination 0.0.0.0/0
* * Destination -> Internet Gateway: name 
* Subnet association -> Explicit subnet association
## Create security group for EC2
* Security Groups -> Create security group
* Inbound rule: SSH, source: Anywhere IPv4
* Outbound rules: All traffic, destination: Anywhere IPv4

# EFS
## Create security group for EFS
* Security groups -> Create security group
* Inbound rules -> NFS, Anywhere IPv4
## Create mount target
* EFS -> Create file system (keep all defaults)
## EC2 to access EFS
```bash
apt-get update
apt-get -y install git binutils
git clone https://github.com/aws/efs-utils
cd efs-utils
./build-deb.sh
apt-get -y install ./build/amazon-efs-utils*deb
mkdir /home/ubuntu/efsmount
mount -t efs <fs-id> /home/ubuntu/efsmount/
```
## Another option for EC2 to access EFS
* Configure storage -> File systems -> Add shared file system