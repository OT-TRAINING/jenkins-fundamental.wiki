## Declarative Pipeline

In this lab we will create a Jenkins Declarative Pipeline for CI  :

- Create a Jenkins Pipeline that will kick start the CI process manually.
- Add a Stage in the pipeline to perform to Code stability.
- Add a Stage in the pipeline to perform code quality analysis.
- Add a Stage in the pipeline to perform code coverage analysis.
- Add a Stage in the pipeline to generate reports for code quality & analysis.
- Add a Stage in the pipeline to send Slack and Email notifications.

### Pipeline with Commit

- Create a pipeline Jenkins Job with "Declarative Pipeline CI" and add this snippet

<br />

```groovy
pipeline {
    agent any
    stages {
        stage("Clonning the codebase") {
            steps {
               git branch: 'main', url: 'https://github.com/OT-TRAINING/jenkins-fundamental.git'
            }
        }
    }
}
```

<br />

### Code Stability check-in Pipeline

- Configure the pipeline with this code

<br />

```groovy
pipeline {
    agent any
    stages {
        stage("Clonning the codebase") {
            steps {
               git branch: 'main', url: 'https://github.com/OT-TRAINING/jenkins-fundamental.git'
            }
        }
        stage("Code Stability") {
            steps {
               sh "cd SampleJavaWebApp; mvn clean package"
            }
        }
    }
}
```

<br />

### Code Quality check in Pipeline

- Configure the pipeline with this code

<br />

```groovy
pipeline {
    agent any
    stages {
        stage("Clonning the codebase") {
            steps {
               git branch: 'main', url: 'https://github.com/OT-TRAINING/jenkins-fundamental.git'
            }
        }
        stage("Code Stability") {
            steps {
               sh "cd SampleJavaWebApp; mvn -B clean package"
            }
        }
        stage("Code Quality") {
            steps {
               sh "cd SampleJavaWebApp; mvn -B checkstyle:checkstyle"
               recordIssues(tools: [checkStyle()])
            }
        }
    }
}
```

<br />

### Code Coverage check-in Pipeline

- Configure the pipeline with this code

<br />

```groovy
pipeline {
    agent any
    stages {
        stage("Clonning the codebase") {
            steps {
               git branch: 'main', url: 'https://github.com/OT-TRAINING/jenkins-fundamental.git'
            }
        }
        stage("Code Stability") {
            steps {
               sh "cd SampleJavaWebApp; mvn -B clean package"
            }
        }
        stage("Code Quality") {
            steps {
               sh "cd SampleJavaWebApp; mvn -B checkstyle:checkstyle"
               recordIssues(tools: [checkStyle()])
            }
        }
        stage("Code Coverage") {
            steps {
               sh "cd SampleJavaWebApp; mvn -B cobertura:cobertura"
               cobertura autoUpdateHealth: false, autoUpdateStability: false, coberturaReportFile: '**/target/site/cobertura/coverage.xml', conditionalCoverageTargets: '70, 0, 0', failUnhealthy: false, failUnstable: false, lineCoverageTargets: '80, 0, 0', maxNumberOfBuilds: 0, methodCoverageTargets: '80, 0, 0', onlyStable: false, sourceEncoding: 'ASCII', zoomCoverageChart: false
            }
        }
    }
}
```

<br />

### Adding Email and Slack Notifications

<br />

```groovy
pipeline {
    agent any
    stages {
        stage("Clonning the codebase") {
            steps {
               git branch: 'main', url: 'https://github.com/OT-TRAINING/jenkins-fundamental.git'
            }
        }
        stage("Code Stability") {
            steps {
               sh "cd SampleJavaWebApp; mvn -B clean package"
            }
        }
        stage("Code Quality") {
            steps {
               sh "cd SampleJavaWebApp; mvn -B checkstyle:checkstyle"
               recordIssues(tools: [checkStyle()])
            }
        }
        stage("Code Coverage") {
            steps {
               sh "cd SampleJavaWebApp; mvn -B cobertura:cobertura"
               cobertura autoUpdateHealth: false, autoUpdateStability: false, coberturaReportFile: '**/target/site/cobertura/coverage.xml', conditionalCoverageTargets: '70, 0, 0', failUnhealthy: false, failUnstable: false, lineCoverageTargets: '80, 0, 0', maxNumberOfBuilds: 0, methodCoverageTargets: '80, 0, 0', onlyStable: false, sourceEncoding: 'ASCII', zoomCoverageChart: false
            }
        }
        stage("Send Notitications") {
            steps {
                emailext body: '', subject: '', to: 'abhishek.dubey@opstree.com'
                slackSend message: 'Build is Successful'
            }
        }
    }
}
```

<br />



<br /> <br />

### **<ins>Previous</ins>**: [Pipeline Section](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/08_Pipeline_Section) &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; **<ins>Next</ins>**: [Scripted Pipeline](https://github.com/OT-TRAINING/jenkins-fundamental/wiki/10_Scripted_Pipeline)