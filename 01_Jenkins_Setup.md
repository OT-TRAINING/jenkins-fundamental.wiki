# Jenkins setup 

This tutorial contains the following part, you can consider and follow anyone of the Jenkins setup part that you are comfortable with or depending on the resources -
- [Jenkins setup - Debian based](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/01_Jenkins_Setup#manual-jenkins-setup)
- [Setup Jenkins using Docker](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/01_Jenkins_Setup#installing-jenkins-using-docker)

## Manual Jenkins setup

### Install Jenkins - Debian

In this lab we will explore installing Jenkins:
- Install Jenkins using the apt package manager.
- Web interface to configure Jenkins
- Install maven

**Jenkins has a dependency on Java, please check if it is installed or not. If it is not installed install it by**

<br />

Update the repositories

```shell
sudo apt-get update
```

<br />

Install JDK

```shell
sudo apt install default-jdk
```

<br />

### Installation on Linux(Debian) System

First, add the key for Jenkins

<br />

```shell
wget -q -O - https://pkg.jenkins.io/debian-stable/jenkins.io.key | sudo apt-key add -
wget -q -O - http://pkg.jenkins-ci.org/debian/jenkins-ci.org.key | sudo apt-key add -
```

Then add the repository to the Debian source list

```shell
sudo sh -c 'echo deb http://pkg.jenkins-ci.org/debian-stable binary/ > /etc/apt/sources.list.d/jenkins.list'
```

Update the repositories

```shell
sudo apt update
```

Install the Jenkins

```shell
sudo apt install jenkins
```

Start the Jenkins service

```shell
sudo systemctl start jenkins
```

Access the service on http://<server_ip>:8080

### Configure Jenkins

You should see the Unlock Jenkins screen, which displays the location of the initial password: <br /> <br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/unlock-jenkins.png) <br /> <br />

In the terminal window, use the cat command to display the password:


```shell
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```
<br />

The next screen presents the option of installing suggested plugins or selecting specific plugins: <br /> <br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/customize_jenkins_screen_two.png) <br /> <br />

We’ll click the Install suggested plugins option, which will immediately begin the installation process: <br /> <br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins_plugin_install_two.png) <br /> <br />

## Installing Maven

Maven needs to be installed for further tasks

```shell
sudo apt install maven
```

## Advanced/Optional

### Installing Jenkins using Docker

If you haven't installed the docker yet, you can install it by:-

```shell
sudo apt-get update

sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg-agent \
    software-properties-common

curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
```

<br />

```shell
sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"
``` 
<br />

```shell
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io
```
<br />

Once docker is installed we can create a Jenkins container

```shell
docker run --name jenkins-training -p 8080:8080 -p 50000:50000 -v /var/jenkins_home jenkins/jenkins
```

Access the service on http://<server_ip>:8080 <br /> <br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/unlock-jenkins.png) <br /> <br />

You will get the initial Administrator password from the above command output

Sample Output - 
 
<br />

```
*************************************************************
*************************************************************
*************************************************************

Jenkins initial setup is required. An admin user has been created and a password generated.
Please use the following password to proceed to installation:

04da4e5242342934823423842c5ec2

This may also be found at: /var/jenkins_home/secrets/initialAdminPassword

*************************************************************
*************************************************************
*************************************************************
```

<br />

Follow the above [Jenkins steps](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/01_Jenkins_Setup#configure-jenkins) to Configure Jenkins. 

**Note:- 50000 port is for JNLP connection**

<br /> <br />

### **<ins>Previous</ins>**: [Introduction](https://github.com/OT-TRAINING/jenkins-fundamental/wiki) &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; **<ins>Next</ins>**: [Manage Jenkins](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/02_Manage_Jenkins)