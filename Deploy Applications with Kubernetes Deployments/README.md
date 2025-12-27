# Deploy Applications with Kubernetes Deployments

## About KodeKloud

This is a **Kubernetes Level-1** task from KodeKloud, a hands-on learning platform that provides real-world DevOps scenarios and practice environments. KodeKloud offers interactive labs with pre-configured environments to help learners master Kubernetes, Docker, and other cloud-native technologies through practical exercises.

## Objective of the Task

To create a Kubernetes Deployment named httpd that runs the httpd application using the container image httpd:latest, ensuring the application is managed by Kubernetes for availability and lifecycle operations.

## Task Details

### Requirements:
- Create a Kubernetes Deployment named "httpd"
- Use the Apache HTTP server image (httpd:latest)
- Leverage Kubernetes deployment features for application management
- Ensure proper lifecycle management and availability

### Key Learning Outcomes:
- Understanding Kubernetes Deployments vs Pods
- Working with kubectl deployment commands
- Learning deployment lifecycle management
- Understanding replica management and scaling
- Implementing declarative application deployment

### Deployment Benefits:
- **Self-healing**: Automatically replaces failed pods
- **Scaling**: Easy horizontal scaling of application instances
- **Rolling updates**: Zero-downtime application updates
- **Rollback**: Quick rollback to previous versions
- **Declarative management**: Desired state configuration

## Commands Used

The task utilizes simple kubectl commands to create and verify the deployment:
- `kubectl create deployment` - Creates a new deployment
- `kubectl get pods` - Verifies the deployment status

## Files Description

- **cmds.txt**: Contains the kubectl commands used for the deployment
- **Commands/**: Screenshots of command execution
- **Task/**: Task description and requirements screenshot

## Directory Structure

```
Deploy Applications with Kubernetes Deployments/
|-- Commands/
|   `-- cmds.png
|-- Task/
|   `-- task.png
|-- cmds.txt
`-- README.md
```

## Deployment vs Pod

This task demonstrates the difference between deploying a single Pod (previous task) and using a Deployment controller, which provides additional management capabilities and is the recommended approach for production applications.