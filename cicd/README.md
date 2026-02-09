# CI/CD

Continuous Integration and Continuous Deployment pipelines for automated building, testing, and deploying applications to AKS using modern GitOps practices.

## 🎯 Domain Overview

CI/CD is the automation backbone for delivering software changes reliably and frequently. Mastering pipeline creation, GitOps workflows, and deployment strategies is essential for maintaining production-grade AKS workloads.

---

## 📚 Skills Checklist

### Foundation Skills

#### Version Control Fundamentals
- [ ] Git basics (clone, commit, push, pull) ○○○○○ → Target: ●●●●●
- [ ] Branching and merging ○○○○○ → Target: ●●●●○
- [ ] Git workflows (GitFlow, trunk-based development) ○○○○○ → Target: ●●●●○
- [ ] Pull requests and code review process ○○○○○ → Target: ●●●●○
- [ ] Resolving merge conflicts ○○○○○ → Target: ●●●○○

#### Pipeline Basics
- [ ] Understanding CI vs CD vs CD (Continuous Delivery vs Deployment) ○○○○○ → Target: ●●●●○
- [ ] Pipeline stages concept (build, test, deploy) ○○○○○ → Target: ●●●●○
- [ ] Artifacts and artifact management ○○○○○ → Target: ●●●○○
- [ ] Environment variables and secrets in pipelines ○○○○○ → Target: ●●●●○

#### Azure DevOps
- [ ] Azure DevOps project setup ○○○○○ → Target: ●●●●○
- [ ] Azure Repos (Git repositories) ○○○○○ → Target: ●●●○○
- [ ] Azure Pipelines YAML syntax ○○○○○ → Target: ●●●●○
- [ ] Pipeline triggers (CI, scheduled, manual) ○○○○○ → Target: ●●●●○
- [ ] Service connections ○○○○○ → Target: ●●●○○
- [ ] Azure Artifacts ○○○○○ → Target: ●●○○○

#### GitHub Actions
- [ ] GitHub Actions workflow syntax ○○○○○ → Target: ●●●●○
- [ ] Workflow triggers (push, PR, schedule, manual) ○○○○○ → Target: ●●●●○
- [ ] Jobs, steps, and actions ○○○○○ → Target: ●●●●○
- [ ] GitHub-hosted vs self-hosted runners ○○○○○ → Target: ●●●○○
- [ ] GitHub Secrets and variables ○○○○○ → Target: ●●●●○
- [ ] Marketplace actions ○○○○○ → Target: ●●●○○

---

### Intermediate Skills

#### Container Workflows
- [ ] Building Docker images in pipelines ○○○○○ → Target: ●●●●○
- [ ] Multi-stage builds optimization ○○○○○ → Target: ●●●○○
- [ ] Image tagging strategies (semver, commit SHA, latest) ○○○○○ → Target: ●●●●○
- [ ] Pushing images to ACR ○○○○○ → Target: ●●●●○
- [ ] Container image scanning in pipelines ○○○○○ → Target: ●●●○○
- [ ] Image vulnerability remediation ○○○○○ → Target: ●●○○○

#### Pipeline Patterns
- [ ] Pipeline templates and reusability ○○○○○ → Target: ●●●●○
- [ ] Matrix builds (multiple versions/platforms) ○○○○○ → Target: ●●○○○
- [ ] Conditional execution ○○○○○ → Target: ●●●○○
- [ ] Pipeline variables and parameters ○○○○○ → Target: ●●●○○
- [ ] Dependency management (caching) ○○○○○ → Target: ●●●○○

#### GitOps Fundamentals
- [ ] GitOps principles (declarative, versioned, automated) ○○○○○ → Target: ●●●●○
- [ ] Git as single source of truth ○○○○○ → Target: ●●●●○
- [ ] Pull-based vs push-based deployments ○○○○○ → Target: ●●●○○
- [ ] ArgoCD setup and configuration ○○○○○ → Target: ●●●●○
- [ ] Flux setup and configuration ○○○○○ → Target: ●●●○○
- [ ] Application definitions and syncing ○○○○○ → Target: ●●●○○

#### Deployment Strategies
- [ ] Rolling updates ○○○○○ → Target: ●●●●○
- [ ] Blue-green deployments ○○○○○ → Target: ●●●○○
- [ ] Canary deployments ○○○○○ → Target: ●●●○○
- [ ] A/B testing concepts ○○○○○ → Target: ●●○○○
- [ ] Rollback strategies ○○○○○ → Target: ●●●○○

#### Environment Management
- [ ] Dev/Staging/Prod promotion flows ○○○○○ → Target: ●●●●○
- [ ] Environment-specific configuration ○○○○○ → Target: ●●●●○
- [ ] Approval gates and manual interventions ○○○○○ → Target: ●●●○○
- [ ] Environment variables management ○○○○○ → Target: ●●●○○

