<!-- MarkdownTOC -->

- [What is Mesosphere DC/OS ?](#what-is-mesosphere)
- [Why using Mesosphere ?](#why-mesosphere)
- [Install Mesosphere](#install-mesosphere)
- [Deploy Mesosphere](#deploy-mesosphere)

<!-- /MarkdownTOC -->

<a name="what-is-mesosphere"></a>
## What is Mesosphere DC/OS ?
As a datacenter operating system, DC/OS is itself a **distributed system**, a **cluster manager**, a **container platform**, and an **operating system**.

For more information, check out the [official documentation](https://docs.mesosphere.com/1.11/overview/what-is-dcos/).

<a name="why-mesosphere"></a>
## Why using Mesophere ?
It abstracts the entire datacenter into a single pool of computing resources, simplifying running distributed systems at scale.

<a name="install-mesosphere"></a>
## Install Mesosphere v.10
Click here to [install Mesophere DC/OS v1.10](https://docs.mesosphere.com/1.10/installing/oss/custom/gui/).

## Configure Mesosphere
After you've installed Mesosphere, run the GUI and open the appropriate URL with your favorite browser. You should see a window allowing you to configure the _Deployment Settings_ and _DC/OS Environment Settings_. Let's see now how to configure them.

### Deployment Settings
#### Master Private IP List
    <private_IP_address_of_the_master> # eg: 10.0.0.118

#### Agent Private IP List
    <public_IP_address_of_the_agents> # eg: 10.10.0.120

#### Agent Public IP List
    <public_IP_address_of_the_master> # eg: 10.10.0.119

#### Master Public IP List
    <public-IP_address_of_the_master> # The public address of the same master machine

#### SSH Username
    Enter your ssh username # eg: centos

#### SSH Listening Port
    22

#### Private SSH key
    Upload the previously downloaded pair (.pem)

### DC/OS Environment Settings
#### Update the DNS Server
    8.8.8.8,8.8.4.4 # Google's DNS

#### IP Detect Script
If you want to deploy using [Amazon VPC](https://github.com/Finaxys/streaming-platform/wiki/Create-a-VPC-in-AWS) : <br/>
    
    Amazon Web Service

#### Enable Authentification
    Check "Enable Authentification"