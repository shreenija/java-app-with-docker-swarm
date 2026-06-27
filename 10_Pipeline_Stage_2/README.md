# Pipeline Stage-2: Perform Code Quality Analysis with SonarQube

To integrate code quality and security checks into the CI/CD pipeline, deploy a SonarQube instance and configure it with Jenkins.

Start a SonarQube container on the Docker Swarm Manager node:

```bash
docker run -itd --name sonarqube -p 9000:9000 sonarqube:lts-community
```
![alt text](image.png)

Access SonarQube through:

```text
http://<server-ip>:9000
```

![alt text](image-1.png)

Log in using the default credentials, update the password.

![alt text](image-2.png)

Select **Manually** option to create a new project for the application.

![alt text](image-3.png)

Configure the details as per your requirement.

Provide the default branch of the repo (**main** in our case).

![alt text](image-4.png)

Click on **With Jenkins** with which we are going to integrate SonarQube.

![alt text](image-5.png)

Select **GitHub** as the source code platform and follow the SonarQube-provided integration steps for Jenkins.

![alt text](image-6.png)

Before configuring SonarQube analysis within the Jenkins pipeline, review and complete the steps provided under **Analysis Prerequisites** in the project setup guide.

![alt text](image-7.png)

Follow the instructions given under the **SonarQube Scanner Plugin**.

![alt text](image-8.png)

From the Jenkins Dashboard, navigate to **Manage Jenkins → Manage Plugins** and install the **SonarQube Scanner** plugin.

![alt text](image-9.png)

Back at the Jenkins Dashboard, navigate to **Credentials → System** from the left navigation.

Click the **Global credentials (unrestricted)** link in the **System** table.

![alt text](image-10.png)

Click **Add credentials** in the left navigation and add the following information:

- **Kind:** Secret Text
- **Scope:** Global

![alt text](image-11.png)

- **Secret:** Generate a token at **User → My Account → Security** in SonarQube.

![alt text](image-12.png)
![alt text](image-13.png)

Copy the Generated Token and Paste it Over the Jenkins Secrets configuration.

Click **OK**.

![alt text](image-14.png)

From the Jenkins Dashboard, navigate to **Manage Jenkins → Configure System**.

From the **SonarQube Servers** section, click **Add SonarQube**. Add the following information:

![alt text](image-15.png)

- **Name:** Give a unique name to your SonarQube instance.
- **Server URL:** Your SonarQube instance URL.
- **Credentials:** Select the credentials created during step 4.

![alt text](image-16.png)

Click **Save**.

Once all prerequisite steps have been completed, continue the SonarQube setup by selecting **Configure Analysis**.

![alt text](image-17.png)

As the Project is Java Based, click on **Maven** which we use to build the Application. It gives the steps to be added in the pipeline, add them in our pipeline stage.

![alt text](image-18.png)

Install Maven from **Manage Jenkins → Tools**.

![alt text](image-19.png)

Add the Maven tool configuration to the pipeline:

```groovy
tools {
    maven 'maven'
}
```

## Pipeline Stage

Add the following stage to perform code quality analysis:

```groovy
stage("CQA using SonarQube") {
    steps {
        script {
            withSonarQubeEnv() {
                sh "mvn clean verify sonar:sonar -Dsonar.projectKey=java-app"
            }
        }
    }
}
```

This stage executes the Maven build lifecycle and submits the analysis results to SonarQube for inspection.

![alt text](image-20.png)