# Step 2: Install Docker and Docker Compose

Install Docker on all Docker Swarm nodes (Manager and Worker nodes) to enable containerized application deployment.

```bash
yum install docker -y
systemctl start docker
```

Verify the installation:

```bash
docker --version
systemctl status docker
```

![alt text](image.png)

## Install Docker Compose

Docker Compose is required on the Docker Swarm Manager node for defining and managing multi-container application deployments.

Install Docker Compose with these steps:

```bash
vim .bashrc
export PATH=$PATH:/usr/local/bin/
source .bashrc

# Download the current stable release of Docker Compose
sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose

# Apply executable permissions
sudo chmod +x /usr/local/bin/docker-compose

# Create a symbolic link
sudo ln -s /usr/local/bin/docker-compose /usr/bin/docker-compose

# Install using pip (Python package manager)
sudo yum install -y python3-pip
sudo pip3 install docker-compose

# Check version
docker-compose --version
```

Verify the installation:

```bash
docker-compose --version
```

![alt text](image-1.png)