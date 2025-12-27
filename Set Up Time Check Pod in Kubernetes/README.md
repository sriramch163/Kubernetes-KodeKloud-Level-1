# Set Up Time Check Pod in Kubernetes

## About KodeKloud

This is a **Kubernetes Level-1** task from KodeKloud, a hands-on learning platform that provides real-world DevOps scenarios and practice environments. KodeKloud offers interactive labs with pre-configured environments to help learners master Kubernetes, Docker, and other cloud-native technologies through practical exercises.

## 📌 Task Objective

The objective of this task is to create a time-check logging pod in a dedicated Kubernetes namespace for testing and future integration. The pod periodically records the system date and time to a log file using a configurable interval sourced from a ConfigMap. This setup validates namespace usage, ConfigMap-based configuration, environment variables, volume mounting, and continuous command execution in Kubernetes.

## Task Details

### Requirements:
- Create a dedicated namespace "nautilus" for the application
- Create a ConfigMap "time-config" with configurable time interval
- Deploy a Pod "time-check" that logs timestamps periodically
- Use environment variables from ConfigMap for configuration
- Mount a volume for persistent log storage
- Execute continuous logging command with configurable intervals

### Key Learning Outcomes:
- Understanding Kubernetes namespace isolation
- Learning ConfigMap creation and usage
- Working with environment variables from ConfigMaps
- Implementing volume mounting for data persistence
- Executing continuous background processes in containers
- Integrating multiple Kubernetes resources

### Architecture Benefits:
- **Namespace Isolation**: Logical separation of resources
- **Configuration Management**: Externalized configuration via ConfigMap
- **Data Persistence**: Volume mounting for log storage
- **Environment Integration**: ConfigMap-to-environment variable mapping
- **Continuous Operation**: Long-running logging process

## YAML Configuration Analysis

### ConfigMap Configuration:
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: time-config
  namespace: nautilus
data:
  TIME_FREQ: "7"
```

### Pod Configuration:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: time-check
  namespace: nautilus
spec:
  volumes:
  - name: log-volume
    emptyDir: {}
  containers:
  - name: time-check
    image: busybox:latest
    env:
    - name: TIME_FREQ
      valueFrom:
        configMapKeyRef:
          name: time-config
          key: TIME_FREQ
    volumeMounts:
    - name: log-volume
      mountPath: /opt/itadmin/time
    command:
    - /bin/sh
    - -c
    - |
      while true; do
        date >> /opt/itadmin/time/time-check.log
        sleep $TIME_FREQ
      done
```

### Configuration Breakdown:
- **Namespace**: nautilus (dedicated namespace for isolation)
- **ConfigMap**: time-config with TIME_FREQ=7 seconds
- **Volume**: emptyDir for temporary log storage
- **Environment**: TIME_FREQ from ConfigMap
- **Command**: Continuous loop logging timestamps every 7 seconds

## Commands Used

### 1. Create Namespace
```bash
kubectl create namespace nautilus
```
Creates the dedicated nautilus namespace.

### 2. Create ConfigMap Manifest
```bash
vi time-config.yaml
```
Creates and edits the ConfigMap configuration file.

### 3. Deploy ConfigMap
```bash
kubectl apply -f time-config.yaml
```
Applies the ConfigMap to the nautilus namespace.

### 4. Create Pod Manifest
```bash
vi time-check-pod.yaml
```
Creates and edits the Pod configuration file.

### 5. Deploy Pod
```bash
kubectl apply -f time-check-pod.yaml
```
Applies the Pod configuration to the nautilus namespace.

### 6. Verify Pod Status
```bash
kubectl get pod time-check -n nautilus
```
Checks the Pod status in the nautilus namespace.

### 7. Verify ConfigMap
```bash
kubectl get configmap time-config -n nautilus
```
Confirms ConfigMap creation in the nautilus namespace.

## Resource Integration

### ConfigMap to Environment Variable Flow:
1. **ConfigMap Creation**: Stores TIME_FREQ configuration
2. **Environment Variable**: Maps ConfigMap key to container env
3. **Container Usage**: Script uses $TIME_FREQ variable
4. **Dynamic Configuration**: Changes to ConfigMap affect behavior

### Volume Mounting Strategy:
- **Volume Type**: emptyDir (temporary storage)
- **Mount Path**: /opt/itadmin/time (custom directory)
- **Log File**: time-check.log (timestamped entries)
- **Persistence**: Data persists during pod lifecycle

## Continuous Logging Process

### Command Structure:
```bash
while true; do
  date >> /opt/itadmin/time/time-check.log
  sleep $TIME_FREQ
done
```

