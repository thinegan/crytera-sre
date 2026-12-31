# SRE Architecture

This section documents the architecture of the Site Reliability Engineering (SRE) implementation across application delivery and on-premises office infrastructure.

The architecture focuses on building reliable services through automation, observability, performance validation, deployment safety, and incident response.

## Architecture Overview

The SRE implementation covers two environments:

| Environment | Description |
|---|---|
| **MailCampdev** | Application-level reliability, CI/CD automation, performance testing, deployment validation, and automated rollback. |
| **On-Premises Office Infrastructure** | Kubernetes infrastructure, Terraform-managed configuration, GitOps deployments, centralized monitoring, and infrastructure alerting. |

Both environments use automation and centralized observability to detect operational issues, validate changes, and support service recovery.

## Architecture Components

| Component | Technology | Responsibility |
|---|---|---|
| Source Control | Git | Application source code and GitOps configuration |
| CI/CD | Codefresh | Build, test, deploy, and deployment validation |
| Infrastructure as Code | Terraform | Infrastructure and monitoring configuration management |
| Container Orchestration | Kubernetes | Application and infrastructure workload management |
| GitOps | ArgoCD | Kubernetes application deployment synchronization |
| Observability | Datadog | Metrics, dashboards, monitors, and synthetic monitoring |
| Performance Testing | k6 | Load testing and performance validation |
| Incident Management | PagerDuty | Incident notifications and escalation |
| Communication | Slack | Operational alerts and team communication |

## Architecture Documentation

### 1. MailCampdev Application Architecture

[mailcampdev.md](./mailcampdev.md)

Documents the application reliability architecture, including:

- Application deployment workflow.
- Codefresh CI/CD pipeline.
- Container image build and deployment.
- Automated testing and performance validation.
- k6 load testing.
- GitOps deployment management.
- Automated rollback when performance validation fails.
- Datadog application monitoring.

### 2. On-Premises Office Infrastructure Architecture

[On-Premises.md](./On-Premises.md)

Documents the on-premises infrastructure reliability architecture, including:

- Kubernetes cluster topology.
- Terraform-managed infrastructure.
- Codefresh deployment execution.
- ArgoCD GitOps management.
- Datadog Kubernetes monitoring.
- Infrastructure health and alerting.
- PagerDuty incident escalation and Slack notifications.

## Architecture Diagrams

The following diagrams provide visual representations of the SRE implementation.

| Diagram | Description |
|---|---|
| [SRE Architecture](../diagrams/sre-architecture.png) | Overall application and infrastructure reliability architecture |
| [MailCampdev Reliability](../diagrams/mailcampdev-reliability.png) | Application delivery, validation, and recovery workflow |
| [On-Premises Reliability](../diagrams/On-Premises-Reliability-Architecture.png) | On-premises Kubernetes infrastructure, GitOps, and monitoring architecture |

## Reliability Engineering Objectives

The architecture supports the following reliability objectives:

| Objective | Approach |
|---|---|
| Service Availability | Monitor application health and synthetic availability |
| Observability | Collect and analyze operational metrics |
| Failure Detection | Detect application and Kubernetes workload failures |
| Incident Response | Route alerts through PagerDuty and Slack |
| Deployment Safety | Validate deployments through automated tests |
| Recovery | Automate rollback to a previously deployed version |
| Performance | Validate application performance using k6 |
| Infrastructure Consistency | Manage infrastructure and deployment configuration through Terraform and GitOps |

## Related Documentation

- [SRE Fundamentals](../fundamentals/README.md)
- [Observability](../observability/README.md)
- [Alerting](../alerting/README.md)
- [Performance Engineering](../performance/README.md)
- [Reliability Engineering](../reliability/README.md)
- [Operations](../operations/README.md)
- [Reliability Validation](../validation/README.md)