## Description
This documentation refers to the [dcos-vagrant](https://github.com/Finaxys/streaming-platform/tree/master/dcos-vagrant) project.<br />
It allows you to create mini-cluster, that is to say a local cluster identical to the production's one, without High Availability (HA).<br />

The default configuration allows you to :
- Create a ready-to-use cluster for building a Big Data Stack with our [ansible-dcos](https://github.com/Finaxys/streaming-platform/tree/master/ansible-dcos) project : 
  * 1 master
  * 4 private agent
  * 1 public agent
  * 1 boot

  See the [VagrantConfig.yaml](https://github.com/Finaxys/streaming-platform/blob/master/dcos-vagrant/VagrantConfig.yaml) file, located in the base directory for more information (config for RAM, CPU...).

- Install Mesosphere DC/OS on the cluster.



## Prerequisites
* A 32 GB RAM machine minimum
* Vagrant 2.1.4
* Ansible 2.5.5
* Virtualbox 5.2.12+

## Working directory
Make sure you are in the dcos-vagrant project.<br />
`$> cd dcos-vagrant`

## Mount the mini-cluster
If it is the first time you install vagrant, please make sure you have the vagrant host-manager plugin installed :<br />
`$> vagrant plugin install vagrant-hostmanager`

The only thing you have to do is to type the following command :<br />
`$> vagrant up`

## Destroy the mini-cluster
If you want to erase the existing cluster, just type : <br />
`$> vagrant destroy`

## Results
After the script has finished to launch, you can check the new created cluster in VirtualBox. <br />
You can also do it through the command line by pinging them with Ansible :<br />
`$> ansible all -i inventory -m ping`

You can check that DC/OS has been correctly installed by opening the giving link `http://m1.dcos/` in your favorite web browser.

## Sources
This project is build on top of the official [dcos-vagrant](https://github.com/dcos/dcos-vagrant) project [v1.3.0](https://github.com/dcos/dcos-vagrant/releases/tag/v1.3.0).
