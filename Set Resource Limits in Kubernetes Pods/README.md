# Set Resource Limits in Kubernetes Pods

## About KodeKloud

This is a **Kubernetes Level-1** task from KodeKloud, a hands-on learning platform that provides real-world DevOps scenarios and practice environments. KodeKloud offers interactive labs with pre-configured environments to help learners master Kubernetes, Docker, and other cloud-native technologies through practical exercises.

## Objective of the Task

To create a Kubernetes Pod with proper resource limits and requests configured, ensuring efficient resource utilization and preventing resource starvation in the cluster by setting CPU and memory constraints.

## Task Details

### Requirements:
- Create a Pod with resource limits and requests
- Configure CPU and memory constraints
- Use YAML manifest for declarative configuration
- Apply resource management best practices
- Ensure proper resource allocation

### Key Learning Outcomes:
- Understanding Kubernetes resource management
- Learning the difference between requests and limits
- Working with YAML resource specifications
- Implementing resource governance policies
- Preventing resource contention in clusters

### Resource Management Concepts:

#### Resource Requests:
- **CPU Requests**: Minimum CPU guaranteed to the container
- **Memory Requests**: Minimum memory guaranteed to the container
- Used by scheduler for pod placement decisions

#### Resource Limits:
- **CPU Limits**: Maximum CPU the container can use
- **Memory Limits**: Maximum memory the container can use
- Prevents containers from consuming excessive resources

### Benefits of Resource Limits:
- **Resource Isolation**: Prevents noisy neighbor problems
- **Cluster Stability**: Protects cluster from resource exhaustion
- **Cost Optimization**: Better resource utilization and planning
- **Performance Predictability**: Consistent application performance
- **Quality of Service**: Enables QoS classes (Guaranteed, Burstable, BestEffort)

## Commands Used

The task utilizes these commands:
- `vi pod.yaml` - Edit the Pod manifest with resource specifications
- `kubectl create -f pod.yaml` - Create the Pod from the YAML file

## Resource Units

### CPU:
- Measured in CPU units (cores)
- 1 CPU = 1000m (millicores)
- Examples: 100m, 0.5, 2

### Memory:
- Measured in bytes
- Units: Ki, Mi, Gi, Ti
- Examples: 128Mi, 1Gi, 2Gi

## Quality of Service Classes

1. **Guaranteed**: Requests = Limits for all containers
2. **Burstable**: At least one container has requests < limits
3. **BestEffort**: No requests or limits specified

## Files Description

- **cmds.txt**: Contains the commands for creating and editing the Pod manifest
- **Commands/**: Screenshots of command execution and YAML configuration
- **Task/**: Task description and requirements screenshot

## Directory Structure

```
Set Resource Limits in Kubernetes Pods/
|-- Commands/
|   |-- cmds.png
|   `-- pod-yaml.png
|-- Task/
|   `-- task.png
|-- cmds.txt
`-- README.md
```

## Best Practices

- Always set resource requests for production workloads
- Set appropriate limits to prevent resource hogging
- Monitor actual resource usage to optimize settings
- Use resource quotas at namespace level
- Consider application requirements when setting limits