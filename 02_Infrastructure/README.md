# Infrastructure Setup

To ensure high availability, better resource utilization, and isolation of services, each DevOps tool is deployed on a dedicated Amazon EC2 instance.

This approach prevents resource contention between services and allows independent management, scaling, and maintenance of each component within the CI/CD ecosystem.

The selected EC2 instance types are based on the expected workload and resource requirements of each tool.

## Servers (EC2-Instances) used:

| Server | Purpose | Instance Type | Storage |
|---------|---------|---------------|---------|
| Jenkins | Install Jenkins here and use this as Jenkins Master Node. | c7i-flex.large | 10GB EBS |
| Docker Swarm Manager | Deploy Application into Containers (Tomcat based). | m7i-flex.large | 28GB EBS |
| Worker Nodes | To add as Docker worker nodes in the Cluster. | t3.micro | 10GB EBS |
| Nexus | Use this to run Nexus to store Application Artifacts (.war files). | c7i-flex.large | 12GB EBS |