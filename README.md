# DevOps & Cloud Engineering Learning Journey

My continuous learning path to becoming a proficient DevOps and Cloud Engineer, focused on Azure, Kubernetes, CI/CD, Observability, and Security.

## 🎯 Current Focus
*Update this section as you progress through different topics*

**This Month**: Getting started with the learning journey setup

## 📊 Progress Overview

| Domain | Current Level | Target Level | Status |
|--------|--------------|--------------|---------|
| [Azure Cloud](azure/README.md) | ○○○○○ | ●●●●○ | 🔵 Starting |
| [Kubernetes/AKS](kubernetes/README.md) | ○○○○○ | ●●●●○ | 🔵 Starting |
| [CI/CD](cicd/README.md) | ○○○○○ | ●●●●○ | 🔵 Starting |
| [Observability](observability/README.md) | ○○○○○ | ●●●○○ | 🔵 Starting |
| [Security](security/README.md) | ○○○○○ | ●●●●○ | 🔵 Starting |

### Legend
- **Skill Levels**: ○○○○○ (0) → ●●●●● (5)
  - ○○○○○ = No experience
  - ●○○○○ = Awareness / Beginner
  - ●●○○○ = Basic understanding
  - ●●●○○ = Intermediate / Working knowledge
  - ●●●●○ = Advanced / Proficient
  - ●●●●● = Expert / Master

- **Status Icons**:
  - 🔵 Starting - Just beginning
  - 🟡 Learning - Actively working on it
  - 🟢 Progressing - Making good progress
  - ✅ Target Reached - Achieved target level

## 🗺️ Skill Interconnections

```
┌─────────────┐
│   SECURITY  │ ◄─── Cross-cutting across all domains
└─────────────┘
      ▲
      │
      ├─────────────┬─────────────┬─────────────┬─────────────┐
      │             │             │             │             │
┌─────▼─────┐ ┌─────▼─────┐ ┌─────▼─────┐ ┌─────▼─────────┐ │
│   AZURE   │ │ KUBERNETES│ │   CI/CD   │ │ OBSERVABILITY │ │
│   CLOUD   │ │    /AKS   │ │           │ │               │ │
└─────┬─────┘ └─────┬─────┘ └─────┬─────┘ └─────┬─────────┘ │
      │             │             │             │             │
      └─────────────┴─────────────┴─────────────┴─────────────┘
               Integration Points:
               • Azure VNets ↔ AKS Networking
               • ACR ↔ CI/CD ↔ AKS Deployments
               • Azure Monitor ↔ Container Insights
               • GitOps ↔ K8s Manifests
               • Key Vault ↔ AKS Secrets
```

## 📚 Domain Areas

### 🌐 [Azure Cloud](azure/README.md)
Foundation of cloud infrastructure knowledge - networking, compute, storage, IAM, and Azure-specific services.

**Key Topics**: Azure fundamentals, VNets, Resource Groups, Azure AD/Entra ID, IaC (Terraform/Bicep), Hub-Spoke architecture

**Certification Path**: AZ-900 → AZ-104 → AZ-305

---

### ☸️ [Kubernetes/AKS](kubernetes/README.md)
Container orchestration and AKS-specific knowledge for managing production workloads at scale.

**Key Topics**: K8s architecture, workloads (Pods, Deployments), Services, AKS node pools, networking (CNI), storage, autoscaling

**Certification Path**: CKA, CKAD, CKS

---

### 🔄 [CI/CD](cicd/README.md)
Automated pipelines for building, testing, and deploying applications to AKS using GitOps principles.

**Key Topics**: Azure DevOps, GitHub Actions, GitOps (ArgoCD/Flux), Helm, deployment strategies, pipeline optimization

---

### 📈 [Observability](observability/README.md)
Monitoring, logging, and tracing to ensure system health and rapid troubleshooting.

**Key Topics**: Azure Monitor, Prometheus, Grafana, Log Analytics (KQL), Container Insights, distributed tracing, SLI/SLO/SLA

---

### 🔒 [Security](security/README.md)
Security practices spanning all domains - identity, network security, secrets management, compliance, and threat detection.

**Key Topics**: Azure RBAC, K8s RBAC, Key Vault, Network Policies, Pod Security, image scanning, supply chain security

**Certification Path**: AZ-500, CKS

---

## 🎓 Next Milestones

- [ ] Set current skill levels for each domain
- [ ] Complete Azure fundamentals learning path
- [ ] Set up a personal AKS lab environment
- [ ] Build first CI/CD pipeline for container deployment
- [ ] Implement basic monitoring and alerting

## 📝 How to Use This Repository

1. Navigate to each domain folder to see detailed skill checklists
2. Update skill ratings as you learn and practice (use [TEMPLATE.md](TEMPLATE.md) for format)
3. Check off items as you complete them
4. Refer to [resources.md](resources.md) for learning materials
5. Update the "Current Focus" section monthly
6. Adjust target levels based on your evolving career goals

---

**Last Updated**: February 2026
