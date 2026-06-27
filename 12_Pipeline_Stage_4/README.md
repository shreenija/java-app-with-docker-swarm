Pipeline Stage-4: Store Build Artifacts in Nexus Repository


To maintain versioned application artifacts and support centralized artifact management, deploy a Nexus Repository Manager instance on a dedicated server.
Install java with-


yum install java-21-amazon-corretto -y


Switch to /opt with cd /opt and download the tar file of the nexus binaries with-


wget https://download.sonatype.com/nexus/3/nexus-3.92.3-01-linux-x86_64.tar.gz


Untar the file with-
tar -xzvf nexus-3.92.3-01-linux-x86_64.tar.gz 


This lists out the below files-

![alt text](image.png)

Add a new user named nexus with-
useradd nexus


Assign the extracted Nexus directories to the dedicated Nexus user:
chown -R nexus:nexus nexus-3.92.3-01 sonatype-work/

Switch to the Nexus user and start the Nexus service:
su - nexus
cd /opt/nexus-3.92.3-01/bin
./nexus start

Once the service starts, access the Nexus web console using:
http://<nexus-server-ip>:8081

After the application initialization is complete, the Nexus Repository Manager dashboard should be accessible through the browser.

![alt text](image-1.png)

Log in to the Nexus web console using the default administrator account:
Username: admin
Password: Retrieve the initial password from the Nexus server using:
 cat /opt/sonatype-work/nexus3/admin.password        
Copy the generated password and use it to sign in. After successful login, complete the initial setup and update the administrator password as prompted.
Go to Settings → Repositories

![alt text](image-2.png)

Configure a Maven Hosted Repository to store application artifacts. While creating the repository, set the deployment policy to Allow Redeploy if artifact updates are required.

![alt text](image-3.png)


![alt text](image-4.png)


Configure Jenkins Integration
Install the Nexus Artifact Uploader plugin in Jenkins and configure the Nexus server credentials.

![alt text](image-5.png)

Navigate to Pipeline Syntax in Jenkins and select the Nexus Artifact Uploader option. Provide the Nexus server URL, repository name, artifact details, and the stored Nexus credentials. Generate the pipeline snippet and add it to the Jenkins pipeline stage for artifact upload.

Use the application's pom.xml file to identify the required artifact details such as:
Group ID
Artifact ID
Version
Packaging Type

![alt text](image-6.png)

While configuring the Nexus Artifact Uploader, specify the repository name created in Nexus as the target repository. 


Set the artifact type to war and provide the path to the generated artifact file in the format:
                              target/<ArtifactID>-<Version>.war

![alt text](image-7.png)


Add the following stage to the Jenkins pipeline:
stage("Nexus Artifact Registry"){
            steps{
                nexusArtifactUploader artifacts: [[artifactId: 'vprofile', classifier: '', file: 'target/vprofile-v2.war', type: 'war']], credentialsId: 'nexus_creds', groupId: 'com.visualpathit', nexusUrl: '54.196.183.110:8081', nexusVersion: 'nexus3', protocol: 'http', repository: 'java-app-repo', version: 'v2'
            }
        }



This stage uploads the generated WAR file to the configured Nexus repository, making it available for version tracking, artifact management, and future deployments.
