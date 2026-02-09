# Observability

Monitoring, logging, metrics, and tracing to ensure system health, performance, and rapid troubleshooting in production AKS environments.

## 🎯 Domain Overview

Observability provides visibility into system behavior through metrics, logs, and traces. It's essential for understanding what's happening in your AKS clusters, identifying issues before they become incidents, and maintaining SLAs.

### The Three Pillars
1. **Metrics**: Quantitative measurements over time (CPU, memory, request rate)
2. **Logs**: Discrete event records (application logs, audit logs)
3. **Traces**: Request flow across distributed services

---

## 📚 Skills Checklist

### Foundation Skills

#### Azure Monitor Basics
- [ ] Understanding Azure Monitor architecture ○○○○○ → Target: ●●●●○
- [ ] Metrics vs Logs distinction ○○○○○ → Target: ●●●●○
- [ ] Azure Monitor workspace setup ○○○○○ → Target: ●●●○○
- [ ] Metric Explorer basics ○○○○○ → Target: ●●●○○
- [ ] Basic alerting setup ○○○○○ → Target: ●●●●○
- [ ] Action Groups configuration ○○○○○ → Target: ●●●○○

#### Log Analytics
- [ ] Log Analytics workspace fundamentals ○○○○○ → Target: ●●●●○
- [ ] KQL (Kusto Query Language) basics ○○○○○ → Target: ●●●●○
- [ ] Simple log queries (search, filter, sort) ○○○○○ → Target: ●●●●○
- [ ] Time-range queries ○○○○○ → Target: ●●●○○
- [ ] Common log tables (ContainerLog, Perf, etc.) ○○○○○ → Target: ●●●●○

#### Application Insights
- [ ] Application Insights setup ○○○○○ → Target: ●●●○○
- [ ] Application map ○○○○○ → Target: ●●●○○
- [ ] Performance monitoring ○○○○○ → Target: ●●●○○
- [ ] Failure and exception tracking ○○○○○ → Target: ●●●○○
- [ ] Live metrics stream ○○○○○ → Target: ●●○○○

#### Container Insights (AKS)
- [ ] Enabling Container Insights on AKS ○○○○○ → Target: ●●●●○
- [ ] Cluster-level metrics ○○○○○ → Target: ●●●○○
- [ ] Node and pod performance views ○○○○○ → Target: ●●●●○
- [ ] Container logs access ○○○○○ → Target: ●●●●○
- [ ] Live container logs ○○○○○ → Target: ●●●○○

---

### Intermediate Skills

#### Advanced KQL
- [ ] Aggregation functions (count, sum, avg, max, min) ○○○○○ → Target: ●●●●○
- [ ] Grouping and summarize operations ○○○○○ → Target: ●●●●○
- [ ] Join operations ○○○○○ → Target: ●●●○○
- [ ] Time-series analysis ○○○○○ → Target: ●●●○○
- [ ] Regular expressions in KQL ○○○○○ → Target: ●●○○○
- [ ] Creating reusable queries ○○○○○ → Target: ●●●○○

#### Prometheus Fundamentals
- [ ] Prometheus architecture and components ○○○○○ → Target: ●●●●○
- [ ] Installing Prometheus on AKS ○○○○○ → Target: ●●●○○
- [ ] Service discovery in Kubernetes ○○○○○ → Target: ●●●○○
- [ ] Scrape configurations ○○○○○ → Target: ●●●○○
- [ ] PromQL basics (queries) ○○○○○ → Target: ●●●●○
- [ ] Recording rules ○○○○○ → Target: ●●○○○
- [ ] Alert rules in Prometheus ○○○○○ → Target: ●●●○○

#### Grafana
- [ ] Grafana installation and setup ○○○○○ → Target: ●●●●○
- [ ] Data source configuration (Prometheus, Azure Monitor) ○○○○○ → Target: ●●●●○
- [ ] Dashboard creation basics ○○○○○ → Target: ●●●●○
- [ ] Panel types and visualizations ○○○○○ → Target: ●●●○○
- [ ] Variables and templating ○○○○○ → Target: ●●●○○
- [ ] Importing community dashboards ○○○○○ → Target: ●●●○○
- [ ] Alert configuration in Grafana ○○○○○ → Target: ●●●○○

#### Log Aggregation
- [ ] Log collection patterns ○○○○○ → Target: ●●●○○
- [ ] Fluentd/Fluent Bit basics ○○○○○ → Target: ●●○○○
- [ ] Log parsing and transformation ○○○○○ → Target: ●●○○○
- [ ] Log shipping to Log Analytics ○○○○○ → Target: ●●●○○
- [ ] Structured logging best practices ○○○○○ → Target: ●●●○○

#### Alerting Strategies
- [ ] Alert rule design (when to alert, thresholds) ○○○○○ → Target: ●●●●○
- [ ] Multi-dimensional alerts ○○○○○ → Target: ●●●○○
- [ ] Alert severity levels ○○○○○ → Target: ●●●○○
- [ ] Alert routing and escalation ○○○○○ → Target: ●●●○○
- [ ] Reducing alert fatigue ○○○○○ → Target: ●●●○○
- [ ] On-call notification integrations (Teams, Slack, PagerDuty) ○○○○○ → Target: ●●●○○

