# Pipeline Stage-5: Build Docker Images

After storing the application artifact in Nexus, build Docker images for the application and database services.

If Jenkins encounters permission-related errors while executing Docker commands, ensure that the Jenkins user has the required access to the Docker daemon.

```bash
chmod 777 /var/run/docker.sock
```

The pipeline stage for building the Docker images is shown below:

```groovy
stage("Build Docker Images") {
    steps {
        sh 'docker build -t devstacksg/java-app:app Docker-app/'
        sh 'docker build -t devstacksg/java-app:db Docker-db/'
    }
}
```


This stage builds separate Docker images for:

- **Application Service** – Packages the generated WAR file into a Tomcat-based container.
- **Database Service** – Creates the database container image required by the application.