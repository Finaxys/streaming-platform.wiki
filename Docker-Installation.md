<!-- MarkdownTOC -->

- [What is Docker ?](#what-is-docker)
- [Why Docker instead of Virtual Machines ?](#docker-vs-virtual-machines)
- [Install Docker](#install-docker)
- [Install docker-compose](#install-docker-compose)

<!-- /MarkdownTOC -->

<a name="what-is-docker"></a>
## What is Docker ?
   It is a tool designed to make it easier to create, deploy, and run applications by using containers.<br/>
   Containers allow a developer to package up an application with all of the parts it needs, such as libraries and other dependencies, and ship it all out as one package.

<a name="docker-vs-virtual-machines"></a>
## Why Docker over Virtual Machines ?
   Docker allows applications to be isolated into containers with instructions for exactly what they need to survive that can be easily ported from machine to machine. If you have 30 Docker containers that you want to run, you can run them all on a single virtual machine. To run 30 virtual machines, you've got to boot 30 operating systems with at least minimum resource requirements available before factoring the hypervisor for them to run on with the base OS.

<a name="install-docker"></a>
## Install Docker
Docker provides an installation for the following distributions : CentOS (what platform v2 uses), Debian, Fedora, Ubuntu.<br/>
To install Docker, you can check out the [official documentaion](https://docs.docker.com/install).<br/>
To check it has been installed, run `sudo docker ps`.

<a name="install-docker-compose"></a>
## Install docker-compose
This is a command that will make the orchestration of the different containers.<br/>
To install docker-compose, check out the [official Compose documentation](https://docs.docker.com/compose/install/) .<br/>
To check it has been installed, run `docker-compose` .
   

   
