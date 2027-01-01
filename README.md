# Site Reliability Engineering (SRE)

![SRE Architecture](./diagrams/sre-architecture.png)

## Overview

This repository documents the implementation of Site Reliability Engineering (SRE) practices across Crytera's application and on-premises infrastructure.

The objective is to improve service reliability, availability, performance, observability, and operational resilience through automation, monitoring, measurable service objectives, and continuous improvement.

The implementation focuses on two environments:

- **MailCampdev** – Application-level reliability, deployment validation, performance testing, service monitoring, and automated recovery.
- **Homelab** – Kubernetes infrastructure reliability, cluster monitoring, workload health, GitOps operations, and infrastructure observability.

This documentation represents practical SRE engineering implementations rather than theoretical SRE concepts.

---

## Objectives

- Establish measurable Service Level Indicators (SLIs) and Service Level Objectives (SLOs).
- Monitor application and infrastructure availability.
- Detect service degradation and infrastructure failures.
- Implement actionable alerting and incident notification.
- Measure application performance under load.
- Improve deployment reliability through automated validation and rollback.
- Monitor Kubernetes workloads and infrastructure health.
- Establish operational procedures for troubleshooting and recovery.
- Continuously improve reliability through monitoring data and operational feedback.

---

## Architecture

The SRE architecture is organized around application reliability, infrastructure reliability, and centralized observability.

### Application Reliability – MailCampdev

MailCampdev uses an automated CI/CD and GitOps workflow to validate application deployments and monitor application performance.

Key components:

- Codefresh – CI/CD orchestration.
- GitHub – Source code and GitOps configuration.
- Argo CD – Kubernetes deployment reconciliation.
- Kubernetes – Application runtime environment.
- k6 – Performance and load testing.
- Datadog – Application monitoring and observability.
- PagerDuty – Incident notification and escalation.
- Slack – Operational alert notifications.

### Infrastructure Reliability – Homelab

The on-premises environment uses Kubernetes clusters to host applications and supporting infrastructure.

Key components:

- Kubernetes – Container orchestration.
- Terraform – Infrastructure and monitoring configuration management.
- Helm – Kubernetes application deployment.
- Argo CD – GitOps continuous delivery.
- Datadog – Infrastructure and Kubernetes monitoring.
- PagerDuty – Incident notification.
- Slack – Operational notifications.

### Observability and Incident Management

Datadog acts as the centralized monitoring platform for application and infrastructure telemetry.

The monitoring workflow is:

1. Collect application and infrastructure telemetry.
2. Evaluate metrics against defined monitoring conditions.
3. Trigger alerts when reliability conditions are violated.
4. Notify the responsible engineering team through PagerDuty and Slack.
5. Investigate and remediate the incident.
6. Validate recovery through monitoring and service checks.

---

## Technology Stack

| Category | Technology |
|---|---|
| Cloud-native infrastructure | Kubernetes |
| Infrastructure as Code | Terraform |
| Kubernetes packaging | Helm |
| GitOps | Argo CD |
| CI/CD | Codefresh |
| Source control | GitHub |
| Observability | Datadog |
| Incident management | PagerDuty |
| Notifications | Slack |
| Performance testing | Grafana k6 |
| Synthetic monitoring | Datadog Synthetics |

---

# 1. SRE Fundamentals

## 1.1 Service Level Indicators (SLIs)

SLIs measure the actual reliability and performance experienced by a service.

The primary indicators include:

| SLI | Description |
|---|---|
| Availability | Percentage of successful service availability checks |
| Request Success Rate | Percentage of successful HTTP requests |
| Error Rate | Percentage of failed HTTP requests |
| Latency | Time taken to process requests |
| Performance | Application response time under load |
| Infrastructure Health | Kubernetes workload and cluster health |

SLIs should be based on measurable telemetry rather than assumptions about service health.

## 1.2 Service Level Objectives (SLOs)

SLOs define the reliability targets for a service over a specified measurement window.

Example availability objective:

- SLO: 99.9%
- Measurement window: 30 days
- Error budget: 0.1%

The availability SLO is calculated as:

