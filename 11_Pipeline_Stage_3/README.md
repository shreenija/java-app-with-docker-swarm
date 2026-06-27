# Pipeline Stage-3: Build the Application Using Maven

After completing the code quality analysis, build and package the Java application using Maven.

Add the following stage to the Jenkins pipeline:

```groovy
stage("App Build with Maven") {
    steps {
        sh 'mvn clean package'
        sh 'cp -r target Docker-app/'
    }
}
```


This stage compiles the source code, executes the configured Maven lifecycle, and generates the deployable WAR artifact.

The generated artifact is then copied to the **Docker-app** directory, which contains the Dockerfile and supporting files required for building the application container image. This ensures that the latest WAR file is packaged into the Docker image during the subsequent stages of the pipeline.