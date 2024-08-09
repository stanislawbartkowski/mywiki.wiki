# Steps to deploy PerseusWEB application in AWS ECS

Contains basic and simplistic steps to create and run dockerized Perseus/WEB application in ECS service

## Create VPC

VPC-> Create VPC

*  VPC Only
* Name tag: perseusweb-vpc
* IPv4 CIDR: 10.0.0.0/24
* (defaults)

## Create Internet Gateway

VPC->Internet gateways -> Create internet gateway

* Name tag: perseusweb-gt
* (defaults)

VPC->Internet gateways->(perseusweb-gt)
* Attach to VPC (perseus-vpc)

## Create two public subnets

VPC->Subnets->Create subnet
* Select VPC ID (perseusweb-vpc)
* Subnet name: perseusweb-public-subnet1
* Availability Zone
* IPv4 subnet CIDR block: 10.0.0.0/25
* (defaults)

VPC->Subnets->Create subnet
* Subnet name: perseusweb-public-subnet2
* Availability Zone (different)
* IPv4 subnet CIDR block: 10.0.0.128/25
* (defaults)

## Update Route Table and Subnet Associations

VPC->Route tables -> Edit routes -> Add route
* Destination: 0.0.0.0/0
* Target: Internet Gateway -> (perseusweb-gt)

VPC->Route tables -> Edit subnet associations
* (perseus-public-subnet) -> Save associations


## Create Security Groups

VPC->Security Groups->Create security group

### Security Group for EC2
* Security group name: perseusweb-ec2-sg
* VPC (perseusweb-vpc)
* Inbound rules: 
  * Type: SSH
  * Source: Anywhere-IPv4
  * (defaults)
### Security Group for mounted EFS
* Security group name: perseusweb-efs-sg
* VPC (perseusweb-vpc)
* Inbound rules
  * Type: NFS
  * Source: Anywhere-IPv4
  * (defaults)

## Create file system
EFS->File systems->Create file system
* Name: perseusweb-efs
* VPC (perseusweb-vpc)
## Add security group to mounted targets
EFS->File systems->perseusweb-efs->Network->Manage
* Change security groups to perseusweb-efs-sg

## Create temporary EC2 to install data
* Name: perseus-ec2
* Security group: perseus-ec2-sg
* Network settings: Auto-assign public IP
* Configure storage->Advanced->Show details ->Add shared file system
  * File system: perseus-efs
  * Uncheck "Automatically create and attach security groups"

## Launch EC2
* Wait for a moment until /mnt/efs/fs1 emerged
* Prepare data
* Stop instance, used only for initial data loading

## Create ECR repository
* Push image

## Create IAM/ECS Role
* AWS Service
  * Elastic Container Service
  * useCase: Elastic Container Service Task
  * Permissions: AmazonECSTaskExecutionRolePolicy  CloudWatchLogsFullAccess
  * Role name: perseus

## Create ECS cluster
* Name: perseus-ecs

## Create task definition
* Task definition family name: perseusweb
* AWS Fargate
* Task role: perseusweb
* Image URI
* Port mapping: 80/TCP/80/HTTP
* Add environment variables:
  * PORT=1
  * NUM=1
* Add volume
  * Name: perseusdat
  * File system ID: perseusweb-efs
  * Root directory: /PerseusWM/startwm
* Add mount point
  * Container: perseusweb
  * Source volume: perseusdat
  * Container path: /opt/perseus.dat/fk
