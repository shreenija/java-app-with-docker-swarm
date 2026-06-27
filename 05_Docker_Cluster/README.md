# Step 3: Create a Docker Swarm Cluster

Initialize Docker Swarm on the designated Manager node to create the cluster.

```bash
docker swarm init
```

The command promotes the server as the Swarm Manager and generates a join token command that can be used to add other nodes to the cluster.

![alt text](image.png)

Execute the generated join command on each Worker node to add them to the Swarm cluster.

![alt text](image-1.png)
![alt text](image-2.png)

Once all nodes have joined successfully, verify the cluster membership from the Manager node:

```bash
docker node ls
```

![alt text](image-3.png)