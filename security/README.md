# Security

Security practices spanning Azure, Kubernetes, CI/CD, and application layers - identity management, network security, secrets, compliance, and threat detection.

## 🎯 Domain Overview

Security is a cross-cutting concern that spans all other domains. From infrastructure security in Azure, to runtime security in Kubernetes, to pipeline security in CI/CD - adopting zero-trust principles and defense-in-depth strategies is critical for production environments.

## 📜 Certification Path

- [ ] **AZ-500**: Azure Security Engineer Associate ○○○○○ → Target: ●●●●○
- [ ] **CKS**: Certified Kubernetes Security Specialist ○○○○○ → Target: ●●●○○

---

## 📚 Skills Checklist

### Azure Security

#### Identity & Access Management
- [ ] Azure AD / Entra ID security fundamentals ○○○○○ → Target: ●●●●○
- [ ] Azure RBAC roles and assignments ○○○○○ → Target: ●●●●●
- [ ] Custom RBAC role creation ○○○○○ → Target: ●●●○○
- [ ] Service Principal management and rotation ○○○○○ → Target: ●●●●○
- [ ] Managed Identity (system/user-assigned) ○○○○○ → Target: ●●●●●
- [ ] Conditional Access policies ○○○○○ → Target: ●●●○○
- [ ] Privileged Identity Management (PIM) ○○○○○ → Target: ●●○○○
- [ ] Multi-Factor Authentication (MFA) enforcement ○○○○○ → Target: ●●●○○

#### Network Security
- [ ] Network Security Groups (NSGs) rules ○○○○○ → Target: ●●●●○
- [ ] Application Security Groups (ASGs) ○○○○○ → Target: ●●○○○
- [ ] Azure Firewall configuration ○○○○○ → Target: ●●●○○
- [ ] Private Endpoints for services ○○○○○ → Target: ●●●●○
- [ ] DDoS Protection ○○○○○ → Target: ●●○○○
- [ ] Azure Front Door WAF ○○○○○ → Target: ●●○○○

#### Data Protection
- [ ] Encryption at rest (Azure Storage, Disk) ○○○○○ → Target: ●●●○○
- [ ] Encryption in transit (TLS/SSL) ○○○○○ → Target: ●●●●○
- [ ] Azure Key Vault fundamentals ○○○○○ → Target: ●●●●●
- [ ] Key Vault access policies vs RBAC ○○○○○ → Target: ●●●○○
- [ ] Certificate management in Key Vault ○○○○○ → Target: ●●●○○
- [ ] Customer-managed keys (CMK) ○○○○○ → Target: ●●○○○

#### Compliance & Governance
- [ ] Azure Policy for security compliance ○○○○○ → Target: ●●●●○
- [ ] Microsoft Defender for Cloud (formerly Security Center) ○○○○○ → Target: ●●●●○
- [ ] Security score improvements ○○○○○ → Target: ●●●○○
- [ ] Compliance dashboard ○○○○○ → Target: ●●○○○
- [ ] Resource tagging for governance ○○○○○ → Target: ●●●○○

#### Audit & Monitoring
- [ ] Activity logs and security alerts ○○○○○ → Target: ●●●●○
- [ ] Diagnostic settings for security ○○○○○ → Target: ●●●○○
- [ ] Azure Sentinel basics (SIEM) ○○○○○ → Target: ●●○○○
- [ ] Security incident investigation ○○○○○ → Target: ●●○○○

---

### Kubernetes Security

#### Cluster Security
- [ ] Private AKS clusters ○○○○○ → Target: ●●●●○
- [ ] API server authorized IP ranges ○○○○○ → Target: ●●●●○
- [ ] Azure AD integration with AKS ○○○○○ → Target: ●●●●○
- [ ] Disabling local accounts ○○○○○ → Target: ●●●○○
- [ ] Node security and hardening ○○○○○ → Target: ●●●○○
- [ ] etcd encryption ○○○○○ → Target: ●●○○○

#### Kubernetes RBAC
- [ ] Kubernetes RBAC fundamentals ○○○○○ → Target: ●●●●●
- [ ] Roles vs ClusterRoles ○○○○○ → Target: ●●●●○
- [ ] RoleBindings vs ClusterRoleBindings ○○○○○ → Target: ●●●●○
- [ ] Service Account management ○○○○○ → Target: ●●●●○
- [ ] Least privilege principle implementation ○○○○○ → Target: ●●●●○
- [ ] RBAC troubleshooting (can-i, auth can-i) ○○○○○ → Target: ●●●○○

