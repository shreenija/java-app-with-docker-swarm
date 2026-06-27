# Step 4: Install and Configure Jenkins

Install Java, which is a prerequisite for running Jenkins.

```bash
yum install java-21-amazon-corretto -y
```

Add the Jenkins repository and install Jenkins:

```bash
wget -O /etc/yum.repos.d/jenkins.repo \
https://pkg.jenkins.io/rpm-stable/jenkins.repo

yum install jenkins -y
systemctl start jenkins
```

![alt text](image.png)

Install Git for source code management operations:

```bash
yum install git -y
```

Access Jenkins using:

```text
http://<jenkins-server-public-ip>:8080
```

Complete the initial setup wizard and log in to the Jenkins Dashboard.