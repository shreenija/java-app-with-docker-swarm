# Pipeline Stage-7: Push Docker Images to DockerHub

After successfully building and scanning the Docker images, publish them to a container registry for deployment.

Install the Docker Pipeline plugin in Jenkins and configure DockerHub credentials in the Jenkins credential store.

![alt text](image.png)

Using Pipeline Syntax, generate a Docker Registry authentication snippet by selecting the configured DockerHub credentials. Incorporate the generated code into the pipeline stage responsible for pushing images.

![alt text](image-1.png)

Add the following stage to the Jenkins pipeline:

```groovy
stage("Push Images to DockerHub") {
    steps {
        script {
            withDockerRegistry(credentialsId: 'dockerhub-creds') {
                sh 'docker push devstacksg/java-app:app'
                sh 'docker push devstacksg/java-app:db'
            }
        }
    }
}
```

This stage authenticates with DockerHub and pushes the application and database images to the configured repository.