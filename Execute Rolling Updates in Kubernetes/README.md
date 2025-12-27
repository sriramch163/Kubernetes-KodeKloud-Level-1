# Execute Rolling Updates in Kubernetes

## About KodeKloud

This is a **Kubernetes Level-1** task from KodeKloud, a hands-on learning platform that provides real-world DevOps scenarios and practice environments. KodeKloud offers interactive labs with pre-configured environments to help learners master Kubernetes, Docker, and other cloud-native technologies through practical exercises.

## 📌 Task Objective

The objective of this task is to perform a rolling update on an existing Kubernetes Deployment named nginx-deployment by upgrading the container image to nginx:1.17. The update must be executed in a way that ensures zero downtime, allowing existing pods to be replaced gradually while maintaining application availability. After the update, all pods must be verified to be in a Running and Ready state, confirming a successful deployment.

## Task Details

### Requirements:
- Perform rolling update on existing nginx-deployment
- Upgrade container image to nginx:1.17
- Ensure zero downtime during the update process
- Maintain application availability throughout the update
- Verify all pods are Running and Ready after update

### Key Learning Outcomes:
- Understanding Kubernetes rolling update strategy
- Learning deployment update mechanisms
- Working with image version upgrades
- Implementing zero-downtime deployments
- Monitoring deployment rollout status

### Rolling Update Benefits:
- **Zero Downtime**: Application remains available during updates
- **Gradual Rollout**: Pods are updated incrementally
- **Rollback Capability**: Easy rollback to previous versions
- **Health Checks**: Automatic verification of new pod health
- **Resource Efficiency**: Controlled resource usage during updates

## Rolling Update Process

### Update Strategy:
1. **RollingUpdate**: Default strategy that replaces pods gradually
2. **Recreate**: Terminates all pods before creating new ones

### Update Parameters:
- **maxUnavailable**: Maximum pods that can be unavailable during update
- **maxSurge**: Maximum pods that can be created above desired replica count

### Actual Commands Used:
1. `kubectl get deployment nginx-deployment` - Check current deployment status
2. `kubectl get pods` - View current pod status before update
3. `kubectl set image deployment/nginx-deployment nginx-container=nginx:1.17` - Update container image
4. `kubectl rollout status deployment/nginx-deployment` - Monitor rollout progress
5. `kubectl get pods` - Verify new pod status after update
6. `kubectl describe deployment nginx-deployment | grep -i image` - Confirm image update

## Deployment Lifecycle

### Phases:
1. **Progressing**: Update is in progress
2. **Complete**: Update completed successfully
3. **Failed**: Update failed and needs attention

### Verification Steps:
- Check rollout status
- Verify pod readiness
- Confirm image version
- Test application functionality

## Rollback Capabilities

### Emergency Rollback:
- `kubectl rollout undo deployment/nginx-deployment`
- `kubectl rollout undo deployment/nginx-deployment --to-revision=2`

### History Management:
- View rollout history
- Compare different revisions
- Selective rollback to specific versions

## Command Workflow

### Pre-Update Verification:
```bash
kubectl get deployment nginx-deployment
kubectl get pods
```
These commands check the current state of the deployment and pods before starting the update.

### Rolling Update Execution:
```bash
kubectl set image deployment/nginx-deployment nginx-container=nginx:1.17
```
This command triggers the rolling update by changing the container image to nginx:1.17.

### Update Monitoring:
```bash
kubectl rollout status deployment/nginx-deployment
```
Monitors the progress of the rolling update and waits for completion.

### Post-Update Verification:
```bash
kubectl get pods
kubectl describe deployment nginx-deployment | grep -i image
```
Verifies that all pods are running with the new image version.

## Files Description

- **cmds.txt**: Contains the actual kubectl commands used for the rolling update
- **Commands/**: Screenshots of rolling update commands and execution
  - **cmd - 1.1.png**: First set of rolling update commands
  - **cmd - 1.2.png**: Second set of verification commands
- **Task/**: Task description and requirements screenshot

## Directory Structure

```
Execute Rolling Updates in Kubernetes/
|-- Commands/
|   |-- cmd - 1.1.png
|   `-- cmd - 1.2.png
|-- Task/
|   `-- task.png
|-- cmds.txt
`-- README.md
```

## Best Practices

- Always test updates in non-production environments first
- Set appropriate readiness and liveness probes
- Configure proper resource limits for smooth updates
- Monitor application metrics during rollouts
- Keep rollout history for quick rollbacks
- Use semantic versioning for container images

## Troubleshooting

### Common Issues:
- **Stuck Rollout**: Check pod events and logs
- **Failed Health Checks**: Verify readiness probe configuration
- **Resource Constraints**: Ensure sufficient cluster resources
- **Image Pull Errors**: Verify image availability and credentials