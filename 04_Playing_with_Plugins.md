## Playing with Plugins

In this lab we will explore various plugins of Jenkins :

- Create a day1 folder and move all your projects to that folder.
- Create a Maven type job to compile your project.
- Install Build Monitor view plugin to view the status of various jobs in one single place.
- Install Monitoring Plugin to visualize the health of Jenkins.
- Update Job to be invoked via REST API.
- Also enable the capability to fetch the branches dynamically.

### Create a folder using the Folder plugin

- Go to the "New Item" and give the name "day1" and select job type "Folder"

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-folder-job.png)

<br />

- Go to all jobs which we have created till now and click on the down arrow on the right side of the job and select "Move" and provide the path of the new folder

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-job-move.png)

<br />

### Configuring a Maven Job

- Go to Manage Jenkins > Manage Plugins and click on the available tab.

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-plugin-available.png)

<br />

- Search for `maven integration` and install it without restart

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-maven-integration.png)

<br />

- Once the installation is done, restart Jenkins by URL.

`http://your_jenkins_url:8080/restart`

- Create a new job with the name <team_name>-maven-project-plugin and click on the maven project job type

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-maven-project.png)

<br />

- Go under the "Source Code Management" and select the Git option and provide the repository URL of the worked repo.

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-source-code-management.png)

<br />

- Go to the "Build" section and change the values of Root POM to `SampleJavaWebApp/pom.xml` and "Goal and options" to `clean package`

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-maven-goal.png)

<br />

- Click on the "Build Now" option of the Job.

**Compare the previous Freestyle Job for Maven and Maven Project Job**

### Installing Build Monitor Plugin

- Go to Manage Jenkins > Manage Plugins and click on the available tab.

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-plugin-available.png)

<br />

- Search for build-monitor-plugin and install it without restart

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-build-monitor.png)

<br />

- Once the installation is done, restart Jenkins by URL.

`http://your_jenkins_url:8080/restart`

- Click on the new view tab and create a new view with the name "<team_name>-build-monitor"

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-build-monitor-view.png)

<br />

- Select the jobs created by you and save the view and you will get a view like this

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-build-monitor-dashboard.png)

<br />

### Installing Monitoring Plugin

- Go to Manage Jenkins > Manage Plugins and click on the available tab.

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-plugin-available.png)

<br />

- Search for build-monitor-plugin and install it without restart

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-monitoring-plugin-install.png)

<br />

- Once the installation is done, restart Jenkins by URL.

`http://your_jenkins_url:8080/restart`

- Open the monitoring URL which is

`http://your_jenkins_url:8080/monitoring`

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-monitoring-dashboard.png)

<br />

### Invoke Jenkins Job with REST API

- For invoking the Jenkins job using REST API, there is a service already present in Jenkins which is called "Remote Access API" and let's call our checkout job by `curl` command

Before using `curl` commands, We need to generate `API TOKEN` which will use as an authorization token.

Click on the `user part` on the right top corner

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-user-url.png)

<br />

Click on `configure` on the left side of the user panel

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-user-panel.png)

<br />

To create a token,
Under `API Token` -> click on `Add new Token` -> Provide name -> Click on `generate`

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-user-token-generation.png)

<br />

Once the token is generated, copy that token and replace `<TOKEN>` with the token you copied and also replace `<USERNAME>` & `<URL>` with the `user` & `hostname`/`IP` you used to generate the API token.

<br />

```shell
curl -X POST http://<USERNAME>:<TOKEN>@<URL>:8080/job/day1/job/tony-stark-checkout/buildWithParameters\?BRANCH_NAME\=origin/main
```

<br />

or 

<br />

```shell
curl -X POST http://<USERNAME>:<TOKEN>@<URL>:8080/job/day1/job/tony-stark-checkout/build
```

<br />

### Git Branches Dynamic Fetch

- Go to Manage Jenkins > Manage Plugins and click on the available tab.

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-plugin-available.png)

<br />

- Search for git-parameter and install it without restart

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-git-parameter-plugin.png)

<br />

- Once the installation is done, restart Jenkins by URL.

`http://your_jenkins_url:8080/restart`

- Go and configure the <team_name>-checkout job and under the "General Section" click on the "This project is parameterized" and remove the existing string parameter

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-paramaters.png)

<br />

- Click on "Git Parameter" and provide the name "BRANCH_NAME", Parameter type "Branch" and Default value "master"

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-git-parameter.png?raw=true)

<br />

- Click on the "Build with Parameters" and build the job. You will see all the remote branches listed.

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-build-with-parms-branch.png?raw=true)



<br /> <br />

### **<ins>Previous</ins>**: [Manage Projects](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/03_Manage_Projects) &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; **<ins>Next</ins>**: [Agents](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/05_Agents)