### Process Flow:
1. **Infinite Loop**: Ensures continuous operation
2. **Date Command**: Captures current timestamp
3. **Log Append**: Appends timestamp to log file
4. **Sleep Interval**: Waits for configured duration
5. **Repeat**: Continues until pod termination

## Monitoring and Verification

### Additional Commands:
```bash
kubectl describe pod time-check -n nautilus
kubectl logs time-check -n nautilus
kubectl exec -it time-check -n nautilus -- cat /opt/itadmin/time/time-check.log
kubectl get events -n nautilus
```

### Log File Verification:
```bash
kubectl exec -it time-check -n nautilus -- tail -f /opt/itadmin/time/time-check.log
kubectl exec -it time-check -n nautilus -- ls -la /opt/itadmin/time/
```

## ConfigMap Management

### Updating Configuration:
```bash
kubectl patch configmap time-config -n nautilus -p '{"data":{"TIME_FREQ":"10"}}'
```

### ConfigMap Inspection:
```bash
kubectl describe configmap time-config -n nautilus
kubectl get configmap time-config -n nautilus -o yaml
```

### Environment Variable Verification:
```bash
kubectl exec -it time-check -n nautilus -- env | grep TIME_FREQ
```

## Volume and Storage

### Volume Types for Logging:
- **emptyDir**: Temporary storage (current implementation)
- **hostPath**: Node-specific storage
- **persistentVolumeClaim**: Persistent storage
- **configMap**: Configuration files as volumes

### Storage Considerations:
- **Data Persistence**: emptyDir data lost on pod restart
- **Log Rotation**: Consider log rotation for long-running pods
- **Storage Limits**: Monitor disk usage in containers
- **Backup Strategy**: Plan for log data backup if needed

## Troubleshooting

### Common Issues:
- **Namespace Not Found**: Ensure namespace exists before resource creation
- **ConfigMap Reference Errors**: Verify ConfigMap name and key
- **Volume Mount Failures**: Check mount path permissions
- **Environment Variable Issues**: Confirm ConfigMap key mapping

### Debugging Commands:
```bash
kubectl describe pod time-check -n nautilus
kubectl get events -n nautilus --sort-by=.metadata.creationTimestamp
kubectl logs time-check -n nautilus --previous
```

## Advanced Configurations

### Multiple Environment Variables:
```yaml
env:
- name: TIME_FREQ
  valueFrom:
    configMapKeyRef:
      name: time-config
      key: TIME_FREQ
- name: LOG_LEVEL
  valueFrom:
    configMapKeyRef:
      name: time-config
      key: LOG_LEVEL
```

### Resource Limits:
```yaml
resources:
  requests:
    memory: "64Mi"
    cpu: "50m"
  limits:
    memory: "128Mi"
    cpu: "100m"
```

## Use Cases and Applications

### Monitoring and Logging:
- System health checks
- Performance monitoring
- Audit trail generation
- Compliance logging

### Testing and Development:
- Environment validation
- Integration testing
- Configuration testing
- Deployment verification

### Operational Tasks:
- Scheduled maintenance logs
- System status reporting
- Resource utilization tracking
- Event correlation

## Files Description

- **time-config.yaml**: ConfigMap with TIME_FREQ configuration (7 seconds)
- **time-check-pod.yaml**: Pod manifest with logging container and volume mount
- **cmds.txt**: Complete command sequence for setup and verification
- **Commands/**: Screenshots of command execution and YAML configurations
- **Task/**: Task description and requirements screenshot

## Directory Structure

```
Set Up Time Check Pod in Kubernetes/
|-- Commands/
|   |-- cmds.png
|   |-- time-check-pod-yaml.png
|   `-- time-config-yaml.png
|-- Task/
|   `-- task.png
|-- cmds.txt
|-- time-check-pod.yaml
|-- time-config.yaml
`-- README.md
```

## Best Practices

### Configuration Management:
- Use ConfigMaps for externalized configuration
- Implement proper naming conventions
- Version control configuration changes
- Document configuration parameters

### Resource Organization:
- Use meaningful namespace names
- Apply consistent labeling strategies
- Implement proper resource quotas
- Monitor resource utilization

### Logging and Monitoring:
- Implement structured logging
- Set up log rotation policies
- Monitor log file sizes
- Implement alerting for failures

### Security Considerations:
- Use least privilege service accounts
- Secure sensitive configuration with Secrets
- Implement proper RBAC policies
- Audit configuration access

## Production Considerations

### Scalability:
- Consider log aggregation solutions
- Plan for multiple pod instances
- Implement efficient log storage
- Monitor cluster resource usage

### Reliability:
- Implement health checks
- Plan for pod restart scenarios
- Consider persistent storage needs
- Implement backup strategies

### Maintenance:
- Regular log cleanup procedures
- Configuration update strategies
- Pod lifecycle management
- Monitoring and alerting setup