# Resolve Pod Deployment Issue

## About KodeKloud

This is a **Kubernetes Level-1** task from KodeKloud, a hands-on learning platform that provides real-world DevOps scenarios and practice environments. KodeKloud offers interactive labs with pre-configured environments to help learners master Kubernetes, Docker, and other cloud-native technologies through practical exercises.

## 📌 Task Objective

The objective of this task is to troubleshoot and fix a failing Kubernetes Pod named webserver that contains a primary httpd container and a sidecar container. The pod fails because the sidecar container terminates immediately, causing the entire pod to restart. The fix ensures both containers remain running so the pod reaches a stable Running state and the web application becomes accessible.

## Task Details

### Requirements:
- Troubleshoot a failing Pod named "webserver"
- Identify the root cause of container termination
- Fix the sidecar container that terminates immediately
- Ensure both httpd and sidecar containers remain running
- Achieve stable Running state for the entire pod
- Verify web application accessibility

### Key Learning Outcomes:
- Understanding multi-container pod architecture
- Learning Kubernetes troubleshooting techniques
- Working with sidecar container patterns
- Implementing container lifecycle management
- Debugging pod restart loops and failures
- Applying live pod configuration edits

### Troubleshooting Benefits:
- **Problem-Solving Skills**: Real-world debugging experience
- **Container Lifecycle**: Understanding container exit behaviors
- **Multi-Container Pods**: Managing complex pod architectures
- **Live Editing**: In-place configuration fixes
- **Operational Knowledge**: Production troubleshooting techniques

## Commands Used

### 1. Check Pod Status
```bash
kubectl get pod webserver
```
Displays the current status of the webserver pod to identify issues.

### 2. Edit Pod Configuration
```bash
kubectl edit pod webserver
```
Opens the pod configuration in an editor for live modifications.

### 3. Verify Fix
```bash
kubectl get pod webserver
```
Confirms the pod is now in Running state after the fix.

## Common Pod Failure Scenarios

### Sidecar Container Issues:
- **Immediate Exit**: Container completes task and exits
- **Command Missing**: No long-running process specified
- **Resource Constraints**: Insufficient CPU/memory allocation
- **Image Problems**: Wrong image or missing dependencies

### Multi-Container Pod Behavior:
- **All Containers Must Run**: Pod fails if any container exits
- **Shared Resources**: Containers share network and storage
- **Restart Policy**: Affects entire pod when containers fail
- **Readiness Checks**: All containers must be ready

## Troubleshooting Workflow

### 1. Initial Assessment
```bash
kubectl get pods
kubectl get pod webserver -o wide
kubectl describe pod webserver
```

### 2. Container Analysis
```bash
kubectl logs webserver -c <container-name>
kubectl logs webserver --previous -c <container-name>
kubectl get events --sort-by=.metadata.creationTimestamp
```

### 3. Configuration Review
```bash
kubectl get pod webserver -o yaml
kubectl edit pod webserver
```

### 4. Verification
```bash
kubectl get pod webserver
kubectl describe pod webserver
kubectl logs webserver -c <container-name>
```

## Common Sidecar Fixes

### Keep Container Running:
```yaml
command:
- /bin/sh
- -c
- "while true; do sleep 30; done"
```

### Background Process:
```yaml
command:
- /bin/sh
- -c
- "service start && tail -f /dev/null"
```

### Monitoring Loop:
```yaml
command:
- /bin/sh
- -c
- "while true; do echo 'Sidecar running'; sleep 60; done"
```

## Pod Lifecycle States

### Pod Phases:
- **Pending**: Pod accepted but containers not yet running
- **Running**: Pod bound to node, at least one container running
- **Succeeded**: All containers terminated successfully
- **Failed**: All containers terminated, at least one failed
- **Unknown**: Pod state cannot be determined

### Container States:
- **Waiting**: Container not yet running (pulling image, etc.)
- **Running**: Container executing without issues
- **Terminated**: Container finished execution or was killed

## Multi-Container Patterns

### Sidecar Pattern:
- **Purpose**: Extend main container functionality
- **Examples**: Logging, monitoring, proxy, data sync
- **Lifecycle**: Should run alongside main container
- **Communication**: Shared volumes and network

### Ambassador Pattern:
- **Purpose**: Proxy connections to external services
- **Examples**: Database proxy, service mesh
- **Benefits**: Simplified main container logic

