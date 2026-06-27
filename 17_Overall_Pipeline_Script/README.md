# Complete Jenkins Pipeline

The following Jenkins Declarative Pipeline automates the complete application delivery workflow, including source code retrieval, code quality analysis, application build, artifact storage, Docker image creation, vulnerability scanning, image publication, and deployment to the Docker Swarm cluster.

```groovy
pipeline {
    agent {
        node {
            label 'dev'
        }
    }
    tools {
        maven 'maven'
    }
    stages {
        stage("Get code from GitHub") {
            steps {
                git 'https://github.com/devstack-sg/dockerwebapp.git'
            }
        }
        stage("CQA using SonarQube") {
            steps {
                script {
                    withSonarQubeEnv() {
                        sh "mvn clean verify sonar:sonar -Dsonar.projectKey=java-app"
                    }
                }
            }
        }
        stage("App Build with Maven") {
            steps {
                sh 'mvn clean package'
                sh 'cp -r target Docker-app/'
            }
        }
        stage("Nexus Artifact Registry") {
            steps {
                nexusArtifactUploader artifacts: [[artifactId: 'vprofile', classifier: '', file: 'target/vprofile-v2.war', type: 'war']], credentialsId: 'nexus_creds', groupId: 'com.visualpathit', nexusUrl: '54.196.183.110:8081', nexusVersion: 'nexus3', protocol: 'http', repository: 'java-app-repo', version: 'v2'
            }
        }
        stage("Build Docker Images") {
            steps {
                sh 'docker build -t devstacksg/java-app:app Docker-app/'
                sh 'docker build -t devstacksg/java-app:db Docker-db/'
            }
        }
    }
}
```

![Complete Jenkins Pipeline](images/complete-jenkins-pipeline.png)

## CI/CD Workflow Summary

- Developer commits code to GitHub.
- Jenkins pulls the latest source code.
- SonarQube performs code quality analysis.
- Maven builds the application and generates deployable artifacts.
- Artifacts are uploaded to Nexus Repository.
- Docker image is created using the generated artifact.
- Trivy scans the image for vulnerabilities.
- Docker image is pushed to DockerHub.
- Docker Compose/Docker Stack deploys the application.
- Application becomes accessible through deployed containers and services.