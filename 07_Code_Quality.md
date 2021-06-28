## Code Quality

In this lab we will explore how we can implement Continuous Integration using Jenkins:

- Create a Jenkins job that will kick start the CI process if a commit is made
- Add a downstream Jenkins job that will perform code stability analysis
- Add a downstream Jenkins job that will perform code quality analysis
- If any of the steps fail a Slack and Email notification should be sent
- Also enable quality check reporting in Jenkins & Sonarqube

### Jenkins Job with Commit

- Go to Manage-Jenkins-> Manage Plugin and search Github plugin and install without restart

<br />

![](https://miro.medium.com/max/700/0*hJs3xncPq6ltul01.jpg)

<br />

- Go to your Github forked repo and click on settings and add webhook

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-github-webhook.png)

<br />

- Configure the Webhook for Jenkins trigger like this

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-github-webhook-config.png)

<br />

- Create a freestyle Job name with "Code Checkout" and add your forked Github repo under the SCM section.

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-code-checkout.png)

<br />

- Enable the Github Webhook Trigger

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-github-webhook-trigger.png)

<br />

### Code Stability Downstream Job

- Create a freestyle Job name with "Code Stability" and add your forked Github repo under the SCM section.

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-code-checkout.png)

<br />

- Add this section in "Execute Shell"

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-execute-shell-code-stability.png)

<br />

- Again Configure the "Code Checkout" and go to "Post-build Actions" and click on Build other Projects

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-code-stability-post.png)

<br />

### Code Quality Downstream Job

- Create a freestyle Job name with "Code Quality" and add your forked Github repo under the SCM section.

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-code-checkout.png)

<br />

- Add this section in "Execute Shell"

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-code-quality-execute-shell.png)

<br />

- Again Configure the "Code Checkout" and go to "Post-build Actions" and click on Build other Projects

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-code-quality-post.png)

<br />

- Go to Manage-Jenkins-> Manage Plugin and search warnings-ng and install without restart

- Configure the "Code Quality" job and go "Post-build Actions" and select "Record compiler warnings and static analysis reports"

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-checkstyle-report.png)

<br />

### Slack and Email Notification

- Go to the Manage Jenkins > Manage Plugins and install the "Email Extended Template" and "Slack Notification" template

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-email-plugin.png)

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-slack-notification.png)

<br />

- Go to the Manage Jenkins > Configure System > Extended E-mail Notification and ask the trainer for SMTP details and configure it like this

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-email-config2.png)

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-email-config.png)

<br />

- Go to the Manage Jenkins > Configure System > Slack and ask the trainer for slack details and configure it like this

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-slack-config.png)

<br />

- Go to "Code Checkout" job and go to post-build action and add "Editable Email Notification"

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-email-trigger.png)

<br />

- Also, add Slack Notification in a post-build action

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-slack-trigger.png)



<br /> <br />

### **<ins>Previous</ins>**: [Authentication and Authorization](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/06_Authentication_and_Authorization) &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; **<ins>Next</ins>**: [Continous Integration](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/08_Continous_Integration)