#### Pod Security
- [ ] Pod Security Standards (restricted, baseline, privileged) ○○○○○ → Target: ●●●●○
- [ ] Pod Security Admission ○○○○○ → Target: ●●●○○
- [ ] Security Contexts (runAsNonRoot, readOnlyRootFilesystem) ○○○○○ → Target: ●●●●○
- [ ] Privileged containers risks ○○○○○ → Target: ●●●○○
- [ ] Capabilities dropping ○○○○○ → Target: ●●●○○
- [ ] AppArmor profiles ○○○○○ → Target: ●●○○○
- [ ] Seccomp profiles ○○○○○ → Target: ●●○○○

#### Network Security
- [ ] Kubernetes Network Policies ○○○○○ → Target: ●●●●○
- [ ] Ingress network policies ○○○○○ → Target: ●●●○○
- [ ] Egress network policies ○○○○○ → Target: ●●●○○
- [ ] Default deny policies ○○○○○ → Target: ●●●○○
- [ ] Service mesh for mTLS (Istio, Linkerd) ○○○○○ → Target: ●●○○○
- [ ] Network policy testing ○○○○○ → Target: ●●○○○

#### Image Security
- [ ] Image scanning (Trivy, Aqua, Snyk) ○○○○○ → Target: ●●●●○
- [ ] ACR vulnerability scanning ○○○○○ → Target: ●●●●○
- [ ] Trusted registries enforcement ○○○○○ → Target: ●●●○○
- [ ] Image pull policies ○○○○○ → Target: ●●●○○
- [ ] Image signing and verification (Cosign) ○○○○○ → Target: ●●○○○
- [ ] Base image selection best practices ○○○○○ → Target: ●●●○○

#### Secrets Management
- [ ] Kubernetes Secrets basics ○○○○○ → Target: ●●●●○
- [ ] Azure Key Vault integration with AKS ○○○○○ → Target: ●●●●●
- [ ] CSI Secrets Store driver ○○○○○ → Target: ●●●●○
- [ ] External Secrets Operator ○○○○○ → Target: ●●●○○
- [ ] Sealed Secrets ○○○○○ → Target: ●●○○○
- [ ] Secret rotation strategies ○○○○○ → Target: ●●●○○
- [ ] Avoiding secrets in environment variables ○○○○○ → Target: ●●●○○

#### Runtime Security
- [ ] Falco for runtime threat detection ○○○○○ → Target: ●●○○○
- [ ] Admission controllers (validating, mutating) ○○○○○ → Target: ●●●○○
- [ ] OPA Gatekeeper policies ○○○○○ → Target: ●●●○○
- [ ] Pod Security Policies (deprecated, awareness) ○○○○○ → Target: ●●○○○

---

### CI/CD Security

#### Pipeline Security
- [ ] Securing pipeline secrets and variables ○○○○○ → Target: ●●●●○
- [ ] Service connection security ○○○○○ → Target: ●●●○○
- [ ] Pipeline approval workflows ○○○○○ → Target: ●●●●○
- [ ] Least privilege for pipeline agents ○○○○○ → Target: ●●●○○
- [ ] Auditing pipeline runs ○○○○○ → Target: ●●●○○

#### Supply Chain Security
- [ ] SBOM (Software Bill of Materials) generation ○○○○○ → Target: ●●●○○
- [ ] Artifact signing (Cosign) ○○○○○ → Target: ●●○○○
- [ ] Provenance tracking ○○○○○ → Target: ●●○○○
- [ ] Dependency scanning (npm audit, pip-audit) ○○○○○ → Target: ●●●○○
- [ ] SLSA framework awareness ○○○○○ → Target: ●●○○○

#### Scanning Integration
- [ ] SAST (Static Application Security Testing) in pipelines ○○○○○ → Target: ●●●○○
- [ ] DAST (Dynamic Application Security Testing) ○○○○○ → Target: ●●○○○
- [ ] Container image scanning in CI ○○○○○ → Target: ●●●●○
- [ ] IaC security scanning (Checkov, tfsec) ○○○○○ → Target: ●●●○○
- [ ] Secret scanning in Git repos ○○○○○ → Target: ●●●●○

