# Step 6: Create a Jenkins Pipeline Job

Create a new Pipeline job from the Jenkins Dashboard to automate the application build, scan, packaging, and deployment workflow.

Navigate to:

```text
Jenkins Dashboard → New Item → Pipeline
```

Configure the pipeline to execute on the Jenkins Agent associated with the Docker Swarm Manager node by specifying the `prod` label.

```groovy
pipeline {
    agent {
        node {
            label 'prod'
        }
    }

    stages {

    }
}
```

This ensures that all pipeline stages are executed on the Docker Swarm Manager node, providing direct access to Docker, Docker Compose, and Docker Swarm resources required for application deployment.