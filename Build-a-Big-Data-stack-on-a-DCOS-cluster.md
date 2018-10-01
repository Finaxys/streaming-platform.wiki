## Description
This documentation refers to the [ansible-dcos](https://github.com/Finaxys/streaming-platform/tree/master/ansible-dcos) project.<br />
It allows you to automatically install and deploy  the Big Data stack (services, orchestrators, software factory) on an existing cluster with Mesosphere DC/OS installed on it. If you have to build a local one, please check our tutorial [Mount a DCOS mini cluster](https://github.com/Finaxys/streaming-platform/wiki/Mount-a-DCOS-mini-cluster).

## Prerequisites
* A Mesosphere DC/OS cluster
* Java 1.8
* A 32 GB RAM machine minimum
* Vagrant 2.1.4
* Ansible 2.5.5
* Virtualbox 5.2.12+

## Working directory
Make sure you are in the ansible-dcos project. <br />
`$> cd ansible-dcos`

## Specify the machines IP addresses
Edit the [inventory](https://github.com/Finaxys/streaming-platform/blob/master/ansible-dcos/inventory) file (INI-format), located at the base path of the project and specify your machines.<br />
`$> gedit inventory `

## Check the cluster
Verify that the machines are up with ansible <br />
`$> ansible all -i inventory -m ping`

## Configuration

### Use the default configuration
The default configuration is specified in [group_vars/saas.yaml.example](https://github.com/Finaxys/streaming-platform/blob/master/ansible-dcos/group_vars/saas.yaml.example).
The default configuration contains : 
* Flink 1.4.2
* Kafka 2.3.0-1.1.0
* Elastic 2.4.0-5.6.9
* Logstash 2.3.4
* Kibana 2.4.0-5.6.9

### Use your own configuration
Copy the default file to a new one, let's say _myConfig.yaml_<br />
`$> cp group_vars/saas.example.yaml group_vars/myConfig.yaml`

Edit your newly created file, and specify the Big Data services you want to install, their versions, your source project path, etc...<br />
`$> gedit group_vars/myConfig.yaml`

## Launch
If you use the default file saas.yaml.example<br />
`$> ./saas.sh`

Or, if you use your custom file, launch the saas.sh script with your configuration file located in **group_vars/** folder, specified as argument : <br />
`$> ./saas.sh myConfig.yaml`

## Results
### Kubernetes
http://localhost:9000/api/v1/namespaces/kube-system/services/kubernetes-dashboard/proxy/#!/overview?namespace=default

### Flink
http://localhost:9000/api/v1/namespaces/default/services/flink-jobmanager:8081/proxy

### Kibana
http://m1.dcos/service/kibana/app/kibana

## Improvements
- Integrate the generation of cluster (our [dcos-vagrant](https://github.com/Finaxys/streaming-platform/wiki/Mount-a-DCOS-mini-cluster) project) with this current project. We can think about adding a boolean in the saas.yaml.example configuration file or in the script ./saas.sh. 
- Add Spark to the default services to install when it will be stable (https://jira.mesosphere.com/browse/DCOS_OSS-3443)

## Source
This project is build on top of the official [ansible-dcos](https://github.com/dcos-labs/ansible-dcos) project [v0.7.0-dcos-1.11](https://github.com/dcos-labs/ansible-dcos/releases/tag/v0.7.0-dcos-1.11).
