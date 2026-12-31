# Observability

## Overview

Observability provides visibility into the health, performance, and behavior of applications and infrastructure.

This section documents the observability implementation used across the MailCampdev application and on-premises Kubernetes environments.

The primary observability platform is **Datadog**, which provides metrics collection, log monitoring, dashboards, synthetic monitoring, and alerting.

The objective is to detect service degradation, identify infrastructure issues, understand application behavior, and provide actionable information for incident response.

## Observability Architecture

The implementation collects operational signals from application workloads, Kubernetes clusters, and external availability checks.

```mermaid
flowchart TB
    subgraph Sources["Observability Sources"]
        APP[MailCampdev Application]
        K8S[Kubernetes Clusters]
        ARGO[ArgoCD]
        AWS[AWS Services]
        SYN[Synthetic Tests]
    end

    subgraph Platform["Datadog"]
        METRICS[Metrics]
        LOGS[Logs]
        DASH[Dashboards]
        MON[Monitors]
        SLO[SLO Reporting]
    end

    APP --> METRICS
    APP --> LOGS
    K8S --> METRICS
    K8S --> LOGS
    ARGO --> METRICS
    AWS --> METRICS
    SYN --> MON

    METRICS --> DASH
    LOGS --> DASH
    METRICS --> MON
    MON --> SLO
```

## Observability Components

| Component | Technology | Purpose |
|---|---|---|
| Observability Platform | Datadog | Centralized monitoring and operational visibility |
| Infrastructure Monitoring | Datadog Agent and Kubernetes integration | Monitor cluster, node, pod, and container health |
| Application Monitoring | Datadog APM and application telemetry | Understand application performance and behavior |
| Log Management | Datadog Logs | Search and analyze application and infrastructure logs |
| Dashboards | Datadog Dashboards | Visualize service and infrastructure health |
| Synthetic Monitoring | Datadog Synthetics | Validate external application availability |
| Alerting | Datadog Monitors | Detect operational conditions and service degradation |
| Configuration Management | Terraform | Manage Datadog resources as code |

## Documentation

### 1. Datadog

[datadog.md](./datadog.md)

Documents the Datadog observability implementation, including:

- Datadog architecture and integrations.
- Kubernetes infrastructure monitoring.
- Application metrics and monitoring.
- Log collection and analysis.
- APM and performance visibility.
- Terraform-managed Datadog configuration.
- Monitoring tags and service organization.
- Observability practices and operational considerations.

### 2. Dashboards

[dashboards.md](./dashboards.md)

Documents dashboard organization and visualization of:

- Application availability and performance.
- Kubernetes cluster and workload health.
- HTTP request performance and error rates.
- Infrastructure resource utilization.
- SLO and error-budget reporting.

### 3. Synthetic Monitoring

[synthetics.md](./synthetics.md)

Documents external availability monitoring, including:

- Website and application endpoint checks.
- Synthetic test configuration.
- Availability validation.
- Failure detection and notifications.
- Synthetic monitoring results.

## Observability Objectives

| Objective | Approach |
|---|---|
| Infrastructure Visibility | Monitor Kubernetes clusters, nodes, pods, and containers |
| Application Visibility | Collect application performance and health metrics |
| Log Analysis | Centralize and analyze operational logs |
| Availability Monitoring | Validate external endpoints using synthetic tests |
| Performance Monitoring | Track request latency and application performance |
| Failure Detection | Identify abnormal infrastructure and application conditions |
| Reliability Measurement | Use service-level indicators and objectives |
| Operational Response | Integrate monitoring with incident notification workflows |

## Related Documentation

- [SRE Architecture](../architecture/README.md)
- [MailCampdev Architecture](../architecture/mailcampdev.md)
- [On-Premises Architecture](../architecture/On-Premises.md)
- [SRE Fundamentals](../fundamentals/README.md)
- [SLI and SLO](../fundamentals/sli-slo.md)
- [Error Budget](../fundamentals/error-budget.md)
- [Alerting](../alerting/README.md)
- [Performance Engineering](../performance/README.md)