#### Dashboard Design
- [ ] Designing effective dashboards ○○○○○ → Target: ●●●●○
- [ ] RED method (Rate, Errors, Duration) ○○○○○ → Target: ●●●○○
- [ ] USE method (Utilization, Saturation, Errors) ○○○○○ → Target: ●●●○○
- [ ] Creating role-specific dashboards ○○○○○ → Target: ●●●○○
- [ ] Real-time vs historical views ○○○○○ → Target: ●●○○○

---

### Advanced Skills

#### Distributed Tracing
- [ ] Understanding distributed tracing concepts ○○○○○ → Target: ●●●○○
- [ ] OpenTelemetry fundamentals ○○○○○ → Target: ●●●○○
- [ ] Jaeger installation and setup ○○○○○ → Target: ●●○○○
- [ ] Tempo (Grafana's tracing backend) ○○○○○ → Target: ●●○○○
- [ ] Trace instrumentation (auto vs manual) ○○○○○ → Target: ●●○○○
- [ ] Span context propagation ○○○○○ → Target: ●●○○○
- [ ] Trace sampling strategies ○○○○○ → Target: ●●○○○

#### OpenTelemetry
- [ ] OpenTelemetry Collector configuration ○○○○○ → Target: ●●●○○
- [ ] OTLP protocol ○○○○○ → Target: ●●○○○
- [ ] Exporter configurations ○○○○○ → Target: ●●○○○
- [ ] Application instrumentation with OTel SDKs ○○○○○ → Target: ●●○○○
- [ ] Integrating OTel with Azure Monitor ○○○○○ → Target: ●●○○○

#### SRE Practices
- [ ] Defining SLIs (Service Level Indicators) ○○○○○ → Target: ●●●●○
- [ ] Setting SLOs (Service Level Objectives) ○○○○○ → Target: ●●●●○
- [ ] SLA (Service Level Agreements) understanding ○○○○○ → Target: ●●●○○
- [ ] Error budgets ○○○○○ → Target: ●●●○○
- [ ] Toil reduction strategies ○○○○○ → Target: ●●○○○
- [ ] Post-incident reviews (blameless) ○○○○○ → Target: ●●●○○

#### Synthetic Monitoring
- [ ] Active uptime monitoring ○○○○○ → Target: ●●●○○
- [ ] HTTP/HTTPS endpoint checks ○○○○○ → Target: ●●●○○
- [ ] Multi-step transaction monitoring ○○○○○ → Target: ●●○○○
- [ ] Azure Application Insights availability tests ○○○○○ → Target: ●●○○○

#### Advanced Analytics
- [ ] Capacity planning using metrics ○○○○○ → Target: ●●●○○
- [ ] Trend analysis ○○○○○ → Target: ●●○○○
- [ ] Anomaly detection ○○○○○ → Target: ●●○○○
- [ ] Correlation analysis (logs + metrics + traces) ○○○○○ → Target: ●●●○○
- [ ] Cost optimization via observability data ○○○○○ → Target: ●●○○○

#### Performance Profiling
- [ ] Application profiling tools ○○○○○ → Target: ●●○○○
- [ ] CPU and memory profiling ○○○○○ → Target: ●●○○○
- [ ] Identifying bottlenecks ○○○○○ → Target: ●●●○○
- [ ] Query performance analysis ○○○○○ → Target: ●●○○○

---

## 🔗 Key Integrations

### Observability → Kubernetes
- Container Insights for AKS cluster monitoring
- Prometheus metrics from K8s components
- Pod and node log collection
- Kubernetes events monitoring

### Observability → Azure
- Azure Monitor integration
- Log Analytics as central log store
- Application Insights for app telemetry
- Azure resource metrics

### Observability → CI/CD
- Deployment tracking in metrics/dashboards
- Pipeline failure alerting
- Release correlation with incidents
- Automated testing metrics

### Observability → Security
- Audit log analysis
- Anomaly detection for security events
- Failed authentication monitoring
- Security alert correlation

---

## 📖 Resources

### Official Documentation
- [Azure Monitor Documentation](https://docs.microsoft.com/azure/azure-monitor/)
- [Container Insights](https://docs.microsoft.com/azure/azure-monitor/containers/container-insights-overview)
- [KQL Reference](https://docs.microsoft.com/azure/data-explorer/kusto/query/)
- [Prometheus Documentation](https://prometheus.io/docs/)
- [Grafana Documentation](https://grafana.com/docs/)
- [OpenTelemetry Docs](https://opentelemetry.io/docs/)

### Learning Paths
- Microsoft Learn: "Monitor and troubleshoot Azure resources"
- [PromQL Cheat Sheet](https://promlabs.com/promql-cheat-sheet/)
- Grafana tutorials and examples

### Tools
- [Prometheus](https://prometheus.io/)
- [Grafana](https://grafana.com/)
- [Jaeger](https://www.jaegertracing.io/)
- [Tempo](https://grafana.com/oss/tempo/)
- [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/)
- [k9s](https://k9scli.io/) - for quick cluster inspection
- [Stern](https://github.com/stern/stern) - multi-pod log tailing

### Books & Resources
- "Site Reliability Engineering" (Google SRE Book)
- "The Art of Monitoring" by James Turnbull
- "Observability Engineering" by Charity Majors et al.
- [KQL Query Samples](https://github.com/rod-trent/SentinelKQL)

### Hands-on Practice
- Set up Prometheus + Grafana on local K8s cluster
- Create custom dashboards for sample applications
- Write KQL queries in Log Analytics workspace
- Implement distributed tracing in a microservices demo app

---

**Last Updated**: February 2026