#### Credential Management
- [ ] Git secret detection tools ○○○○○ → Target: ●●●●○
- [ ] Preventing secrets in code ○○○○○ → Target: ●●●●○
- [ ] Credential rotation automation ○○○○○ → Target: ●●○○○
- [ ] Secure credential storage in pipelines ○○○○○ → Target: ●●●○○

---

### Cross-Cutting Security

#### Zero Trust Architecture
- [ ] Zero trust principles understanding ○○○○○ → Target: ●●●●○
- [ ] Workload identity implementation ○○○○○ → Target: ●●●○○
- [ ] Micro-segmentation strategies ○○○○○ → Target: ●●○○○
- [ ] Just-in-time access ○○○○○ → Target: ●●○○○

#### Compliance Frameworks
- [ ] CIS Benchmarks (Azure, Kubernetes) ○○○○○ → Target: ●●●●○
- [ ] PCI-DSS awareness ○○○○○ → Target: ●●○○○
- [ ] SOC 2 compliance ○○○○○ → Target: ●●○○○
- [ ] GDPR data protection principles ○○○○○ → Target: ●●○○○
- [ ] Compliance scanning automation ○○○○○ → Target: ●●○○○

#### Threat Detection & Response
- [ ] Azure Sentinel integration ○○○○○ → Target: ●●○○○
- [ ] Security alert triage ○○○○○ → Target: ●●●○○
- [ ] Incident response playbooks ○○○○○ → Target: ●●○○○
- [ ] Threat intelligence integration ○○○○○ → Target: ●●○○○
- [ ] Forensics and log analysis ○○○○○ → Target: ●●○○○

#### Security Best Practices
- [ ] Defense in depth strategy ○○○○○ → Target: ●●●●○
- [ ] Security by default mindset ○○○○○ → Target: ●●●●○
- [ ] Regular security assessments ○○○○○ → Target: ●●●○○
- [ ] Vulnerability management process ○○○○○ → Target: ●●●○○
- [ ] Security awareness and training ○○○○○ → Target: ●●●○○

---

## 🔗 Key Integrations

### Security → Azure
- Azure AD for authentication
- Key Vault for secrets
- RBAC for authorization
- Defender for Cloud for posture management

### Security → Kubernetes
- Azure AD Pod Identity / Workload Identity
- Network Policies for pod communication
- K8s RBAC for cluster access
- Key Vault CSI driver for secrets

### Security → CI/CD
- Secure secret injection in pipelines
- Image scanning before deployment
- SAST/DAST in build process
- Supply chain security verification

### Security → Observability
- Security logs to SIEM
- Alert correlation
- Anomaly detection
- Audit trail analysis

---

## 📖 Resources

### Official Documentation
- [Azure Security Documentation](https://docs.microsoft.com/azure/security/)
- [AKS Security Best Practices](https://docs.microsoft.com/azure/aks/operator-best-practices-cluster-security)
- [Kubernetes Security Docs](https://kubernetes.io/docs/concepts/security/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)

### Certification Resources
- [AZ-500 Study Guide](https://learn.microsoft.com/certifications/azure-security-engineer/)
- [CKS Exam Curriculum](https://github.com/cncf/curriculum/blob/master/CKS_Curriculum.pdf)

### Security Tools
- [Trivy](https://github.com/aquasecurity/trivy) - vulnerability scanner
- [Falco](https://falco.org/) - runtime security
- [OPA/Gatekeeper](https://open-policy-agent.github.io/gatekeeper/) - policy enforcement
- [Kubesec](https://kubesec.io/) - security risk analysis
- [kube-bench](https://github.com/aquasecurity/kube-bench) - CIS benchmark checker
- [Checkov](https://www.checkov.io/) - IaC scanning

### Benchmarks & Standards
- [CIS Azure Benchmark](https://www.cisecurity.org/benchmark/azure)
- [CIS Kubernetes Benchmark](https://www.cisecurity.org/benchmark/kubernetes)
- [NSA Kubernetes Hardening Guide](https://www.nsa.gov/Press-Room/News-Highlights/Article/Article/2716980/)

### Learning Resources
- [Kubernetes Security Best Practices](https://kubernetes.io/docs/concepts/security/security-checklist/)
- Microsoft Learn: "AZ-500 Security Engineer"
- "[Hacking Kubernetes](https://www.oreilly.com/library/view/hacking-kubernetes/9781492081722/)" book
- Linux Foundation CKS course

### Communities
- Cloud Native Security community
- r/netsec, r/kubernetes

---

**Last Updated**: February 2026
