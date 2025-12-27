# Setup Kubernetes Namespaces and PODs

## About KodeKloud

This is a **Kubernetes Level-1** task from KodeKloud, a hands-on learning platform that provides real-world DevOps scenarios and practice environments. KodeKloud offers interactive labs with pre-configured environments to help learners master Kubernetes, Docker, and other cloud-native technologies through practical exercises.

## Objective of the Task

To create a Kubernetes namespace named dev and deploy a Pod named dev-nginx-pod inside that namespace using the nginx:latest container image, ensuring proper logical isolation of resources.

## Task Details

### Requirements:
- Create a Kubernetes namespace called "dev"
- Deploy a Pod named "dev-nginx-pod" in the dev namespace
- Use nginx:latest container image
- Demonstrate namespace-based resource isolation
- Verify namespace and pod creation

### Key Learning Outcomes:
- Understanding Kubernetes namespaces and their purpose
- Learning namespace creation and management
- Working with pods in specific namespaces
- Using kubectl with namespace context
- Implementing resource isolation strategies

### Namespace Benefits:
- **Resource Isolation**: Logical separation of cluster resources
- **Multi-tenancy**: Support for multiple teams/projects in one cluster
- **Resource Quotas**: Ability to set limits per namespace
- **Access Control**: Fine-grained RBAC policies per namespace
- **Organization**: Better resource organization and management

## Commands Breakdown

The task uses these kubectl commands:
- `kubectl create ns dev` - Creates the dev namespace
- `kubectl run dev-nginx-pod --image=nginx:latest -n dev` - Creates pod in dev namespace
- `kubectl get ns` - Lists all namespaces
- `kubectl -n dev get pods` - Lists pods in the dev namespace

## Namespace Concepts

### Default Namespaces:
- **default**: Default namespace for objects with no other namespace
- **kube-system**: Namespace for objects created by Kubernetes system
- **kube-public**: Readable by all users (including unauthenticated)
- **kube-node-lease**: Holds lease objects associated with each node

### Custom Namespaces:
- **dev**: Development environment (created in this task)
- **staging**: Staging environment
- **production**: Production environment

## Files Description

- **cmds.txt**: Contains the kubectl commands for namespace and pod creation
- **Commands/**: Screenshots of command execution
- **Task/**: Task description and requirements screenshot

## Directory Structure

```
Setup Kubernetes Namespaces and PODs/
|-- Commands/
|   `-- cmds.png
|-- Task/
|   `-- task.png
|-- cmds.txt
`-- README.md
```

## Best Practices

- Always specify namespace when working with resources
- Use meaningful namespace names (dev, staging, prod)
- Implement resource quotas for namespace isolation
- Apply consistent naming conventions across namespaces