\[
\text{Availability} =
\frac{\text{Successful Service Checks}}{\text{Total Service Checks}}
\times 100
\]

## 1.3 Error Budgets

Error budgets represent the amount of unreliability permitted within an SLO measurement window.

For a 99.9% availability SLO:

| Measurement Window | Error Budget |
|---|---:|
| 30 days | 43.2 minutes |
| 90 days | 129.6 minutes |
| 365 days | 8.76 hours |

Error budgets provide a measurable way to balance feature delivery and service reliability.

---

# 2. Observability

## 2.1 Centralized Monitoring

Datadog is used as the centralized observability platform.

The monitoring implementation covers:

- Application performance.
- Kubernetes cluster health.
- Pod and container states.
- Application availability.
- HTTP response metrics.
- Deployment and operational events.
- Performance test results.

## 2.2 Infrastructure Monitoring

Kubernetes monitoring focuses on detecting workload and infrastructure problems.

Key monitoring conditions include:

| Condition | Purpose |
|---|---|
| CrashLoopBackOff | Detect containers repeatedly restarting |
| ImagePullBackOff | Detect container image retrieval failures |
| OOMKilled | Detect containers terminated due to memory exhaustion |
| Pending Pods | Detect workloads unable to be scheduled |
| Argo CD Sync Status | Detect applications not synchronized with Git |
| Cluster Health | Monitor Kubernetes infrastructure |

## 2.3 Application Monitoring

Application monitoring includes:

- HTTP availability.
- Response time.
- Request failures.
- Application performance.
- Service health checks.
- Synthetic monitoring.

Datadog Synthetics is used to monitor externally accessible services.

Examples:

- MailCamp production availability.
- MailCamp staging availability.
- Template application availability.

---

# 3. Alerting and Incident Management

## 3.1 Datadog Monitors

Datadog monitors are used to detect reliability and infrastructure conditions.

The monitoring implementation includes:

- Kubernetes pod failure monitoring.
- Container restart monitoring.
- Memory-related termination monitoring.
- Pending workload monitoring.
- Argo CD synchronization monitoring.
- Application uptime monitoring.

Infrastructure monitors use an evaluation window to avoid unnecessary notifications caused by transient conditions.

## 3.2 PagerDuty Integration

PagerDuty is integrated with Datadog to support incident notification and escalation.

The DevOps-SRE team is responsible for infrastructure and service reliability incidents.

Key configuration:

| Configuration | Value |
|---|---|
| Team | DevOps-SRE |
| Escalation Policy | EP-DevOps-SRE |
| Incident Priority | P3 for the documented monitoring configuration |
| Acknowledgement Timeout | 1 hour |
| Auto-Resolution Timeout | 4 hours |
| Notification Channel | Slack |

These settings describe the configured PagerDuty service baseline and should be reviewed against individual service policies.

## 3.3 Slack Notifications

Slack provides operational notifications for monitoring and incident events.

The SRE notification channel is:

`slack-sre-alerts`

The integration provides visibility into infrastructure and application incidents.

## 3.4 Incident Management Workflow

1. Datadog detects a monitoring condition.
2. A monitor transitions into an alert state.
3. PagerDuty receives the incident notification.
4. The responsible engineering team investigates.
5. The underlying issue is remediated.
6. Datadog confirms service recovery.
7. The incident is reviewed for further reliability improvements.

---

# 4. Reliability Engineering

## 4.1 Kubernetes Workload Reliability

Kubernetes workload health is monitored through Datadog.

The objective is to identify:

- Unhealthy application containers.
- Failed deployments.
- Scheduling problems.
- Memory exhaustion.
- Container restart loops.
- Application synchronization failures.

## 4.2 GitOps Reliability

Argo CD is used to maintain the desired application state declared in Git.

The GitOps workflow provides:

- Version-controlled deployment configuration.
- Declarative application deployment.
- Deployment reconciliation.
- Visibility into synchronization status.
- A controlled recovery mechanism through Git history.

## 4.3 Service Availability

Service availability is monitored through Datadog Synthetics and application-level telemetry.

