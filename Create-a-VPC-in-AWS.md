# Create a Virtual Private Network with Amazon Web Service

<!-- MarkdownTOC -->
Introduction
- [What is a VPC](#what-is-a-vpc)
- [Why using a VPC ?](#why-using-a-vpc)

Create a VPC in AWS step by step
- [Access to the VPC page](#access-to-vpc-page)
- [Create a VPC](#create-vpc)
- [Create a public subnet](#create-public-subnet)
- [Create a private subnet](#create-private-subnet)
- [Create an Internet Gateway](#create-internet-gateway)
- [Attach the Internet Gateway to the VPC](#attach-to-vpc)
- [Create a private Route Table](#create-private-route-table)
- [Create a public Route Table](#create-public-route-table)
- [Configure the Route Tables (private & public)](#configure-route-tables)
- [Auto assign IP settings](#auto-assign-ip-settings)
- [Use the VPC](#use-vpc)
- [Check out the created instances](#check-out-created-instances)

<!-- /MarkdownTOC -->

# Introduction
<a name="what-is-a-vpc"></a>
## What is a VPC ?
A **Virtual Private Cloud** (VPC) is a private cloud located inside a public cloud that enables you to experience the benefits of a virtualized network while using public cloud resources.<br/>

Amazon provides a Virtual Private Cloud (**Amazon VPC**) service that enables you to launch AWS (Amazon Web Services) resources into a virtual network that you've defined. This virtual network closely resembles a traditional network that you'd operate in your own data center, with the benefits of using the scalable infrastructure of AWS. 

<a name="why-using-a-vpc"></a>
## Why using a VPC ?
In VPC, we don't need any external hardware or VPN to setup our own network with our rules, this is the perfect setup in order to create a private channel between our own data center. And this is done by setting **private ip** and **public ip** (a public IP is also called **Elastic IP**) address to the machines.<br/>

Our cluster is composed of 5 machines :<br/>
- 1 Server (to install and configure Mesos DC/OS)
- 1 Master 
- 3 Agents

Check out the schema describing the streaming-platform v2 VPC architecture below : 

![vpc-architecture](https://github.com/Finaxys/streaming-platform/blob/master/images/vpc-architecture.png)


# Create a VPC in AWS
<a name="access-to-vpc-page"></a>
## Access to the VPC page
    Create your AWS account
    Go to : [https://us-east-2.console.aws.amazon.com](https://us-east-2.console.aws.amazon.com)
    In the Services, select "VPC"

<a name="create-vpc"></a>
## Create a VPC
    In the Resources, select "VPC"
    Click on "Create VPC"
    Name Tag : dcos-vpc
    IPv4 CIDR block : 10.0.0.0/16
    IPV6 CIDR block : No IPv6 CIDR Block
    Tenancy : Default
    Click on "Yes, Create"

<a name="create-public-subnet"></a>
## Create a public subnet
    In the left side menu, select "Subnets"
    Click on "Create Subnet"
    Name tag : public-subnet
    VPC : Select dcos-vpc
    Availability Zone : Arbitrarily, we choose "us-east-1a"
    IPv4 CIDR block : 10.0.1.0/24
    Click on "Yes, Create"

<a name="create-private-subnet"></a>
## Create a private subnet
    In the left side menu, select "Subnets"
    Click on "Create Subnet"
    Name tag : private-subnet
    VPC : Select dcos-vpc
    Availability Zone : Arbitrarily, we choose "us-east-1b"
    IPv4 CIDR block : 10.0.2.0/24
    Click on "Yes, Create"

<a name="create-internet-gateway"></a>
## Create an Internet Gateway
    In the left side menu, select "Internet Gateway"
    Click on "Create Internet Gateway"
    Name tag: dcos-igw
    Click on "Yes, Create"

<a name="attach-to-vpc"></a>
## Attach the Internet Gateway to the VPC
    In the Internet Gateways page, select dcos-igw
    Click on "Yes, Attach"

<a name="create-public-route-table"></a>
## Create a public route table
    In the Route Tables page,
    Click on "Create Route Table"
    Name tag : dcos-public-rt
    VPC : dcos-vpc
    Click on "Yes, Create"

<a name="create-private-route-table"></a>
## Create a private route table
    In the Route Tables page,
    Click on "Create Route Table"
    Name tag : dcos-private-rt
    VPC : dcos-vpc
    Click on "Yes, Create"

<a name="configure-route-tables"></a>
## Configure the route tables
    In the Route Tables page,
    Select dcos-vpc

    * In the "Routes" tab of it, click on "Edit"
      Click on "Add another route"
      Destination : 0.0.0.0/0, to reach any IP address
      Target : Select the target
      Click on "Save"

      In the "Subnet Associations" tab,
      Click on "Edit"
      Select the public-subnet
      Click on "Save"

    * For the private subnet, we don't need to attach any route table.
      In the "Subnet Associations" tab,
      Select the private-subnet
      Click on "Save"

<a name="auto-assign-ip-settings"></a>
## Auto assign IP settings
    In the Subnets page,
    Select the public-subnet,
    Click on "Modify auto-assign IP settings"
    Check "Enable auto-assign public IPv4 address"
    Click on "Save" and then, "Close".

<a name="use-vpc"></a>
## Use the VPC
   In Instances page,
   Click on "Running Instances"
   Click on "Launch Instance"

   ### 1. Choose an Amazon Machine Image (AMI)
      Select Red Hat Enterprise Linux (that is compatible with our system, CentOS 7)
   ### 2. Choose an Instance Type
      Select t2.large to fit with Kubernetes requirements.
      Click on "Next: Configure Instance Details"
   ### 3. Configure Instance Details
      Number of instances : 5  (1 Server, 1 Master, 3 Agents)
      Network : Select dcos-vpc
      Subnet : Select public-subnet
      Click "Next: Add Storage"
   ### 4. Add Storage
      Click "Next: Add Tags"
      Key : Name
      Value : dcos
   ### 5. Add Tags
      Click "Next: Configure Security Group"
   ### 6. Configure Security Group
      Assign a security group : Check "Create a new security group"
      Add the following config : 
          - Type : HTTP
          - Protocol : TCP
          - Port Range : 80
          - Source : Custom -> 0.0.0.0/0, ::/0
      Click on "Review and Launch"
   ### 7. Review Instance Launch
      Click on "Launch"
      Select "Create a new key pair"
      Name : dcos-cloud
      Click on "Download Key Pair"
      Click on "Launch Instances"
      After "Your instances are now launching" message, go to the bottom and click "View Instances".
   
   ### Connect to each of your machines and set the same clock : 
      sudo yum install ntpd
      systemctl start ntpd

   ### Disable the firewall on each machine : 
      systemctl disable firewalld # or "service firewalld stop"

<a name="check-out-created-instances"></a>
## Check out the created instances
   You can click on the top right refresh icon to refresh the content.

Congratulation, you have now your 5 instances launching on the VPC ! 

        