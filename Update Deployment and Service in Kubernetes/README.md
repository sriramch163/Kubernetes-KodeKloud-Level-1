# Update Deployment and Service in Kubernetes

## About KodeKloud

This is a **Kubernetes Level-1** task from KodeKloud, a hands-on learning platform that provides real-world DevOps scenarios and practice environments. KodeKloud offers interactive labs with pre-configured environments to help learners master Kubernetes, Docker, and other cloud-native technologies through practical exercises.

## 📌 Task Objective

The objective of this task is to update an existing Kubernetes application in place by modifying its Service and Deployment configurations. The changes include updating the Service NodePort, scaling the Deployment replicas, and upgrading the container image version—while ensuring zero resource deletion and uninterrupted application availability.

## Task Details

### Requirements:
- Update existing Service (nginx-service) NodePort configuration
- Scale existing Deployment (nginx-deployment) replica count
- Upgrade container image to latest version
- Maintain zero downtime during updates
- Ensure no resource deletion occurs
- Verify successful updates and application availability

### Key Learning Outcomes:
- Understanding in-place Kubernetes resource updates
- Learning Service configuration modifications
- Working with Deployment scaling operations
- Implementing rolling image updates
- Maintaining application availability during changes
- Troubleshooting container name mismatches

### Update Benefits:
- **Zero Downtime**: Rolling updates maintain service availability
- **In-Place Updates**: No resource recreation required
- **Scalability**: Dynamic replica adjustment
- **Version Control**: Controlled image upgrades
- **Operational Efficiency**: Live configuration changes

## Commands Used

### 1. Update Service Configuration
```bash
kubectl edit service nginx-service
```
Opens the Service configuration for live editing of NodePort settings.

### 2. Scale Deployment Replicas
```bash
kubectl scale deployment nginx-deployment --replicas=5
```
Scales the deployment to 5 replicas for increased availability.

### 3. Update Container Image (Initial Attempt)
```bash
kubectl set image deployment/nginx-deployment nginx=nginx:latest
```
First attempt to update container image (may fail due to container name mismatch).

### 4. Verify Pod Status
```bash
kubectl get pods
```
Checks current pod status and identifies any issues.

### 5. Inspect Pod Configuration
```bash
kubectl describe pod nginx-deployment-58cf54c7f6-clz5g
```
Examines pod details to identify correct container name.

### 6. Update Container Image (Corrected)
```bash
kubectl set image deployment/nginx-deployment nginx-container=nginx:latest
```
Corrected command using the actual container name from pod inspection.

## Update Operations Breakdown

### Service Update Process:
1. **Live Editing**: `kubectl edit service` opens configuration
2. **NodePort Modification**: Change port number in editor
3. **Automatic Application**: Kubernetes applies changes immediately
4. **No Downtime**: Service continues routing traffic

### Deployment Scaling:
1. **Replica Adjustment**: Scale command changes desired replica count
2. **Gradual Rollout**: New pods created incrementally
3. **Load Distribution**: Traffic spreads across all replicas
4. **Resource Allocation**: Cluster resources allocated for new pods

### Image Update Process:
1. **Rolling Update**: Pods updated one by one
2. **Health Checks**: New pods must pass readiness checks
3. **Traffic Shifting**: Load balancer routes to healthy pods
4. **Old Pod Termination**: Previous version pods gracefully terminated

## Troubleshooting Container Names

### Common Issue:
- **Container Name Mismatch**: Using wrong container name in set image command
- **Error Symptoms**: Command succeeds but no update occurs
- **Resolution**: Inspect pod to find correct container name

### Container Name Discovery:
```bash
kubectl describe pod <pod-name>
kubectl get pod <pod-name> -o jsonpath='{.spec.containers[*].name}'
kubectl get deployment <deployment-name> -o yaml | grep -A 5 containers:
```

### Correct Image Update Syntax:
```bash
kubectl set image deployment/<deployment-name> <container-name>=<new-image>
```

## Service Configuration Updates

### NodePort Service Structure:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  type: NodePort
  ports:
  - port: 80
    targetPort: 80
    nodePort: 30080  # Updated value
  selector:
    app: nginx
```

### Service Update Methods:
1. **Live Editing**: `kubectl edit service <service-name>`
2. **Patch Command**: `kubectl patch service <service-name> -p '{"spec":{"ports":[{"port":80,"nodePort":30080}]}}'`
3. **Apply Changes**: `kubectl apply -f updated-service.yaml`

## Deployment Scaling Strategies

### Horizontal Scaling:
- **Scale Up**: Increase replica count for higher availability
- **Scale Down**: Reduce replicas to save resources
- **Auto Scaling**: Use HPA for dynamic scaling

### Scaling Commands:
```bash
kubectl scale deployment <deployment-name> --replicas=<count>
kubectl autoscale deployment <deployment-name> --min=2 --max=10 --cpu-percent=80
```

### Scaling Verification:
```bash
kubectl get deployment <deployment-name>
kubectl get pods -l app=<app-label>
kubectl get replicaset
```

## Rolling Update Process

### Update Strategies:
- **RollingUpdate**: Default strategy, gradual pod replacement
- **Recreate**: Terminate all pods before creating new ones

### Rolling Update Parameters:
```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxUnavailable: 1
    maxSurge: 1
