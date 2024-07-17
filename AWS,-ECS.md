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

## Create public subnet

VPC->Subnets->Create subnet
* Select VPC ID (perseusweb-vpc)
* Subnet name: perseusweb-public-subnet
* Availability Zone
* IPv4 subnet CIDR block: 10.0.0.0/28
* (defaults)

## Update Route Table and Subnet Associations

VPC->Route tables -> Edit routes -> Add route
* Destination: 0.0.0.0/0
* Target: Internet Gateway -> (perseusweb-gt)

VPC->Route tables -> Edit subnet associations
* (perseus-public-subnet) -> Save associations




  