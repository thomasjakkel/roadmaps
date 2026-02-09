# Azure Cloud

Understanding Azure cloud services, networking, identity, and infrastructure management for hosting AKS workloads and enterprise applications.

## 🎯 Domain Overview

Azure is the foundation for your cloud infrastructure. Mastering Azure services, networking concepts, identity management, and Infrastructure as Code is essential for deploying and managing production AKS clusters effectively.

## 📜 Certification Path

- [ ] **AZ-900**: Azure Fundamentals ○○○○○ → Target: ●●●●●
- [ ] **AZ-104**: Azure Administrator ○○○○○ → Target: ●●●●○
- [ ] **AZ-305**: Azure Solutions Architect ○○○○○ → Target: ●●○○○

---

## 📚 Skills Checklist

### Foundation Skills

#### Core Azure Services
- [ ] Understanding Azure Resource Manager (ARM) ○○○○○ → Target: ●●●●○
- [ ] Resource Groups and organization ○○○○○ → Target: ●●●●○
- [ ] Subscriptions and Management Groups ○○○○○ → Target: ●●●○○
- [ ] Azure regions and availability zones ○○○○○ → Target: ●●●●○
- [ ] Virtual Machines basics ○○○○○ → Target: ●●○○○

#### Networking Fundamentals
- [ ] Virtual Networks (VNets) and subnets ○○○○○ → Target: ●●●●○
- [ ] Network Security Groups (NSGs) ○○○○○ → Target: ●●●●○
- [ ] Azure Load Balancer ○○○○○ → Target: ●●●○○
- [ ] Public and private IP addresses ○○○○○ → Target: ●●●○○
- [ ] DNS basics in Azure ○○○○○ → Target: ●●●○○

#### Identity & Access Management
- [ ] Azure AD / Entra ID fundamentals ○○○○○ → Target: ●●●●○
- [ ] Service Principals ○○○○○ → Target: ●●●●○
- [ ] Managed Identities (system & user-assigned) ○○○○○ → Target: ●●●●○
- [ ] Azure RBAC (Role-Based Access Control) ○○○○○ → Target: ●●●●●
- [ ] Azure AD integration with AKS ○○○○○ → Target: ●●●●○

#### Storage Fundamentals
- [ ] Azure Blob Storage ○○○○○ → Target: ●●●○○
- [ ] Storage Accounts and types ○○○○○ → Target: ●●●○○
- [ ] Azure Disk types (Standard, Premium SSD) ○○○○○ → Target: ●●●○○
- [ ] Azure Files ○○○○○ → Target: ●●○○○

---

### Intermediate Skills

#### Advanced Networking
- [ ] VNet Peering (global and regional) ○○○○○ → Target: ●●●●○
- [ ] Private Endpoints and Private Link ○○○○○ → Target: ●●●●○
- [ ] Azure DNS (private and public zones) ○○○○○ → Target: ●●●○○
- [ ] Application Gateway ○○○○○ → Target: ●●●○○
- [ ] Azure Firewall ○○○○○ → Target: ●●●○○
- [ ] User-Defined Routes (UDR) ○○○○○ → Target: ●●●○○
- [ ] Service Endpoints ○○○○○ → Target: ●●○○○

#### Monitoring & Observability
- [ ] Azure Monitor fundamentals ○○○○○ → Target: ●●●●○
- [ ] Log Analytics workspace setup ○○○○○ → Target: ●●●●○
- [ ] KQL (Kusto Query Language) basics ○○○○○ → Target: ●●●●○
- [ ] Azure Monitor Metrics ○○○○○ → Target: ●●●○○
- [ ] Application Insights ○○○○○ → Target: ●●●○○
- [ ] Diagnostic settings configuration ○○○○○ → Target: ●●●○○
- [ ] Alert rules and action groups ○○○○○ → Target: ●●●○○

#### Infrastructure as Code (IaC)
- [ ] ARM template basics ○○○○○ → Target: ●●○○○
- [ ] Bicep language fundamentals ○○○○○ → Target: ●●●○○
- [ ] Terraform for Azure basics ○○○○○ → Target: ●●●●○
- [ ] Terraform state management ○○○○○ → Target: ●●●○○
- [ ] Terraform modules ○○○○○ → Target: ●●●○○

#### Cost Management
- [ ] Resource tagging strategy ○○○○○ → Target: ●●●○○
- [ ] Cost analysis and budgets ○○○○○ → Target: ●●●○○
- [ ] Azure Advisor recommendations ○○○○○ → Target: ●●○○○
- [ ] Right-sizing resources ○○○○○ → Target: ●●●○○

---

### Advanced Skills

#### Enterprise Architecture
- [ ] Hub-Spoke network topology ○○○○○ → Target: ●●●●○
- [ ] Azure Landing Zones concept ○○○○○ → Target: ●●●○○
- [ ] Multi-region design patterns ○○○○○ → Target: ●●○○○
- [ ] Traffic routing strategies ○○○○○ → Target: ●●●○○

#### Governance & Compliance
- [ ] Azure Policy creation and assignment ○○○○○ → Target: ●●●●○
- [ ] Custom policy definitions ○○○○○ → Target: ●●○○○
- [ ] Azure Blueprints ○○○○○ → Target: ●●○○○
- [ ] Management group hierarchies ○○○○○ → Target: ●●●○○
- [ ] Compliance reporting ○○○○○ → Target: ●●○○○

#### Advanced IaC & Automation
- [ ] Terraform workspaces ○○○○○ → Target: ●●●○○
- [ ] Terraform remote backends (Azure Storage) ○○○○○ → Target: ●●●○○
- [ ] CI/CD integration for IaC ○○○○○ → Target: ●●●●○
- [ ] Terraform testing strategies ○○○○○ → Target: ●●○○○

---

## 🔗 Key Integrations

### Azure → Kubernetes/AKS
- VNets and subnets for AKS node pools
- Private AKS clusters using Private Link
- Azure CNI networking for AKS
- Azure Disk/File CSI drivers for persistent storage

### Azure → Security
- Azure AD/Entra ID for cluster authentication
- Managed Identity for AKS kubelet
- Key Vault for secrets management
- Azure Firewall for egress control

### Azure → Observability
- Container Insights for AKS monitoring
- Log Analytics as central logging hub
- Azure Monitor integration for metrics and alerts

---

## 📖 Resources

### Official Documentation
- [Azure Documentation](https://docs.microsoft.com/azure/)
- [Microsoft Learn - Azure Fundamentals](https://learn.microsoft.com/training/paths/azure-fundamentals/)
- [Azure Architecture Center](https://docs.microsoft.com/azure/architecture/)
- [Well-Architected Framework](https://docs.microsoft.com/azure/architecture/framework/)

### Learning Paths
- Microsoft Learn: "AZ-104: Azure Administrator"
- Microsoft Learn: "AZ-305: Azure Solutions Architect"
- A Cloud Guru / Pluralsight: Azure learning paths

### Tools
- [Azure CLI](https://docs.microsoft.com/cli/azure/)
- [Azure PowerShell](https://docs.microsoft.com/powershell/azure/)
- [Azure Portal](https://portal.azure.com)
- [Terraform Azure Provider](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs)

### Hands-on Practice
- Azure Free Account (12 months free services)
- Microsoft Learn sandbox environments
- Azure Quickstart Templates

---

**Last Updated**: February 2026
