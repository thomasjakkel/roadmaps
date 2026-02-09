# Kubernetes / AKS

Container orchestration fundamentals and Azure Kubernetes Service (AKS) expertise for deploying, managing, and operating production workloads.

## 🎯 Domain Overview

Kubernetes is the core platform for running containerized applications at scale. Understanding both Kubernetes fundamentals and AKS-specific features is critical for managing production workloads effectively in Azure.

## 📜 Certification Path

- [ ] **CKA**: Certified Kubernetes Administrator ○○○○○ → Target: ●●●●○
- [ ] **CKAD**: Certified Kubernetes Application Developer ○○○○○ → Target: ●●●○○
- [ ] **CKS**: Certified Kubernetes Security Specialist ○○○○○ → Target: ●●●○○

---

## 📚 Skills Checklist

### Container Fundamentals

#### Docker Basics
- [ ] Understanding containers vs VMs ○○○○○ → Target: ●●●●○
- [ ] Docker images and Dockerfile ○○○○○ → Target: ●●●●○
- [ ] Building and tagging images ○○○○○ → Target: ●●●●○
- [ ] Docker registries concept ○○○○○ → Target: ●●●○○
- [ ] Multi-stage builds ○○○○○ → Target: ●●●○○

#### Azure Container Registry (ACR)
- [ ] Creating and managing ACR ○○○○○ → Target: ●●●●○
- [ ] Pushing/pulling images from ACR ○○○○○ → Target: ●●●●○
- [ ] ACR authentication methods ○○○○○ → Target: ●●●○○
- [ ] Image scanning in ACR ○○○○○ → Target: ●●●○○
- [ ] ACR Tasks for automated builds ○○○○○ → Target: ●●○○○

---

### Foundation Skills

#### Kubernetes Architecture
- [ ] Control plane components (API server, etcd, scheduler, controller manager) ○○○○○ → Target: ●●●●○
- [ ] Node components (kubelet, kube-proxy, container runtime) ○○○○○ → Target: ●●●●○
- [ ] Understanding namespaces ○○○○○ → Target: ●●●●○
- [ ] Kubernetes API and resources ○○○○○ → Target: ●●●○○
- [ ] kubectl command-line tool proficiency ○○○○○ → Target: ●●●●●

#### Core Workloads
- [ ] Pods (single and multi-container) ○○○○○ → Target: ●●●●●
- [ ] ReplicaSets ○○○○○ → Target: ●●●○○
- [ ] Deployments (declarative updates) ○○○○○ → Target: ●●●●●
- [ ] StatefulSets ○○○○○ → Target: ●●●○○
- [ ] DaemonSets ○○○○○ → Target: ●●●○○
- [ ] Jobs and CronJobs ○○○○○ → Target: ●●●○○

#### Services & Networking
- [ ] Service types (ClusterIP, NodePort, LoadBalancer) ○○○○○ → Target: ●●●●○
- [ ] Service discovery and DNS ○○○○○ → Target: ●●●○○
- [ ] Ingress resources and controllers ○○○○○ → Target: ●●●●○
- [ ] Network policies basics ○○○○○ → Target: ●●●○○

#### Configuration & Secrets
- [ ] ConfigMaps ○○○○○ → Target: ●●●●○
- [ ] Secrets (native K8s) ○○○○○ → Target: ●●●●○
- [ ] Environment variables ○○○○○ → Target: ●●●●○
- [ ] Volume mounts for configuration ○○○○○ → Target: ●●●○○

---

### AKS-Specific Skills

#### AKS Cluster Management
- [ ] Creating AKS clusters (Portal, CLI, Terraform) ○○○○○ → Target: ●●●●○
- [ ] Node pools (system vs user) ○○○○○ → Target: ●●●●○
- [ ] Cluster upgrade strategies ○○○○○ → Target: ●●●○○
- [ ] Scaling node pools ○○○○○ → Target: ●●●○○
- [ ] AKS node image upgrades ○○○○○ → Target: ●●●○○

#### AKS Networking
- [ ] Azure CNI vs kubenet ○○○○○ → Target: ●●●●○
- [ ] AKS networking concepts ○○○○○ → Target: ●●●●○
- [ ] Integration with Azure Load Balancer ○○○○○ → Target: ●●●○○
- [ ] Private AKS clusters ○○○○○ → Target: ●●●○○
- [ ] Application Gateway Ingress Controller (AGIC) ○○○○○ → Target: ●●●○○

#### AKS Autoscaling
- [ ] Horizontal Pod Autoscaler (HPA) ○○○○○ → Target: ●●●●○
- [ ] Cluster Autoscaler ○○○○○ → Target: ●●●●○
- [ ] Virtual Nodes (ACI integration) ○○○○○ → Target: ●●○○○
- [ ] KEDA (event-driven autoscaling) ○○○○○ → Target: ●●○○○

---

### Intermediate Skills

#### Storage
- [ ] PersistentVolumes (PV) and PersistentVolumeClaims (PVC) ○○○○○ → Target: ●●●●○
- [ ] StorageClasses ○○○○○ → Target: ●●●○○
- [ ] Azure Disk CSI driver ○○○○○ → Target: ●●●○○
- [ ] Azure Files CSI driver ○○○○○ → Target: ●●●○○
- [ ] Dynamic provisioning ○○○○○ → Target: ●●●○○
- [ ] Volume snapshots ○○○○○ → Target: ●●○○○

