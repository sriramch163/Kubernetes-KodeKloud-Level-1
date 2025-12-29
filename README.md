# KodeKloud Kubernetes Level 1

## About This Repository

This repository contains a comprehensive collection of **Kubernetes Level-1** tasks from KodeKloud, a hands-on learning platform that provides real-world DevOps scenarios and practice environments. Each directory represents a complete learning module with practical exercises designed to build foundational Kubernetes skills through interactive labs and real-world problem-solving scenarios.

## Learning Path Overview

This collection covers essential Kubernetes concepts and operations, progressing from basic pod deployment to advanced troubleshooting and maintenance tasks. Each task includes detailed documentation, command references, YAML configurations, and verification screenshots.

## Task Categories

### 🚀 **Basic Workload Deployment**
- **Deploy Pods in Kubernetes Cluster**: Single pod deployment with HTTP server
- **Deploy Applications with Kubernetes Deployments**: Application lifecycle management
- **Deploy ReplicaSet in Kubernetes Cluster**: High availability with replica management
- **Deploy Highly Available Pods with ReplicationController**: Legacy controller patterns

### ⚙️ **Configuration and Resource Management**
- **Setup Kubernetes Namespaces and PODs**: Resource isolation and organization
- **Set Resource Limits in Kubernetes Pods**: Resource governance and constraints
- **Set Up Time Check Pod in Kubernetes**: ConfigMap integration and volume mounting

### 🔄 **Application Updates and Maintenance**
- **Execute Rolling Updates in Kubernetes**: Zero-downtime deployments
- **Revert Deployment to Previous Version in Kubernetes**: Rollback procedures
- **Update Deployment and Service in Kubernetes**: In-place configuration updates

### ⏰ **Scheduled and Batch Operations**
- **Schedule Cronjobs in Kubernetes**: Periodic task execution
- **Create Countdown Job in Kubernetes**: One-time batch job execution

### 🎯 **Certification Test**
- **Test**: 10 certification tasks for KodeKloud Kubernetes Level 1 Certificate

### 🔧 **Troubleshooting and Problem Resolution****
- **Resolve Pod Deployment Issue**: Multi-container pod debugging
- **Resolve VolumeMounts Issue in Kubernetes**: Volume configuration troubleshooting

## Directory Structure

```
Kubernetes - KodeKloud/
├── Create Countdown Job in Kubernetes/
│   ├── Commands/
│   ├── Task/
│   ├── cmds.txt
│   ├── countdown-datacenter-job.yaml
│   └── README.md
├── Deploy Applications with Kubernetes Deployments/
│   ├── Commands/
│   ├── Task/
│   ├── cmds.txt
│   └── README.md
├── Deploy Highly Available Pods with ReplicationController/
│   ├── Commands/
│   ├── Task/
│   ├── cmds.txt
│   ├── httpd-rc.yaml
│   └── README.md
├── Deploy Pods in Kubernetes Cluster/
│   ├── Commands/
│   ├── Task/
│   ├── cmds.txt
│   ├── pod.yaml
│   └── README.md
├── Deploy ReplicaSet in Kubernetes Cluster/
│   ├── Commands/
│   ├── Task/
│   ├── cmds.txt
│   ├── nginx-replicaset.yaml
│   └── README.md
├── Execute Rolling Updates in Kubernetes/
│   ├── Commands/
│   ├── Task/
│   ├── cmds.txt
│   └── README.md
├── Resolve Pod Deployment Issue/
│   ├── Commands/
│   ├── Task/
│   ├── cmds.txt
│   ├── README.md
│   └── Verify.png
├── Resolve VolumeMounts Issue in Kubernetes/
│   ├── Commands/
│   ├── Task/
│   ├── cmds.txt
│   ├── README.md
│   └── Verify.png
├── Revert Deployment to Previous Version in Kubernetes/
│   ├── Commands/
│   ├── Task/
│   ├── cmds.txt
│   ├── README.md
│   └── verify.png
├── Schedule Cronjobs in Kubernetes/
│   ├── Commands/
│   ├── Task/
│   ├── cmds.txt
│   ├── README.md
│   └── xfusion-cronjob.yaml
├── Set Resource Limits in Kubernetes Pods/
│   ├── Commands/
│   ├── Task/
│   ├── cmds.txt
│   └── README.md
├── Set Up Time Check Pod in Kubernetes/
│   ├── Commands/
│   ├── Task/
│   ├── cmds.txt
│   ├── README.md
│   ├── time-check-pod.yaml
│   └── time-config.yaml
├── Setup Kubernetes Namespaces and PODs/
│   ├── Commands/
│   ├── Task/
│   ├── cmds.txt
│   └── README.md
├── Test/
│   ├── Task - 1/
│   ├── Task - 2/
│   ├── Task - 3/
│   ├── Task - 4/
│   ├── Task - 5/
│   ├── Task - 6/
│   ├── Task - 7/
│   ├── Task - 8/
│   ├── Task - 9/
│   ├── Task - 10/
│   └── README.md
├── Update Deployment and Service in Kubernetes/
│   ├── Commands/
│   ├── Task/
│   ├── cmds.txt
│   └── README.md
└── README.md
```

