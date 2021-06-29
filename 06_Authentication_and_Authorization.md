## Authentication and Authorization

In this lab we will explore how authentication and authorization work in Jenkins:

- Create users for all the members of your group.
- Create 2 groups of dev and DevOps and assign people to each group.
- Ensure that DevOps group people will have complete access to the Jenkins server.
- Ensure that dev group people are only allowed to run the jobs.
- Create a job to which one member of the dev group should have edit access.

### Pre-requisites

- We have to install the "Role-based Authorization Strategy" plugin in Jenkins. Go to Manage Jenkins > Manage Plugins and click on the available tab.

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-plugin-available.png)

<br />

- Search for `role-strategy` and install it without restart

- Once the installation is done, restart Jenkins by URL

http://your_jenkins_url:8080/restart

### Create User in Jenkins

- Go to Manage Jenkins > Manage Users and click on "Create User" and fill out the values

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-user-creation.png)

<br />

- Do similar steps for creating other users of your team

### Creating Groups in Jenkins and assigning people to Group

- Go to Manage Jenkins > Configure Global Security and go to the Authorization section and select "Role-Based Strategy"

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-role-based-auth.png)

<br />

- Go to Manage Jenkins > Manage and Assign Roles > Manage Roles and create role for dev and then save the config

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-dev-role.png)

<br />

- Similarly, add the role for "devops"

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-dev-role.png)

<br />

### Giving Access to Dev And DevOps group to users

- Go to Manage Jenkins > Manage and Assign Roles > Assign Roles and add the users to the roles

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-role-assignment.png)

<br />

- Save the configuration

- Try to login with the user and see the changes

### Dev User with Edit Access on Job

- Go to Manage Jenkins > Configure Global Security and go to the Authorization section and select "Project-based Matrix Authorization Strategy"

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-project-access.png)

<br />

- Create a freestyle job with the name "Role Testing" and while configuring it check "Enable project-based security"

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-project-based-dev-user.png)

<br />

- Login with Dev user and validate the access

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-project-dev-user-validate.png)



<br /> <br />

### **<ins>Previous</ins>**: [Agents](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/05_Agents) &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; **<ins>Next</ins>**: [Code Quality](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/07_Code_Quality)