Availability monitoring helps identify external service failures that may not be visible through Kubernetes workload health alone.

---

# 5. Performance Engineering

## 5.1 Load Testing

Grafana k6 is used to validate application performance under load.

The MailCampdev performance testing implementation uses:

- k6 Cloud.
- Grafana k6.
- Codefresh pipeline integration.
- HTTP request performance metrics.
- Threshold validation.
- Test execution summaries.

The k6 Cloud environment uses the `control1` stack and the `Crytera-Staging` project.

## 5.2 Performance Metrics

Key metrics include:

| Metric | Description |
|---|---|
| HTTP Requests | Total number of requests executed |
| Request Failure Rate | Percentage of failed HTTP requests |
| Average Latency | Average request response time |
| P90 Latency | 90th percentile response time |
| P95 Latency | 95th percentile response time |
| P99 Latency | 99th percentile response time |
| Checks Passed | Number of successful k6 checks |
| Checks Failed | Number of failed k6 checks |

## 5.3 Performance Validation

Performance tests are integrated into the deployment pipeline.

The pipeline evaluates the test result against configured k6 thresholds.

A failed performance validation can prevent the deployment from being accepted.

---

# 6. Deployment Reliability and Automated Rollback

## 6.1 CI/CD Deployment Validation

MailCampdev uses Codefresh to orchestrate application build, testing, deployment, and validation.

The deployment workflow includes:

1. Build application images.
2. Execute application tests.
3. Publish container images.
4. Update GitOps deployment configuration.
5. Validate deployment manifests.
6. Deploy the application.
7. Execute performance validation.
8. Evaluate deployment health.

## 6.2 Automated Rollback

An automated rollback mechanism is implemented in the Codefresh pipeline.

When the staging k6 performance validation fails, the rollback workflow restores the previous application image tag.

The rollback process includes:

1. Retrieve the previous known application tag through `LAST_TAG`.
2. Update the GitOps application manifest using `yq`.
3. Commit the rollback change to the GitOps repository.
4. Push the updated GitOps configuration.
5. Apply the updated application manifest to Kubernetes.

The rollback mechanism uses GitOps configuration as the source of truth for the recovered application version.

This provides a controlled recovery path when deployment performance validation fails.

## 6.3 Deployment Recovery Principles

- Validate application deployments before accepting them.
- Preserve the last known application version.
- Keep deployment changes version-controlled.
- Use GitOps to reconcile the recovered configuration.
- Validate service health after rollback.

---

# 7. Infrastructure Reliability – Homelab

## 7.1 Kubernetes Infrastructure

The on-premises environment operates multiple Kubernetes clusters.

The SRE implementation focuses on:

- Cluster availability.
- Kubernetes node health.
- Pod health and scheduling.
- Container resource utilization.
- Application deployment status.
- Infrastructure monitoring.
- Operational recovery.

## 7.2 Infrastructure as Code

Terraform is used to manage infrastructure and monitoring configurations.

The Datadog implementation includes Terraform-managed:

- Monitoring configuration.
- Datadog teams.
- Datadog users and access roles.
- Monitors.
- Notification rules.
- SRE-related integrations.

This allows monitoring configuration to be maintained through version-controlled infrastructure code.

## 7.3 GitOps Operations

Argo CD manages application deployment reconciliation.

The on-premises implementation separates management and workload responsibilities where required.

For example, the Argo CD management interface is hosted on `stag-eks-baremetal3`, while workloads can be deployed to `stag-eks-baremetal4`.

This separation supports centralized deployment management across the on-premises environment.

---

# 8. Operational Excellence

## 8.1 Operational Monitoring

Operational monitoring provides continuous visibility into application and infrastructure health.

The objective is to identify issues before they become prolonged service disruptions.

## 8.2 Incident Investigation

When an alert occurs:

1. Identify the affected service or Kubernetes workload.
2. Review Datadog monitor status.
3. Examine relevant metrics and logs.
4. Identify the underlying failure.
5. Apply remediation.
6. Verify recovery.
7. Document findings and preventive actions.

## 8.3 Continuous Improvement

SRE improvements should be based on operational evidence.