## Task Descriptions

### 1. Deploy Pods in Kubernetes Cluster
**Objective**: Create a single Kubernetes Pod running an HTTP server with proper naming, labeling, and image configuration.
- **Key Skills**: Pod manifests, container configuration, kubectl basics
- **Files**: `pod.yaml`, command references, screenshots

### 2. Deploy Applications with Kubernetes Deployments
**Objective**: Create a Kubernetes Deployment for application lifecycle management and availability.
- **Key Skills**: Deployment controllers, replica management, declarative configuration
- **Files**: Command references, deployment concepts

### 3. Setup Kubernetes Namespaces and PODs
**Objective**: Create namespace-isolated resources with proper pod deployment and verification.
- **Key Skills**: Namespace management, resource isolation, kubectl context
- **Files**: Command sequences, namespace concepts

### 4. Set Resource Limits in Kubernetes Pods
**Objective**: Configure CPU and memory constraints for efficient resource utilization.
- **Key Skills**: Resource management, QoS classes, cluster governance
- **Files**: Resource configuration examples, best practices

### 5. Execute Rolling Updates in Kubernetes
**Objective**: Perform zero-downtime application updates with image version upgrades.
- **Key Skills**: Rolling updates, deployment strategies, update monitoring
- **Files**: Update commands, verification procedures

### 6. Revert Deployment to Previous Version in Kubernetes
**Objective**: Roll back deployments to previous stable versions after faulty releases.
- **Key Skills**: Rollback procedures, revision management, disaster recovery
- **Files**: Rollback commands, history management

### 7. Deploy ReplicaSet in Kubernetes Cluster
**Objective**: Create ReplicaSets for high availability with multiple pod replicas.
- **Key Skills**: Replica management, high availability patterns, scaling
- **Files**: `nginx-replicaset.yaml`, scaling operations

### 8. Schedule Cronjobs in Kubernetes
**Objective**: Configure scheduled task execution with cron-based job scheduling.
- **Key Skills**: CronJob configuration, cron syntax, scheduled operations
- **Files**: `xfusion-cronjob.yaml`, scheduling patterns

### 9. Create Countdown Job in Kubernetes
**Objective**: Execute one-time batch jobs with proper completion and termination.
- **Key Skills**: Job execution, batch processing, container lifecycle
- **Files**: `countdown-datacenter-job.yaml`, job patterns

### 10. Set Up Time Check Pod in Kubernetes
**Objective**: Create logging pods with ConfigMap integration and volume mounting.
- **Key Skills**: ConfigMap usage, environment variables, volume mounting
- **Files**: `time-check-pod.yaml`, `time-config.yaml`

