# Pipeline Stage-1: Retrieve Source Code from GitHub

The first stage of the pipeline retrieves the latest application source code from the GitHub repository.

```groovy
stage("Get Code from GitHub") {
    steps {
        git 'https://github.com/devstack-sg/dockerwebapp.git'
    }
}
```

This stage clones the repository into the Jenkins workspace on the Docker Swarm Manager node, making the application source code available for subsequent build, analysis, and deployment stages.