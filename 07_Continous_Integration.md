## Continous Integration

In this lab we will explore how we can implement Continuous Integration using Jenkins:

- Add a downstream Jenkins job that will perform code coverage analysis.
- Add a downstream Jenkins job that will perform generate the artifact.
- If any of the steps fail a Slack and Email notification should be sent

## Adding a Downstream Job for Code Coverage Analysis

- First, we have to install `cobertura` plugin into the system.

- Create a freestyle Job name with "Code Coverage" and add your forked Github repo under the SCM section.

<br />

![](https://github.com/Opstree-Learning/jenkins-lab/raw/master/screenshots/jenkins-code-checkout.png)

<br />

- Add this section in "Execute Shell"

```shell
cd SampleJavaWebApp; mvn cobertura:cobertura
```

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-code-coverage-execute-shell.png)

<br />

- In "Post-build Actions" and select "Publish Cobertura Coverage Report"

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-code-coverage-report-trigger.png)

<br />

- You will see a report like this

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-code-coverage-report.png)

<br />

- Again Configure the "Code Checkout" and go to "Post-build Actions" and click on Build other Projects and add "Code Coverage" as a project

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-code-checkout-coverage.png)

<br />

### Downstream project for Generating Artifact

- Create a freestyle Job name with "Artifact Generation" and add your forked Github repo under the SCM section.

<br />

![](https://github.com/Opstree-Learning/jenkins-lab/raw/master/screenshots/jenkins-code-checkout.png)

<br />

- Add this section in "Execute Shell"

```shell
cd SampleJavaWebApp; mvn clean package
```

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-artifact-execute-shell.png)

<br />

- In "Post-build Actions" and select "Archive the Artifacts"

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-artifact-archive.png)

<br />

- Again Configure the "Code Checkout" and go to "Post-build Actions" and click on Build other Projects and add "Artifact Generation" as a project

<br />

![](https://github.com/OT-TRAINING/jenkins-fundamental/blob/main/screenshots/jenkins-artifact-post-build.png)

<br />

### Notification

Follow the [notification steps](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/07_Code_Quality#slack-and-email-notification) from [Code Quality Lab](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/07_Code_Quality)



<br /> <br />

### **<ins>Previous</ins>**: [Code Quality](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/06_Code_Quality) &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; **<ins>Next</ins>**: [Pipeline Section](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/08_Pipeline_Section)