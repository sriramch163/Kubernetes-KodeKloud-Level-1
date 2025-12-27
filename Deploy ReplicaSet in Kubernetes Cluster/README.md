# Deploy ReplicaSet in Kubernetes Cluster

## About KodeKloud

This is a **Kubernetes Level-1** task from KodeKloud, a hands-on learning platform that provides real-world DevOps scenarios and practice environments. KodeKloud offers interactive labs with pre-configured environments to help learners master Kubernetes, Docker, and other cloud-native technologies through practical exercises.

## 📌 Task Objective

The objective of this task is to create a Kubernetes ReplicaSet to support application migration on a Kubernetes cluster. The ReplicaSet must run the nginx:latest image, maintain four replicas for high availability, and apply specific labels to enable identification and future service selection. This ensures consistent pod replication and validates core Kubernetes workload management concepts.

## Task Details

### Requirements:
- Create a ReplicaSet named nginx-replicaset
- Use nginx:latest container image
- Maintain exactly 4 replicas for high availability
- Apply specific labels (app: nginx_app, type: front-end)
- Ensure proper selector matching for pod management
- Validate ReplicaSet deployment and pod creation

### Key Learning Outcomes:
- Understanding ReplicaSet vs Pod differences
- Learning replica management and scaling concepts
- Working with YAML manifest files for ReplicaSets
- Implementing label selectors and pod templates
- Validating high availability configurations

### ReplicaSet Benefits:
- **High Availability**: Maintains desired number of pod replicas
- **Self-Healing**: Automatically replaces failed pods
- **Scalability**: Easy horizontal scaling of applications
- **Load Distribution**: Distributes traffic across multiple pods
- **Fault Tolerance**: Continues operation even if some pods fail

## ReplicaSet Components

### Key Specifications:
- **apiVersion**: apps/v1 (current stable API version)
- **kind**: ReplicaSet (resource type)
- **replicas**: 4 (desired number of pod instances)
- **selector**: matchLabels for pod identification
- **template**: Pod template for creating new instances

### Label Strategy:
- **app: nginx_app**: Application identifier
- **type: front-end**: Component type classification
- **Consistent labeling**: Same labels across metadata, selector, and template

## YAML Configuration Analysis

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: nginx-replicaset
  labels:
    app: nginx_app
    type: front-end
spec:
  replicas: 4
  selector:
    matchLabels:
      app: nginx_app
      type: front-end
  template:
    metadata:
      labels:
        app: nginx_app
        type: front-end
    spec:
      containers:
      - name: nginx-container
        image: nginx:latest
```

### Configuration Breakdown:
- **Metadata**: ReplicaSet name and labels
- **Spec.replicas**: Desired pod count (4)
- **Spec.selector**: Label selector for pod management
- **Template**: Pod specification for creating replicas

## Commands Used

### 1. Create YAML Manifest
```bash
vi nginx-replicaset.yaml
```
Creates and edits the ReplicaSet configuration file.

### 2. Deploy ReplicaSet
```bash
kubectl apply -f nginx-replicaset.yaml
```
Applies the ReplicaSet configuration to the cluster.

### 3. Verify ReplicaSet
```bash
kubectl get rs nginx-replicaset
```
Checks the ReplicaSet status and replica count.

## ReplicaSet vs Deployment

### ReplicaSet:
- Direct pod replica management
- No built-in update strategy
- Manual scaling and management
- Lower-level workload controller

### Deployment (Recommended):
- Manages ReplicaSets automatically
- Built-in rolling update strategy
- Rollback capabilities
- Higher-level abstraction

## Scaling Operations

### Manual Scaling:
```bash
kubectl scale rs nginx-replicaset --replicas=6
```

### Declarative Scaling:
Update replicas in YAML and reapply:
```bash
kubectl apply -f nginx-replicaset.yaml
```

## Monitoring and Troubleshooting

### Useful Commands:
```bash
kubectl get pods -l app=nginx_app
kubectl describe rs nginx-replicaset
kubectl get events --sort-by=.metadata.creationTimestamp
```

### Common Issues:
- **Selector Mismatch**: Labels don't match between selector and template
- **Resource Constraints**: Insufficient cluster resources for all replicas
- **Image Pull Errors**: Container image not available
- **Node Capacity**: Not enough nodes to distribute pods

## Files Description

- **nginx-replicaset.yaml**: ReplicaSet manifest with 4 nginx replicas
- **cmds.txt**: Commands used for creating and verifying the ReplicaSet
- **Commands/**: Screenshots of command execution and YAML configuration
- **Task/**: Task description and requirements screenshot

## Directory Structure

```
Deploy ReplicaSet in Kubernetes Cluster/
|-- Commands/
|   |-- cmds.png
|   `-- nginx-replicaset-yaml.png
|-- Task/
|   `-- task.png
|-- cmds.txt
|-- nginx-replicaset.yaml
`-- README.md
```

## Best Practices

### ReplicaSet Design:
- Use meaningful names and labels
- Set appropriate replica counts based on load
- Include resource requests and limits
- Configure health checks (readiness/liveness probes)

### Production Considerations:
- Use Deployments instead of direct ReplicaSets
- Implement proper monitoring and alerting
- Plan for node failures and maintenance
- Consider pod disruption budgets

### Label Management:
- Use consistent labeling strategy
- Include environment and version labels
- Enable service discovery through labels
- Facilitate debugging with descriptive labels

## Migration Support

This ReplicaSet configuration supports application migration by:
- Providing consistent pod replicas during transition
- Enabling gradual traffic shifting with labels
- Supporting service endpoint management
- Facilitating rollback scenarios if needed