## Description
This documentation refers to the [ansible-dcos](https://github.com/Finaxys/streaming-platform/tree/master/ansible-dcos) project. Feel free to check out the associated usage [usage](https://github.com/Finaxys/streaming-platform/wiki/Mount-a-DCOS-mini-cluster).<br />
The goal here is to conceptually illustrate the project ansible-dcos and dive deeper into the subject from a developer point of view.

## Overview
Let me introduce you the project.<br /><br />

![saas_functional_overview](https://github.com/Finaxys/streaming-platform/blob/master/images/saas_functional_overview.png)

On the one hand, the Big Data developer has his source repository.<br />
On the other hand, he has available infrastructure resources.<br />
SAAS uses the resources to deploy the Big Data services, orchestrators, and software factory (output) according to the user’s specifications in the configuration file (input).<br /><br />


![saas_technical_overview](https://github.com/Finaxys/streaming-platform/blob/master/images/saas_technical_overview.png)

To make it, we used automation tools (Ansible, Vagrant) to automate the deployment, and a resource manager (Mesosphere) to manage the available infrastructure.<br /><br />


![saas_with_used_technologies](https://github.com/Finaxys/streaming-platform/blob/master/images/saas_with_used_technologies.png)

The above figure shows the hidden used technologies. During the development of SAAS, we deployed the stack on private infrastructures (Mini Big, VirtualBox mini-cluster), but also on a public cloud (AWS. See [How to create a VPC in AWS](https://github.com/Finaxys/streaming-platform/wiki/Create-a-VPC-in-AWS)).<br />

## Structure


## Issues
* Unresolved issues after the build finishes. No error but there is no way to access the GUI DC/OS Dashboard : 
    * https://jira.mesosphere.com/browse/DCOS_OSS-4156
    * https://github.com/dcos-labs/ansible-dcos/issues/26

## What to do next
* Integrate the Jenkins Software Factory to the project not present yet.
* Integrate Spark to the default services when it will be stable.
    * https://jira.mesosphere.com/browse/DCOS_OSS-3443