#### Helm & Kustomize in CI/CD
- [ ] Helm chart packaging in pipelines ○○○○○ → Target: ●●●○○
- [ ] Helm chart versioning ○○○○○ → Target: ●●●○○
- [ ] Helm chart repositories ○○○○○ → Target: ●●○○○
- [ ] Kustomize overlays for environments ○○○○○ → Target: ●●●○○
- [ ] Integrating Helm/Kustomize with GitOps ○○○○○ → Target: ●●●○○

---

### Advanced Skills

#### Pipeline Optimization
- [ ] Parallel job execution ○○○○○ → Target: ●●●○○
- [ ] Build caching strategies ○○○○○ → Target: ●●●○○
- [ ] Incremental builds ○○○○○ → Target: ●●○○○
- [ ] Self-hosted agents/runners optimization ○○○○○ → Target: ●●○○○
- [ ] Pipeline performance profiling ○○○○○ → Target: ●●○○○

#### Advanced GitOps
- [ ] Multi-cluster deployments ○○○○○ → Target: ●●●○○
- [ ] GitOps with multiple environments ○○○○○ → Target: ●●●○○
- [ ] Auto-sync policies and patterns ○○○○○ → Target: ●●●○○
- [ ] Webhook-based syncing ○○○○○ → Target: ●●○○○
- [ ] Progressive delivery with Flagger ○○○○○ → Target: ●●○○○

#### Release Orchestration
- [ ] Release pipelines vs build pipelines ○○○○○ → Target: ●●●○○
- [ ] Approval workflows ○○○○○ → Target: ●●●○○
- [ ] Release gates (automated quality checks) ○○○○○ → Target: ●●○○○
- [ ] Deployment windows and scheduling ○○○○○ → Target: ●●○○○

#### Testing Integration
- [ ] Unit test integration in pipelines ○○○○○ → Target: ●●●●○
- [ ] Integration test automation ○○○○○ → Target: ●●●○○
- [ ] End-to-end (E2E) testing ○○○○○ → Target: ●●○○○
- [ ] Test coverage reporting ○○○○○ → Target: ●●●○○
- [ ] Performance testing integration ○○○○○ → Target: ●●○○○
- [ ] Smoke tests post-deployment ○○○○○ → Target: ●●●○○

#### Observability & Metrics
- [ ] Pipeline metrics and dashboards ○○○○○ → Target: ●●●○○
- [ ] Deployment tracking and tracing ○○○○○ → Target: ●●○○○
- [ ] Build/deployment success rates ○○○○○ → Target: ●●○○○
- [ ] DORA metrics (deployment frequency, lead time, MTTR, change failure rate) ○○○○○ → Target: ●●●○○
- [ ] Pipeline failure analysis and alerting ○○○○○ → Target: ●●○○○

---

## 🔗 Key Integrations

### CI/CD → Kubernetes
- Automated deployments to AKS clusters
- Kubernetes manifest updates via GitOps
- Helm chart deployments
- kubectl commands in pipelines

### CI/CD → Azure
- Service connections to Azure subscriptions
- ACR image push/pull
- Azure Key Vault secret retrieval
- Azure resource provisioning

### CI/CD → Security
- Secret scanning in repositories
- SAST (Static Application Security Testing)
- Container image vulnerability scanning
- Dependency scanning
- Supply chain security (SBOM, signing)

### CI/CD → Observability
- Deployment annotations in monitoring systems
- Release tracking in Application Insights
- Log correlation with deployment events
- Automated alerting on deployment failures

---

## 📖 Resources

### Official Documentation
- [Azure DevOps Pipelines Docs](https://docs.microsoft.com/azure/devops/pipelines/)
- [GitHub Actions Documentation](https://docs.github.com/actions)
- [ArgoCD Documentation](https://argo-cd.readthedocs.io/)
- [Flux Documentation](https://fluxcd.io/docs/)

### Learning Paths
- Microsoft Learn: "Build applications with Azure DevOps"
- GitHub Learning Lab: "GitHub Actions"
- [GitOps Guide by Weaveworks](https://www.weave.works/technologies/gitops/)

### Tools
- Azure DevOps
- GitHub Actions
- [ArgoCD](https://argoproj.github.io/cd/)
- [Flux](https://fluxcd.io/)
- [Helm](https://helm.sh/)
- [Kustomize](https://kustomize.io/)
- [Flagger](https://flagger.app/) (progressive delivery)

### Books & Resources
- "Continuous Delivery" by Jez Humble
- "The DevOps Handbook"
- DevOps community blogs and case studies

### Hands-on Practice
- Set up a personal repository with GitHub Actions/Azure Pipelines
- Create a sample app with full CI/CD to AKS
- Implement GitOps with ArgoCD/Flux
- Practice different deployment strategies

---

**Last Updated**: February 2026
