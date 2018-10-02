## Description
This is the refurbishing procedure of the MiniBig and configuration, in order to deploy DC/OS on it.<br />You have to repeat the procedure on every machine you want to deploy DC/OS.<br />

## What is MiniBig ?
The MiniBig is our bare-metal cluster, composed of 6 machines + 1 controller.<br />
The controller is a Debian-like system while the machines are running on the CentOS7 distribution.<br />
Below are listed their public IP addresses + hostname, and private ones.

* Controller (We don't use it to install DC/OS because it's the leader of our MiniBig cluster) :<br />
    * 172.21.3.50 gzlaac00 ; 10.10.10.10 minibig010<br />

* Machines (We use them to install DC/OS) :<br />
    * 172.21.3.51 gzlaac01 ; 10.10.10.11 minibig011
    * 172.21.3.52 gzlaac02 ; 10.10.10.12 minibig012
    * 172.21.3.53 gzlaac03 ; 10.10.10.13 minibig013
    * 172.21.3.54 gzlaac04 ; 10.10.10.14 minibig014
    * 172.21.3.55 gzlaac05 ; 10.10.10.15 minibig015
    * 172.21.3.56 gzlaac06 ; 10.10.10.16 minibig016<br />

### Connect to the machine
`$> ssh root@172.21.3.5<1-6>`

### Disable SELinux
Disable SELinux service in /etc/sysconfig/selinux, the mandatory access control system.<br />
`SELINUX=disabled`

### Install iptables
`$> yum install iptables`

### Disable the firewalls, stop iptables and check the iptables status.
`$> systemctl stop firewalld`<br />
`$> systemctl disable iptables`<br />
`$> systemctl status iptables`


### If the previous step doesn't work, do this : 
`$> systemctl mask firewalld`<br />
`$> systemctl stop firewalld`<br />
`$> yum install iptables-services`<br />
`$> systemctl enable iptables`<br />
`$> systemctl start iptables `<br />

### On one of the 6 machines, generate a key...
`$> ssh-keygen -t rsa`

### ... and add it to the 6 machines in the authorized keys
`$> scp .ssh/id_rsa.pub root@172.21.3.5X:~/.ssh`<br />
`$> scp .ssh/id_rsa root@172.21.3.5X:~/.ssh`<br />
`$> cat id_rsa.pub >> authorized_keys`<br />

### Reboot the machine
`$> reboot`

### Turn off iptables
`$> chkconfig iptables off`

### Install docker
$> sudo yum remove docker \
                  docker-client \
                  docker-client-latest \
                  docker-common \
                  docker-latest \
                  docker-latest-logrotate \
                  docker-logrotate \
                  docker-selinux \
                  docker-engine-selinux \
                  docker-engine

### Install the utils
`$> sudo yum install -y yum-utils device-mapper-persistent-data lvm2`

### Docker-ce
`$> sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo`
`$> sudo yum install docker-ce`

### Start Docker 
`$> sudo systemctl start docker`

### Check that it runs correctly with hello-world
`$> sudo docker run hello-world`

### Reboot
`$> reboot`

### Synchronise the machines' clock
In _/etc/ntp.conf_, put the first machine's clock as clock reference (before any other default ones if they exists)<br />
`$> server 10.10.10.11` (private IP address)

### NTP & Chronyd
`$> yum install ntp`<br />
`$> systemctl disable chronyd`<br />
`$> systemctl start ntpd`<br />
`$> sudo chkconfig ntpd on`<br />
`$> systemctl status ntpd`<br />
`$> systemctl restart ntpd`<br />
`$> systemctl status ntpd`<br />

### Result
The command ntpstat should output you something like this :<br />
`synchronised to NTP server (10.10.10.11) at stratum 7 `<br />
   `time correct to within 34 ms`<br />
   `polling server every 1024 s`


## See also
[Build a Big Data stack on a DCOS cluster](https://github.com/Finaxys/streaming-platform/wiki/Build-a-Big-Data-stack-on-a-DCOS-cluster)
