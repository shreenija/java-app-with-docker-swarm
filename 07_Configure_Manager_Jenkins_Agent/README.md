# Step 5: Configure the Docker Swarm Manager as a Jenkins Agent

To execute build and deployment stages directly on the Docker Swarm environment, add the Swarm Manager node as a Jenkins Agent.

Before configuring the node, install Java on the Docker Swarm Manager server to enable Jenkins agent communication.

```bash
yum install java-21-amazon-corretto -y
```

From the Jenkins Dashboard:

```text
Manage Jenkins → Nodes → New Node
```

![alt text](image.png)

Add the Docker Swarm Manager as a Jenkins Agent and assign the label:

```text
prod
```

Configure the required connection details and verify that the node connects successfully.

![alt text](image-1.png)

Install Git on the Docker Swarm Manager node:

```bash
yum install git -y
```
![alt text](image-2.png)