### 11. Resolve Pod Deployment Issue
**Objective**: Troubleshoot and fix failing multi-container pods with sidecar patterns.
- **Key Skills**: Troubleshooting, multi-container debugging, live editing
- **Files**: Troubleshooting commands, verification screenshots

### 12. Update Deployment and Service in Kubernetes
**Objective**: Perform in-place updates of Services and Deployments without resource deletion.
- **Key Skills**: Live updates, service configuration, scaling operations
- **Files**: Update commands, configuration changes

### 13. Deploy Highly Available Pods with ReplicationController
**Objective**: Use legacy ReplicationControllers for high availability and replica management.
- **Key Skills**: Legacy controllers, replica management, migration concepts
- **Files**: `httpd-rc.yaml`, controller comparisons

### 15. Test - Certification Tasks
**Objective**: Complete 10 certification test tasks to earn KodeKloud Kubernetes Level 1 Certificate.
- **Key Skills**: Comprehensive Kubernetes operations, troubleshooting, configuration management
- **Files**: 10 individual test tasks with commands and verification

## Key Learning Outcomes

### Core Kubernetes Concepts
- **Pod Management**: Single and multi-container pod deployment
- **Workload Controllers**: Deployments, ReplicaSets, ReplicationControllers, Jobs, CronJobs
- **Resource Management**: Namespaces, resource limits, configuration management
- **Storage**: Volume mounts, ConfigMaps, persistent storage concepts

### Operational Skills
- **Deployment Strategies**: Rolling updates, blue-green deployments, rollbacks
- **Troubleshooting**: Systematic debugging, log analysis, configuration fixes
- **Scaling**: Horizontal scaling, replica management, high availability
- **Monitoring**: Health checks, status verification, event analysis

### Production Readiness
- **Best Practices**: Security, resource optimization, operational excellence
- **Configuration Management**: Version control, environment separation, validation
- **Disaster Recovery**: Rollback procedures, backup strategies, failure handling
- **Performance**: Resource optimization, scaling strategies, monitoring

## Prerequisites

- Basic understanding of containerization concepts
- Familiarity with YAML syntax
- Command-line interface experience
- Access to a Kubernetes cluster (provided by KodeKloud)

## How to Use This Repository

1. **Sequential Learning**: Follow tasks in order for progressive skill building
2. **Hands-On Practice**: Execute commands in provided KodeKloud environments
3. **Reference Documentation**: Use README files for detailed explanations
4. **Troubleshooting**: Apply debugging techniques from troubleshooting tasks
5. **Real-World Application**: Adapt concepts to production scenarios

## File Structure Explanation

Each task directory contains:
- **Commands/**: Screenshots of command execution and configurations
- **Task/**: Original task description and requirements
- **cmds.txt**: Complete command sequences for task completion
- **YAML files**: Kubernetes manifests and configurations
- **README.md**: Comprehensive task documentation and learning guide
- **Verify.png**: Verification screenshots (where applicable)

## About KodeKloud

KodeKloud is a hands-on learning platform specializing in DevOps and cloud-native technologies. The platform provides:
- **Interactive Labs**: Real Kubernetes environments for practice
- **Practical Scenarios**: Real-world problem-solving exercises
- **Progressive Learning**: Structured learning paths from beginner to advanced
- **Community Support**: Active learning community and expert guidance

## Next Steps

After completing these Level-1 tasks, consider progressing to:
- **Kubernetes Level-2**: Advanced workload management and networking
- **Kubernetes Security**: RBAC, network policies, security best practices
- **Kubernetes Administration**: Cluster management and maintenance
- **Cloud-Native Tools**: Helm, monitoring, service mesh technologies

## Contributing

This repository serves as a learning reference. Each task represents completed KodeKloud exercises with detailed documentation for educational purposes.

---

**Happy Learning!** 🚀

*Master Kubernetes fundamentals through hands-on practice and real-world scenarios.*