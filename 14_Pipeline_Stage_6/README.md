# Pipeline Stage-6: Scan Docker Images with Trivy

Before publishing Docker images to a container registry, perform a security scan to identify known vulnerabilities and misconfigurations.

Install Trivy on the Docker Swarm Manager node:

```bash
curl -sfL https://raw.githubusercontent.com/aquasecurity/trivy/main/contrib/install.sh | sudo sh -s -- -b /usr/local/bin
```
![alt text](image.png)

Verify the installation:

```bash
trivy version
```

Add the following stage to the Jenkins pipeline:

```groovy
stage("Trivy Image Scan") {
    steps {
        sh 'trivy image devstacksg/java-app:app'
        sh 'trivy image devstacksg/java-app:db'
    }
}
```



This stage scans both the application and database images for security vulnerabilities before they are published to the container registry.