### Adapter Pattern:
- **Purpose**: Transform data or interfaces
- **Examples**: Log format conversion, metric collection
- **Benefits**: Standardized interfaces

## Debugging Techniques

### Log Analysis:
```bash
kubectl logs webserver --all-containers=true
kubectl logs webserver -c httpd
kubectl logs webserver -c sidecar --previous
```

### Event Investigation:
```bash
kubectl get events --field-selector involvedObject.name=webserver
kubectl describe pod webserver | grep -A 10 Events
```

### Resource Inspection:
```bash
kubectl top pod webserver --containers
kubectl describe node <node-name>
```

### Network Troubleshooting:
```bash
kubectl exec -it webserver -c httpd -- netstat -tlnp
kubectl exec -it webserver -c httpd -- curl localhost:80
```

## Live Pod Editing

### Editable Fields:
- Container commands and arguments
- Environment variables
- Resource requests and limits (with feature gates)
- Volume mounts (limited)

### Non-Editable Fields:
- Container images
- Pod restart policy
- Volume definitions
- Service account

### Edit Process:
1. `kubectl edit pod <pod-name>`
2. Modify configuration in editor
3. Save and exit
4. Kubernetes applies changes
5. Pod may restart if necessary

## Prevention Strategies

### Design Considerations:
- Plan container lifecycles carefully
- Implement proper health checks
- Use appropriate restart policies
- Test multi-container interactions

### Best Practices:
- Keep sidecar containers lightweight
- Implement graceful shutdown handling
- Use init containers for setup tasks
- Monitor container resource usage

## Monitoring and Alerting

### Key Metrics:
- Pod restart count
- Container exit codes
- Resource utilization
- Event frequency

### Alerting Rules:
- Pod crash loops
- High restart rates
- Resource exhaustion
- Persistent failures

## Files Description

- **cmds.txt**: Commands used for troubleshooting and fixing the pod
- **Commands/**: Screenshots of troubleshooting process and pod editing
  - **cmd - 1.1.png**: Initial pod status check
  - **cmd - 1.2.png**: Pod editing process
  - **pod-webserver.png**: Pod configuration details
- **Task/**: Task description and requirements screenshot
- **Verify.png**: Verification screenshot showing successful fix

## Directory Structure

```
Resolve Pod Deployment Issue/
|-- Commands/
|   |-- cmd - 1.1.png
|   |-- cmd - 1.2.png
|   `-- pod-webserver.png
|-- Task/
|   `-- task.png
|-- cmds.txt
|-- Verify.png
`-- README.md
```

## Best Practices

### Troubleshooting Approach:
- Start with high-level pod status
- Examine container logs systematically
- Check resource constraints and limits
- Review recent events and changes
- Test fixes in non-production first

### Multi-Container Design:
- Define clear container responsibilities
- Implement proper inter-container communication
- Use shared volumes for data exchange
- Plan for container failure scenarios

### Production Readiness:
- Implement comprehensive health checks
- Set appropriate resource limits
- Use proper logging strategies
- Plan for graceful shutdowns

### Documentation:
- Document container purposes and interactions
- Maintain troubleshooting runbooks
- Record common failure patterns
- Share knowledge across teams

## Advanced Troubleshooting

### Debug Containers:
```bash
kubectl debug webserver -it --image=busybox --target=httpd
```

### Resource Analysis:
```bash
kubectl describe node <node-name>
kubectl top pods --sort-by=memory
kubectl get events --sort-by=.lastTimestamp
```

### Network Debugging:
```bash
kubectl exec -it webserver -c httpd -- nslookup kubernetes.default
kubectl port-forward webserver 8080:80
```

## Recovery Procedures

### Emergency Actions:
- Delete and recreate pod if editing fails
- Scale down deployment temporarily
- Check node health and capacity
- Review cluster-wide resource constraints

### Rollback Strategies:
- Keep backup of working configurations
- Use version control for pod definitions
- Implement canary deployment patterns
- Plan for quick rollback procedures

## Learning Outcomes

This task provides hands-on experience with:
- Real-world Kubernetes troubleshooting
- Multi-container pod architecture
- Live configuration editing
- Container lifecycle management
- Production debugging techniques
- Sidecar pattern implementation