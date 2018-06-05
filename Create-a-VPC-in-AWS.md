# Create a Virtual Private Network with Amazon Web Service

<!-- MarkdownTOC -->
- [Access to the VPC page](#access-to-VPC-page)
- [Create a VPC](#create-vpc)
- [Create a public subnet](#create-public-subnet)
- [Create a private subnet](#create-private-subnet)
- [Create an Internet Gateway](#create-internet-gateway)
- [Attach to the VPC](#attach-to-vpc)
- [Create a private Route Table](#create-private-route-table)
- [Create a public Route Table](#create-public-route-table)

<!-- /MarkdownTOC -->

## Access to the VPC page
    Create your AWS account
    Go to : [https://us-east-2.console.aws.amazon.com](https://us-east-2.console.aws.amazon.com)
    In the Services, select "VPC"

<a name="create-vpc"></a>
## Create a VPC
    In the Resources, select "VPC"
    Click on "Create VPC"
    Name Tag : dcos-master-vpc
    IPv4 CIDR block : 10.0.0.0/16
    IPV6 CIDR block : No IPv6 CIDR Block
    Tenancy : Default
    Click on "Yes, Create"

<a name="create-public-subnet"></a>
## Create a public subnet
    In the left side menu, select "Subnets"
    Click on "Create Subnet"
    Name tag : public-subnet
    VPC : Select dcos-master-vpc
    Availability Zone : Arbitrarily, we choose "us-east-1a"
    IPv4 CIDR block : 10.0.1.0/24
    Click on "Yes, Create"

<a name="create-private-subnet"></a>
## Create a private subnet
    In the left side menu, select "Subnets"
    Click on "Create Subnet"
    Name tag : private-subnet
    VPC : Select dcos-master-vpc
    Availability Zone : Arbitrarily, we choose "us-east-1b"
    IPv4 CIDR block : 10.0.2.0/24
    Click on "Yes, Create"

<a name="create-internet-gateway"></a>
## Create an Internet Gateway
    In the left side menu, select "Internet Gateway"
    Click on "Create Internet Gateway"
    Name tag: dcos-master-igw
    Click on "Yes, Create"

<a name="attach-to-vpc"></a>
## Attach the Internet Gateway to VPC
    In the Internet Gateways page, select dcos-master-igw
    Click on "Yes, Attach"

<a name="create-public-route-table"></a>
## Create a public route table
    In the Route Tables page,
    Click on "Create Route Table"
    Name tag : dcos-master-public-rt
    VPC : dcos-master-vpc
    Click on "Yes, Create"

<a name="create-private-route-table"></a>
## Create a private route table
    In the Route Tables page,
    Click on "Create Route Table"
    Name tag : dcos-master-private-rt
    VPC : dcos-master-vpc
    Click on "Yes, Create"

    