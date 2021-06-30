## Agents

In this lab we will explore how we can add & configure agent:

- Add a node to your controller Jenkins master via SSH agent.
- Ensure that at any point in time only 1 job can be executed on this slave.
- Create a Jenkins Job that should read print the name of the Agent on which that job is executing.
- Ensure that if Jenkins's job would be run between 9 am-6 pm then only it should be executed on the newly added node, else on the master node.
- Add another EC2 agent that should create a server when a Jenkins job needs to be executed.

## Pre-requisites

You need to do the following in the slave machines before adding it to the master.

- Java should be installed on your slave machine.

### Adding Jenkins Slave

- Create a <team_name> user and a password using the following command on Jenkins slave

```shell
sudo adduser <team_name> --shell /bin/bash
```

- Login to the slave server as a <team_name> user

```shell
sudo su <team_name>
mkdir ~/.ssh && cd ~/.ssh
```

- Create an ssh key pair using the following command. Press enter for all the defaults when prompted.

```shell
ssh-keygen
```

- Add the public to the authorized_keys file using the following command.

```shell
cat ~/.ssh/id_rsa.pub > ~/.ssh/authorized_keys
```

- Now, copy the contents of the private key to the clipboard.

```shell
cat ~/.ssh/id_rsa
```

- Go to jenkins dashboard –> credentials –> Global credentials –> add credentials , select and enter all the credentials as shown below and click ok.

<br />

![](https://devopscube.com/wp-content/uploads/2016/04/6.png)

<br />

- Head over to Jenkins dashboard –> Manage Jenkins –> Manage Nodes

- Select new node option

<br />

![](https://devopscube.com/wp-content/uploads/2016/04/1-1.png)

<br />

- Give it a name, select the “permanent agent” option, and click ok.

<br />

![](https://devopscube.com/wp-content/uploads/2016/04/2-1.png)

<br />

- Enter the details as shown in the image below and save it. Change the values accordingly

<br />

![](https://devopscube.com/wp-content/uploads/2016/04/3-1.png)

<br />

### Restricting slave for one job at a time.

- Go to Manage Jenkins > Manage, Nodes and Clouds and select the slave which we have added

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-slaves.png)

<br />

- Click on the Configure button on the left-hand side

- Check the "# of executors" value should be 1

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-slave-executors.png)

<br />

### Jenkins Job to print Node name

- Create a freestyle job with the name "Slave Identifier"

- Go to Build and add step "Execute Shell"

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-slave-execute-shell.png)

<br />

- Paste this snippet in the "Execute Shell" block

```shell
#!/bin/bash
echo "${NODE_NAME}"
```

### Adding time duration on slave

- Go to Manage Jenkins > Manage, Nodes and Clouds and select the slave which we have added

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-slaves.png)

<br />

- Click on the Configure button on the left-hand side

- Change the availability settings like this

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-slave-uptime.png)

<br />

## Advance

### EC2 Agent as slave Jenkins

- We have to install the "ec2" plugin in Jenkins. Go to Manage Jenkins > Manage Plugins and click on the available tab.

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-plugin-available.png)

<br />

- Search for ec2 and install it without restart

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-amazonec2-plugin.png)

<br />
- Once the installation is done, restart Jenkins by URL

<br />

`http://your_jenkins_url:8080/restart`

<br />

- Add IAM role to Jenkins EC2 instance for access to AWS

- Import the keypair in the AWS account which we have created above

- Go to Manage Jenkins > Manage, Nodes and Clouds and click on Configure Clouds > Amazon EC2

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-ec2-slave.png)

<br />

Once you provide the above information, click `test connection` to check whether the connection is working properly with the AWS account or not.

<br />

Provide AMI information like name `Description` & `AMI ID`

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-ec2-slave-ami-info.png)

<br />

There are multiple options that you can provide but we are providing the information which is mandatory while configuring `AWS nodes`.

- security group [ Default - region default ]
- Remote user [ Default - root ]
- AMI type

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-ec2-slave-info.png)

<br />

The above entries need to modify accordingly

<br />

Now, add labels information, add a unique label for `AWS Nodes`

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-ec2-slave-lables-info.png)

<br />

Under advanced section, Modify `Host Key Verification Strategy`

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-ec2-slave-host-key-check.png)

<br />

- Create a freestyle job with the name "Dynamic Slave"

- Go to Build and add step "Execute Shell"

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-slave-execute-shell.png)

<br />

- Paste this snippet in the "Execute Shell" block

```shell
#!/bin/bash
echo "${NODE_NAME}"
```

- Restrict Jenkins to new cloud slave of EC2, like this

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-ec2-restrict.png)



<br /> <br />

### **<ins>Previous</ins>**: [Playing with Plugins](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/04_Playing_with_Plugins) &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; **<ins>Next</ins>**: [Code Quality](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/06_Code_Quality)