Examples include:

- Refining alert thresholds.
- Reducing false-positive alerts.
- Improving performance thresholds.
- Increasing deployment validation coverage.
- Improving recovery automation.
- Reviewing SLO compliance.
- Reducing recurring incidents.

---

# 9. Validation

The SRE implementation should be validated through practical operational tests.

| Area | Validation |
|---|---|
| Application Availability | Datadog Synthetic checks |
| Kubernetes Monitoring | Test unhealthy workload conditions |
| Alerting | Trigger monitor conditions |
| Incident Management | Verify PagerDuty notification |
| Slack Integration | Verify operational notifications |
| Performance | Execute k6 load tests |
| Deployment Reliability | Validate successful deployment |
| Rollback | Simulate failed performance validation |
| GitOps | Verify Argo CD reconciliation |
| SLO | Evaluate availability against the defined objective |

Validation results should be documented with supporting evidence.

---

# 10. Limitations and Future Improvements

The SRE implementation is continuously evolving.

Potential areas for further improvement include:

- Formalizing service-specific SLOs.
- Implementing error-budget-based deployment policies.
- Improving alert correlation and noise reduction.
- Establishing incident postmortem documentation.
- Expanding automated recovery procedures.
- Improving capacity planning and resource forecasting.
- Measuring reliability trends over longer periods.
- Standardizing operational runbooks across environments.

Implementation status should be updated as each capability is validated.

---

# Repository Structure

The repository is organized into the following documentation areas:

| Directory | Purpose |
|---|---|
| `01-architecture/` | Application and on-premises architecture |
| `02-fundamentals/` | SLI, SLO, and error-budget concepts |
| `03-observability/` | Datadog, dashboards, and synthetic monitoring |
| `04-alerting/` | Datadog monitors, PagerDuty, and Slack notifications |
| `04-performance/` | k6 and performance validation |
| `05-reliability/` | Kubernetes, GitOps, and deployment recovery |
| `06-operations/` | Incident management, runbooks, and postmortems |
| `07-validation/` | Reliability testing and validation |
| `diagrams/` | SRE architecture and reliability diagrams |

Complete repository layout:

```text
crytera-sre/
├── 01-architecture/
│   ├── mailcampdev.md
│   ├── On-Premises.md
│   └── README.md
│
├── 02-fundamentals/
│   ├── error-budget.md
│   ├── README.md
│   └── sli-slo.md
│
├── 03-observability/
│   ├── dashboards.md
│   ├── datadog.md
│   ├── README.md
│   └── synthetics.md
│
├── 04-alerting/
│   ├── datadog-monitors.md
│   ├── pagerduty.md
│   ├── README.md
│   └── slack.md
│
├── 04-performance/
│   ├── k6.md
│   ├── performance-validation.md
│   └── README.md
│
├── 05-reliability/
│   ├── deployment-rollback.md
│   ├── gitops.md
│   ├── kubernetes.md
│   └── README.md
│
├── 06-operations/
│   ├── incident-management.md
│   ├── postmortems.md
│   ├── README.md
│   └── runbooks.md
│
├── 07-validation/
│   ├── README.md
│   └── reliability-testing.md
│
├── diagrams/
│   ├── kubernetes-overview.png
│   ├── mailcampdev-application-reliability-architecture.png
│   ├── mailcampdev-k6-loadtest.png
│   ├── mailcampdev-performance.png
│   ├── mailcampdev-reliability.png
│   ├── mailcampdev-rollback.png
│   ├── On-Premises-Reliability-Architecture.png
│   ├── pagerduty-incident.png
│   ├── pagerduty-notification.png
│   ├── slack-notification.png
│   ├── slo-detail-example.png
│   ├── slo-example.png
│   ├── sre-architecture.png
│   └── synthetics-uptime.png
│
└── README.md
```

---

## Engineering Philosophy

The goal of SRE is not simply to monitor systems or configure alerts.

It is to build reliable services through measurable objectives, automation, operational visibility, and continuous improvement.

**Reliability should be measurable, failures should be detectable, recovery should be repeatable, and operational improvements should be evidence-driven.**
