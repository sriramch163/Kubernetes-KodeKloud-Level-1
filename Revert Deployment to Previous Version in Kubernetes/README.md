# Revert Deployment to Previous Version in Kubernetes

## About KodeKloud

This is a **Kubernetes Level-1** task from KodeKloud, a hands-on learning platform that provides real-world DevOps scenarios and practice environments. KodeKloud offers interactive labs with pre-configured environments to help learners master Kubernetes, Docker, and other cloud-native technologies through practical exercises.

## 📌 Task Objective

The objective of this task is to roll back the Kubernetes Deployment named nginx-deployment to its previous stable revision after a faulty release introduced a bug. The rollback must restore the last known working version while ensuring application availability and confirming that all pods return to a Running and Ready state.

## Task Details

### Requirements:
- Roll back nginx-deployment to previous stable revision
- Restore last known working version after faulty release
- Ensure application availability during rollback
- Verify all pods return to Running and Ready state
- Confirm successful rollback completion

### Key Learning Outcomes:
- Understanding Kubernetes rollback mechanisms
- Learning deployment revision management
- Working with rollout history and undo operations
- Implementing disaster recovery procedures
- Monitoring rollback status and verification

### Rollback Benefits:
- **Quick Recovery**: Rapid restoration to working state
- **Minimal Downtime**: Fast rollback with minimal service interruption
- **Version Control**: Access to deployment history and revisions
- **Safety Net**: Confidence to deploy knowing rollback is available
- **Operational Resilience**: Enhanced system reliability

## Commands Breakdown

The task uses these kubectl commands:

### 1. Check Rollout History
```bash
kubectl rollout history deployment/nginx-deployment
```
- Lists all deployment revisions
- Shows revision numbers and change causes
- Helps identify the target rollback version

### 2. Perform Rollback
```bash
kubectl rollout undo deployment/nginx-deployment
```
- Rolls back to the previous revision
- Automatically triggers rolling update in reverse
- Maintains zero-downtime rollback

### 3. Monitor Rollback Status
```bash
kubectl rollout status deployment/nginx-deployment
```
- Tracks rollback progress
- Confirms successful completion
- Shows deployment status updates

### 4. Verify Pod Status
```bash
kubectl get pods
```
- Lists all pods and their current state
- Confirms pods are Running and Ready
- Validates successful rollback

## Rollback Scenarios

### Common Rollback Triggers:
- **Application Bugs**: New version introduces critical bugs
- **Performance Issues**: Degraded application performance
- **Configuration Errors**: Incorrect environment variables or settings
- **Dependency Problems**: Missing or incompatible dependencies
- **Security Vulnerabilities**: Newly discovered security issues

### Rollback Types:
- **Immediate Rollback**: Roll back to previous revision
- **Targeted Rollback**: Roll back to specific revision number
- **Partial Rollback**: Roll back specific components only

## Advanced Rollback Operations

### Specific Revision Rollback:
```bash
kubectl rollout undo deployment/nginx-deployment --to-revision=2
```

### View Specific Revision Details:
```bash
kubectl rollout history deployment/nginx-deployment --revision=3
```

### Pause/Resume Rollout:
```bash
kubectl rollout pause deployment/nginx-deployment
kubectl rollout resume deployment/nginx-deployment
```

## Deployment Revision Management

### Revision Retention:
- Default: 10 revisions kept in history
- Configurable via `revisionHistoryLimit`
- Older revisions automatically cleaned up

### Change Tracking:
- Each deployment change creates new revision
- Annotations track change causes
- Timestamps record deployment times

## Files Description

- **cmds.txt**: Contains the kubectl commands for rollback operations
- **Commands/**: Screenshots of command execution
- **Task/**: Task description and requirements screenshot
- **verify.png**: Verification screenshot showing successful rollback

## Directory Structure

```
Revert Deployment to Previous Version in Kubernetes/
|-- Commands/
|   `-- cmds.png
|-- Task/
|   `-- task.png
|-- cmds.txt
|-- verify.png
`-- README.md
```

## Best Practices

### Pre-Rollback:
- Always check rollout history before rollback
- Identify the target revision for rollback
- Ensure sufficient cluster resources
- Notify stakeholders about the rollback

### During Rollback:
- Monitor rollback progress continuously
- Watch for any error messages or warnings
- Verify application functionality after rollback
- Check application logs for any issues

### Post-Rollback:
- Confirm all pods are healthy
- Test critical application functionality
- Document the rollback reason and outcome
- Plan for fixing the original issue

## Troubleshooting

### Common Issues:
- **Stuck Rollback**: Check pod events and resource constraints
- **Failed Health Checks**: Verify readiness probe configuration
- **Image Pull Errors**: Ensure previous image is still available
- **Resource Conflicts**: Check for resource quota limitations

### Recovery Actions:
- Use `kubectl describe` for detailed error information
- Check pod logs for application-specific errors
- Verify network policies and service configurations
- Consider manual pod deletion if stuck in terminating state