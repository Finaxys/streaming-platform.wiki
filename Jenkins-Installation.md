<!-- MarkdownTOC -->

- [Requirements](#requirements)
- [How to install](#how-to-install)
- [How to run Jenkins](#how-to-run-jenkins)
- [Jenkins web interface](#jenkins-web-interface)
- [Create a Jenkins pipeline](#create-jenkins-pipeline)

<!-- /MarkdownTOC -->

<a name="requirements"></a>
## Requirements

* CentOS 7
* Java 8

<a name="how-to-install"></a>
## How to install 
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

<a name="create-jenkins-pipeline"></a>
## Create a Jenkins pipeline

### Configuration on Jenkins Web Interface
Log into your account on the web interface

In the left menu,
Click on "New item"
#### In "General" tab
     - Pipeline name : <your pipeline name>
     - Select "Pipeline"
     - Click "Ok"
     - Description : <description text>

     - Check "Discard old builds"
         - Max # of builds to keep : 50
         - Check "GitHub project"
             - Project url : <your_git_https_url> (eg: https://github.com/Finaxys/streaming-platform.git/ )
       
#### In "Build Triggers" tab
     - Check "GitHub hook trigger for GITScm polling"
  
#### In "Pipeline" tab
     - Definition : Select "Pipeline script from SCM"
         - SCM : Select "Git"
             - Repository url : <your_repo_url/> (Don't forget the ending '/' ! eg: https://github.com/Finaxys/streaming-platform.git/)
             - Add the credentials (or click on "Advanced" to configure it (see instruction just below)
             - To Add Credentials (The steps may differ according to your the configuration you want): 
                 - Kind : Select "SSH Username with private key"
                 - Username : <your-github-username>
                 - Private Key : Enter directly
                 - Key : <Copy/Paste the private ssh key>
                 - Click on "Add"
         - Fill the script path (from the root of your project) (eg: Jenkinsfile)
         - Check "Lightweight checkout"

### Add the webhook url
    - You have to add the webhook url into the project's Github repository in order to get the **Auto trigger** mechanism   to work : 
      Settings -> Webhooks -> Service -> Add Webhook -> Fill the payload URL with your Jenkins webhook
    - Check "Just the push event" 