#### Scheduling & Resource Management
- [ ] Resource requests and limits ○○○○○ → Target: ●●●●○
- [ ] Quality of Service (QoS) classes ○○○○○ → Target: ●●●○○
- [ ] Node affinity and anti-affinity ○○○○○ → Target: ●●●○○
- [ ] Pod affinity and anti-affinity ○○○○○ → Target: ●●●○○
- [ ] Taints and tolerations ○○○○○ → Target: ●●●○○
- [ ] Pod Disruption Budgets (PDB) ○○○○○ → Target: ●●●○○

#### Observability Integration
- [ ] Container Insights setup ○○○○○ → Target: ●●●●○
- [ ] Prometheus metrics collection ○○○○○ → Target: ●●●○○
- [ ] Log collection strategies ○○○○○ → Target: ●●●○○
- [ ] kubectl debugging commands ○○○○○ → Target: ●●●●○
- [ ] Pod logs and events troubleshooting ○○○○○ → Target: ●●●●○

#### Package Management
- [ ] Helm charts basics ○○○○○ → Target: ●●●●○
- [ ] Helm releases and revisions ○○○○○ → Target: ●●●○○
- [ ] Creating custom Helm charts ○○○○○ → Target: ●●●○○
- [ ] Kustomize basics ○○○○○ → Target: ●●●○○
- [ ] Kustomize overlays ○○○○○ → Target: ●●○○○

---

### Advanced Skills

#### Multi-tenancy & Isolation
- [ ] Namespace-based multi-tenancy ○○○○○ → Target: ●●●○○
- [ ] Resource Quotas ○○○○○ → Target: ●●●○○
- [ ] LimitRanges ○○○○○ → Target: ●●●○○
- [ ] NetworkPolicy for tenant isolation ○○○○○ → Target: ●●●○○

#### Custom Resources & Operators
- [ ] Understanding CRDs (Custom Resource Definitions) ○○○○○ → Target: ●●○○○
- [ ] Using common operators (Prometheus, Ingress, etc.) ○○○○○ → Target: ●●●○○
- [ ] Operator pattern understanding ○○○○○ → Target: ●●○○○

#### High Availability & Disaster Recovery
- [ ] Multi-zone AKS clusters ○○○○○ → Target: ●●●○○
- [ ] Backup strategies (Velero) ○○○○○ → Target: ●●○○○
- [ ] Disaster recovery planning ○○○○○ → Target: ●●○○○
- [ ] StatefulSet backup and restore ○○○○○ → Target: ●●○○○

#### Performance Tuning
- [ ] Vertical Pod Autoscaler (VPA) ○○○○○ → Target: ●●○○○
- [ ] Cluster capacity planning ○○○○○ → Target: ●●●○○
- [ ] Performance profiling ○○○○○ → Target: ●●○○○
- [ ] Resource optimization ○○○○○ → Target: ●●●○○

#### Troubleshooting
- [ ] Debugging failed pods ○○○○○ → Target: ●●●●○
- [ ] Network troubleshooting (DNS, connectivity) ○○○○○ → Target: ●●●○○
- [ ] Image pull errors resolution ○○○○○ → Target: ●●●○○
- [ ] Node issues diagnosis ○○○○○ → Target: ●●●○○
- [ ] Performance bottleneck identification ○○○○○ → Target: ●●●○○

---

## 🔗 Key Integrations

### Kubernetes → Azure
- Azure CNI for native VNet integration
- Managed Identity for Azure resource access
- Azure Disk/Files for persistent storage
- Azure AD authentication

### Kubernetes → CI/CD
- GitOps deployments (ArgoCD, Flux)
- Helm charts from CI/CD pipelines
- Rolling updates and deployment strategies
- Automated testing in clusters

### Kubernetes → Observability
- Prometheus for metrics collection
- Container Insights for AKS monitoring
- Distributed tracing integration
- Centralized logging to Log Analytics

---

## 📖 Resources

### Official Documentation
- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [AKS Documentation](https://docs.microsoft.com/azure/aks/)
- [Kubernetes API Reference](https://kubernetes.io/docs/reference/)
- [AKS Best Practices](https://docs.microsoft.com/azure/aks/best-practices)

### Learning Paths
- [Kubernetes The Hard Way](https://github.com/kelseyhightower/kubernetes-the-hard-way)
- CNCF Kubernetes Curriculum
- Linux Foundation CKA/CKAD courses
- Microsoft Learn: "AKS Learning Path"

### Tools
- kubectl (official CLI)
- [k9s](https://k9scli.io/) - terminal UI for K8s
- [Lens](https://k8slens.dev/) - Kubernetes IDE
- [Helm](https://helm.sh/)
- [Kustomize](https://kustomize.io/)

### Communities
- CNCF Slack
- Kubernetes Slack
- r/kubernetes

### Hands-on Practice
- [Play with Kubernetes](https://labs.play-with-k8s.com/)
- [Katacoda Kubernetes scenarios](https://www.katacoda.com/courses/kubernetes)
- Personal AKS cluster (small dev node pool)

---

**Last Updated**: February 2026
