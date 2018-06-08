<!-- /MarkdownTOC -->
- [Requirements](#requirements)
- [Deploy Mesosphere](#deploy-mesosphere)
<!-- /MarkdownTOC -->

<a name="requirements"></a>
## Requirements
* Check out our documentation about [Mesosphere 1.10](https://github.com/Finaxys/streaming-platform/wiki/Mesosphere-DCOS-Installation) to install it or to have more information.

<a name="deploy-mesosphere"></a>
## Deploy Mesosphere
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

#### Submit
    Click on "Run Pre Flight" button. This last step may take some time.

Congratulation, you've deployed Mesosphere DC/OS on your cloud !