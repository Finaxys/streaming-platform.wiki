## What is Jenkins ?

Jenkins offers a simple way to set up a continuous integration and continuous delivery environment for almost any combination of languages and source code repositories.<br />
Since our MiniBig server runs on CentOS7, we will see how to install Jenkins on this distribution.

<!-- MarkdownTOC -->
- [Requirements](#requirements)
- [How to install Jenkins on CentOS 7 ?](#how-to-install)
- [How to run Jenkins](#how-to-run-jenkins)
- [Jenkins web interface](#jenkins-web-interface)

<!-- /MarkdownTOC -->

<a name="requirements"></a>
## Requirements

* [CentOS 7](https://www.centos.org/download/)
* [Java 8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)

<a name="how-to-install"></a>
## How to install Jenkins on CentOS 7 ? 
* sudo wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/redhat/jenkins.repo
* sudo rpm --import https://pkg.jenkins.io/redhat/jenkins.io.key
* yum install jenkins

<a name="how-to-run-jenkins"></a>
## How to run Jenkins
* sudo service jenkins start/stop/restart
* sudo chkconfig jenkins on

Notes:

If you get the following error message, ensure that Java has been installed:
> Starting jenkins (via systemctl):  Job for jenkins.service failed.
> See 'systemctl status jenkins.service' and 'journalctl -xn' for details.
>                                                             > [FAILED]

If your /etc/init.d/jenkins file fails to start jenkins, edit the **/etc/default/jenkins** to replace the line
`HTTP_PORT=8080`
by
`HTTP_PORT=8081`
In this example, 8081 was chosen but you can put another port available.

<a name="jenkins-web-interface"></a>
## Jenkins web interface

> [http://167.114.228.137:8080/](http://167.114.228.137:8080/) to get access to Jenkins interface


Now, you can create a Jenkins pipeline, check out our documentation : [Create a Jenkins pipeline](https://github.com/Finaxys/streaming-platform/wiki/Create-a-Jenkins-pipeline).
