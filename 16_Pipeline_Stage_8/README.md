# Pipeline Stage-8: Deploy the Application Using Docker Stack

After the Docker images are published to DockerHub, deploy the application and database services to the Docker Swarm cluster using Docker Stack.

A `compose.yml` file is used to define the application architecture, including:

- Application and database services
- Docker images to be deployed
- Service replicas for high availability
- Network configuration
- Port mappings and service dependencies

Here is how the `compose.yml` look like -

```yaml
version: "3.9"

services:
  devopsdb:
    image: devstacksg/java-app:db
    ports:
      - "3306:3306"
    deploy:
      replicas: 3
    networks:
      - mynetwork1
      - mynetwork2

  application:
    image: devstacksg/flmjava-app:app
    ports:
      - "1111:8080"
    deploy:
      replicas: 3
    depends_on:
      - devopsdb
    networks:
      - mynetwork2
      - mynetwork1

networks:
  mynetwork1:
  mynetwork2:
```

![Docker Stack Compose File](images/docker-stack-compose.png)

Add the following stage to the Jenkins pipeline:

```groovy
stage("Deploy with Docker Stack") {
    steps {
        sh 'docker stack deploy -c compose.yml java-app'
    }
}
```

This stage deploys the stack to the Docker Swarm cluster and automatically schedules the configured service replicas across the available cluster nodes.

## Save and Run the Pipeline

![alt text](image.png)

## Verify the Deployment

To view the deployed services:

```bash
docker service ls
```

To inspect the tasks and node placement of a specific service:

```bash
docker service ps <service-name>
```

![alt text](image-1.png)

These commands help verify the deployment status and identify the nodes hosting each service replica.

## Access the Application

Once the deployment is complete, the application can be accessed using the published application port configured in the Docker Stack.

```text
http://<public-ip>:1111
```

Since the services are deployed using Docker Swarm, the application remains accessible through the Swarm cluster even when replicas are distributed across multiple nodes.

![alt text](image-2.png)

![alt text](image-3.png)

![alt text](image-4.png)