# Java Application Automated Deployment with Docker Swarm

## Tools used:

- GitHub - Source Code Management
- SonarQube - Code Quality Analysis
- Maven - Code Building
- Nexus - Artifact Registry
- Docker - Creating Application Image and Deploying the Application in Containers
- Trivy - Docker Image Scan
- Docker Registry - Push and Store Images in Repositories such as DockerHub
- Docker Compose and Docker Stack - Deploy Application in Cluster for High Availability with Replicas
- Jenkins - Automating the entire workflow using pipelines
- Tomcat - Deploying Application in an app-server

## Overview

This project demonstrates the end-to-end automation of deploying a Java-based web application using modern DevOps practices and tools.

The application consists of a Java backend service, frontend components, and a database service, all packaged and deployed as containerized applications using Docker. The complete software delivery lifecycle, from source code commit to production deployment, is automated through a Jenkins CI/CD pipeline.

The pipeline performs source code retrieval from GitHub, code quality analysis using SonarQube, application build and packaging with Maven, artifact storage in Nexus Repository Manager, container image creation using Docker, vulnerability scanning with Trivy, image publishing to DockerHub, and automated deployment to containerized environments.

For high availability and scalability, the application is deployed using Docker Compose and Docker Swarm Stack, enabling multiple container replicas across cluster nodes. The solution ensures consistent deployments, automated quality checks, security validation, and efficient application lifecycle management.

## Project Objectives

- Automate the build, test, and deployment process using Jenkins.
- Maintain source code in GitHub for version control and collaboration.
- Perform static code quality analysis using SonarQube.
- Build and package Java applications using Maven.
- Store build artifacts in Nexus Repository Manager.
- Containerize application components using Docker.
- Scan Docker images for vulnerabilities using Trivy.
- Publish Docker images to DockerHub.
- Deploy application services using Docker Compose and Docker Swarm.
- Achieve high availability through container replication across cluster nodes.
- Reduce manual intervention and ensure consistent, repeatable deployments.

## CI/CD Workflow

The application deployment process follows the workflow shown below:

```text
GitHub Repository
        ▼
Source Code Checkout
(Jenkins Pipeline)
        ▼
Code Quality Analysis
(SonarQube)
        ▼
Application Build
(Maven)
        ▼
Artifact Storage
(Nexus Repository)
        ▼
Docker Image Creation
(Application & Database Images)
        ▼
Container Image Security Scan
(Trivy)
        ▼
Push Images to DockerHub
(Container Registry)
        ▼
Deploy Services
(Docker Stack)
        ▼
Docker Swarm Cluster
(Manager + Worker Nodes)
        ▼
Application Available to Users
```