```

### Update Monitoring:
```bash
kubectl rollout status deployment/<deployment-name>
kubectl rollout history deployment/<deployment-name>
kubectl get pods -w
```

## Verification and Validation

### Service Verification:
```bash
kubectl get service nginx-service
kubectl describe service nginx-service
curl <node-ip>:<nodeport>
```

### Deployment Verification:
```bash
kubectl get deployment nginx-deployment
kubectl describe deployment nginx-deployment
kubectl get pods -l app=nginx
```

### Image Verification:
```bash
kubectl describe deployment nginx-deployment | grep Image
kubectl get pods -o jsonpath='{.items[*].spec.containers[*].image}'
```

## Zero Downtime Considerations

### Service Continuity:
- **Load Balancing**: Traffic distributed across healthy pods
- **Health Checks**: Only ready pods receive traffic
- **Graceful Termination**: Old pods finish requests before shutdown

### Update Best Practices:
- **Readiness Probes**: Ensure new pods are ready before receiving traffic
- **Resource Limits**: Prevent resource exhaustion during scaling
- **Monitoring**: Watch for errors during update process

## Common Update Scenarios

### Service Updates:
- **Port Changes**: Modify NodePort, targetPort, or port
- **Selector Updates**: Change pod selection criteria
- **Type Changes**: Switch between ClusterIP, NodePort, LoadBalancer

### Deployment Updates:
- **Image Updates**: Upgrade to new container versions
- **Replica Scaling**: Adjust pod count for load requirements
- **Resource Updates**: Modify CPU/memory limits
- **Configuration Changes**: Update environment variables

## Monitoring and Observability

### Key Metrics:
- **Pod Status**: Running, Pending, Failed states
- **Replica Count**: Current vs desired replicas
- **Update Progress**: Rolling update status
- **Service Endpoints**: Available backend pods

### Monitoring Commands:
```bash
kubectl get events --sort-by=.metadata.creationTimestamp
kubectl top pods
kubectl logs -l app=nginx
```

## Rollback Procedures

### Deployment Rollback:
```bash
kubectl rollout undo deployment/<deployment-name>
kubectl rollout undo deployment/<deployment-name> --to-revision=2
```

### Service Rollback:
```bash
kubectl edit service <service-name>  # Manual revert
kubectl apply -f previous-service.yaml
```

## Files Description

- **cmds.txt**: Complete command sequence for updating service and deployment
- **Commands/**: Screenshots of update process and configurations
  - **cmd - 1.1.png**: Service editing process
  - **cmd - 1.2.png**: Deployment scaling and image update
  - **cmd - 1.3.png**: Verification and troubleshooting
  - **nginx-service.png**: Service configuration details
- **Task/**: Task description and requirements screenshot

## Directory Structure

```
Update Deployment and Service in Kubernetes/
|-- Commands/
|   |-- cmd - 1.1.png
|   |-- cmd - 1.2.png
|   |-- cmd - 1.3.png
|   `-- nginx-service.png
|-- Task/
|   `-- task.png
|-- cmds.txt
`-- README.md
```

## Best Practices

### Update Planning:
- **Test Updates**: Validate changes in non-production environments
- **Backup Configurations**: Keep copies of working configurations
- **Gradual Rollout**: Use canary deployments for critical updates
- **Monitoring**: Watch metrics during and after updates

### Service Management:
- **Consistent Naming**: Use clear, descriptive service names
- **Port Planning**: Avoid port conflicts in NodePort services
- **Selector Accuracy**: Ensure selectors match pod labels
- **Documentation**: Document service purposes and dependencies

### Deployment Management:
- **Resource Planning**: Ensure cluster capacity for scaling
- **Health Checks**: Implement proper readiness and liveness probes
- **Update Strategy**: Choose appropriate rolling update parameters
- **Version Control**: Tag images with specific versions

### Operational Excellence:
- **Change Management**: Follow established update procedures
- **Communication**: Notify stakeholders of planned changes
- **Rollback Planning**: Prepare rollback procedures before updates
- **Post-Update Validation**: Verify functionality after changes

## Advanced Update Techniques

### Blue-Green Deployments:
```bash
kubectl create deployment nginx-green --image=nginx:latest
kubectl patch service nginx-service -p '{"spec":{"selector":{"version":"green"}}}'
```

### Canary Deployments:
```bash
kubectl scale deployment nginx-deployment --replicas=4
kubectl create deployment nginx-canary --image=nginx:latest --replicas=1
```

### Patch Operations:
```bash
kubectl patch deployment nginx-deployment -p '{"spec":{"replicas":5}}'
kubectl patch service nginx-service -p '{"spec":{"ports":[{"port":80,"nodePort":30080}]}}'
```

## Production Considerations

### Change Management:
- **Approval Process**: Implement change approval workflows
- **Maintenance Windows**: Schedule updates during low-traffic periods
- **Impact Assessment**: Evaluate potential risks before changes
- **Rollback Criteria**: Define conditions for automatic rollback

### Monitoring and Alerting:
- **Update Notifications**: Alert on deployment changes
- **Health Monitoring**: Track application health during updates
- **Performance Metrics**: Monitor response times and error rates
- **Capacity Planning**: Ensure resources for scaling operations