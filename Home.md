## Jenkins

### Overview
* Please work in a group
1. If we are remote, we have break-out rooms!
2. We will be running a lot of instances
3. Dev-ops is maddening

* We will let a fun service decide your team name: http://creativityforyou.com/combomaker.html
* Select a leader of your group, they will need a public Github account and generate a token.
* The leader should provide a token to the administrator, via virtual chat, slack, or email.
 
### Prerequisites
* Development and Testing knowledge
* VM [ publicly accessible ]
* local docker installation[ If not VM ]
* Github Account


## Labs detail

A handy guide to learn and set up Jenkins in a simple way. This tutorial contains & covers many aspects of Jenkins.

### Labs

Please find below Jenkins labs with respective sub-topics.

* [Jenkins setup](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/01_Jenkins_Setup)
    - [Manual Jenkins setup](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/01_Jenkins_Setup#manual-jenkins-setup)
        - [Install Jenkins - Debian](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/01_Jenkins_Setup#install-jenkins---debian)
        - [Installation on Linux(Debian) System](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/01_Jenkins_Setup#installation-on-linuxdebian-system)
        - [Installing Maven](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/01_Jenkins_Setup#installing-maven)
    - [Advanced/Optional](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/01_Jenkins_Setup#advancedoptional)
        - [Installing Jenkins using Docker](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/01_Jenkins_Setup#installing-jenkins-using-docker)

* [Manage Jenkins](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/02_Manage_Jenkins)
    - [Configuring the team name in Jenkins](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/02_Manage_Jenkins#configuring-the-team-name-in-jenkins)
    - [Configure Jenkins with Domain Name](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/02_Manage_Jenkins#configure-jenkins-with-domain-name)
    - [Restricting Jenkins with convention](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/02_Manage_Jenkins#restricting-jenkins-with-convention)
    - [Enabled Maven and Java Support](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/02_Manage_Jenkins#enabled-maven-and-java-support)

* [Manage project](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/03_Manage_Projects)
    - [Freestyle Job which will execute at every 5 min](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/03_Manage_Projects#freestyle-job-which-will-execute-at-every-5-min)
    - [Jenkins Job modification to run only when a new commit is made](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/03_Manage_Projects#jenkins-job-modification-to-run-only-when-a-new-commit-is-made)
    - [Downstream Maven Project](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/03_Manage_Projects#downstream-maven-project)
    - [Workspace Cleanup Downstream Job](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/03_Manage_Projects#workspace-cleanup-downstream-job)
    - [Build History Changes](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/03_Manage_Projects#build-history-changes)
    - [Branch as a Parameter modifications](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/03_Manage_Projects#branch-as-a-parameter-modifications)

* [Playing with plugins](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/04_Playing_with_Plugins)
   - [Create a folder using the Folder plugin](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/04_Playing_with_Plugins#create-a-folder-using-the-folder-plugin)
   - [Configuring a Maven Job](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/04_Playing_with_Plugins#configuring-a-maven-job)
   - [Installing Build Monitor Plugin](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/04_Playing_with_Plugins#installing-build-monitor-plugin)
   - [Installing Monitoring Plugin](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/04_Playing_with_Plugins#installing-build-monitor-plugin)
   - [Git Branches Dynamic Fetch](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/04_Playing_with_Plugins#git-branches-dynamic-fetch)

* [Authentication and Authorization](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/05_Authentication_and_Authorization)
   - [Pre-requisites](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/05_Authentication_and_Authorization#pre-requisites)
   - [Create User in Jenkins](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/05_Authentication_and_Authorization#create-user-in-jenkins)
   - [Creating Groups in Jenkins and assigning people to Group](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/05_Authentication_and_Authorization#creating-groups-in-jenkins-and-assigning-people-to-group)
   - [Giving Access to Dev And DevOps group to users](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/05_Authentication_and_Authorization#giving-access-to-dev-and-devops-group-to-users)
   - [Dev User with Edit Access on Job](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/05_Authentication_and_Authorization#dev-user-with-edit-access-on-job)

* [Agents](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/06_Agents)
   - [Pre-requisites](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/06_Agents#pre-requisites)
   - [Adding Jenkins Slave](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/06_Agents#adding-jenkins-slave)
   - [Restricting slave for one job at a time.](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/06_Agents#restricting-slave-for-one-job-at-a-time)
   - [Jenkins Job to print Node name](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/06_Agents#jenkins-job-to-print-node-name)
   - [Adding time duration on slave](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/06_Agents#adding-time-duration-on-slave)
   - [Advance](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/06_Agents#advance)
       - [EC2 Agent as slave Jenkins](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/06_Agents#ec2-agent-as-slave-jenkins)

* [Code Quality](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/07_Code_Quality)
    - [Jenkins Job with Commit](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/07_Code_Quality#jenkins-job-with-commit)
    - [Code Stability Downstream Job](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/07_Code_Quality#code-stability-downstream-job)
    - [Code Quality Downstream Job](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/07_Code_Quality#code-quality-downstream-job)
    - [Slack and Email Notification](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/07_Code_Quality#slack-and-email-notification)

* [Continuous Integration](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/08_Continous_Integration)
    - [Adding a Downstream Job for Code Coverage Analysis](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/08_Continous_Integration#adding-a-downstream-job-for-code-coverage-analysis)
    - [Downstream project for Generating Artifact](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/08_Continous_Integration#downstream-project-for-generating-artifact)
    - [Notification](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/08_Continous_Integration#notification)

* [Pipeline Section](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/09_Pipeline_Section)
    - [Hello World Job](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/09_Pipeline_Section#hello-world-job)
    - [Parameter in Jenkins Pipeline](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/09_Pipeline_Section#parameter-in-jenkins-pipeline)
    - [Printing Secret in Jenkins Pipeline](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/09_Pipeline_Section#printing-secret-in-jenkins-pipeline)
    - [Job Success and Failure Input](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/09_Pipeline_Section#job-success-and-failure-input)
    - [Pipeline Post Analysis](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/09_Pipeline_Section#pipeline-post-analysis)

* [Declarative Pipeline](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/10_Declaritive_Pipeline)
    - [Pipeline with Commit](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/10_Declaritive_Pipeline#pipeline-with-commit)
    - [Code Stability check-in Pipeline](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/10_Declaritive_Pipeline#code-stability-check-in-pipeline)
    - [Code Quality check in Pipeline](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/10_Declaritive_Pipeline#code-quality-check-in-pipeline)
    - [Code Coverage check-in Pipeline](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/10_Declaritive_Pipeline#code-coverage-check-in-pipeline)
    - [Adding Email and Slack Notifications](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/10_Declaritive_Pipeline#adding-email-and-slack-notifications)

* [Scripted Pipeline](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/11_Scripted_Pipeline)
    - [Pipeline with Commit](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/11_Scripted_Pipeline#pipeline-with-commit)
    - [Code Stability Checks](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/11_Scripted_Pipeline#code-stability-checks)
    - [Code Quality Checks](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/11_Scripted_Pipeline#code-quality-checks)
    - [Code Coverage Checks](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/11_Scripted_Pipeline#code-coverage-checks)
    - [Main Function](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/11_Scripted_Pipeline#main-function)

<br /> <br />

### &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; **<ins>Next</ins>**: [Jenkins Setup](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/01_Jenkins_Setup)