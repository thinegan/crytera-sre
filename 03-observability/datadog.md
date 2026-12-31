# Datadog Observability

## Overview

Datadog is the centralized observability platform used to monitor application and infrastructure reliability across the MailCampdev and on-premises environments.

It provides visibility into infrastructure metrics, application performance, logs, synthetic availability, and operational events.

Datadog also serves as the monitoring and alerting foundation for the SRE implementation, helping identify service degradation and infrastructure failures before they cause prolonged service disruption.

## Datadog Architecture

The Datadog implementation integrates multiple monitoring sources.

```mermaid
flowchart TB
    subgraph Sources["Monitoring Sources"]
        APP[MailCampdev]
        K8S[Kubernetes]
        ARGO[ArgoCD]
        AWS[AWS]
        SYN[Datadog Synthetics]
        PIPE[CI/CD and Operational Events]
    end

    subgraph DD["Datadog Platform"]
        AGENT[Datadog Agent]
        METRICS[Metrics]
        LOGS[Logs]
        APM[APM]
        EVENTS[Events]
        DASH[Dashboards]
        MON[Monitors]
    end

    APP --> AGENT
    K8S --> AGENT
    APP --> APM
    APP --> LOGS
    ARGO --> METRICS
    AWS --> METRICS
    SYN --> MON
    PIPE --> EVENTS

    AGENT --> METRICS
    AGENT --> LOGS
    METRICS --> DASH
    LOGS --> DASH
    APM --> DASH
    EVENTS --> DASH
    METRICS --> MON
    LOGS --> MON
    APM --> MON
```

The diagram represents the logical observability architecture. Actual collection paths depend on the configured Datadog integrations, agents, and application instrumentation.

## Environment Coverage

Datadog provides centralized monitoring across the following environments.

| Environment | Monitoring Scope |
|---|---|
| MailCampdev | Application health, request performance, container health, and availability |
| `stag-eks-baremetal3` | Kubernetes infrastructure and platform workloads |
| `stag-eks-baremetal4` | Kubernetes infrastructure and application workloads |
| Codefresh | CI/CD execution and operational telemetry |
| AWS | Configured AWS service and infrastructure metrics |

## Kubernetes Monitoring

Datadog integrates with Kubernetes to provide visibility into cluster and workload health.

The Kubernetes monitoring scope includes:

- Cluster and node health.
- Pod lifecycle and status.
- Container resource utilization.
- CPU and memory consumption.
- Container restart behavior.
- Workload availability.
- Kubernetes events and logs.

### Workload Failure Monitoring

The SRE monitoring implementation focuses on detecting important Kubernetes failure conditions.

| Condition | Description | Reliability Impact |
|---|---|---|
| Pending | Pod cannot be scheduled or become operational | Workload availability may be affected |
| CrashLoopBackOff | Container repeatedly crashes and restarts | Application instability |
| ImagePullBackOff | Kubernetes cannot retrieve the required container image | Deployment failure |
| OOMKilled | Container is terminated due to memory constraints | Application interruption |
| ArgoCD OutOfSync | Deployed resources differ from the desired Git configuration | Configuration drift |

These conditions are monitored through Datadog metrics and monitor configurations.

### Example: Pending Pod Monitor

The following query illustrates the Pending pod detection approach:

```text
avg(last_10m):default_zero(max:kubernetes_state.pod.status_phase{pod_phase:pending} by {kube_cluster_name,kube_namespace,pod_name}) >= 1
```

This monitor evaluates Pending pod status over a 10-minute window and groups the result by cluster, namespace, and pod.

### Example: CrashLoopBackOff Monitor

```text
max(last_10m):default_zero(sum:kubernetes_state.container.status_report.count.waiting{reason:crashloopbackoff} by {kube_cluster_name,kube_namespace,pod_name}) >= 1
```

### Example: ImagePullBackOff Monitor

```text
max(last_10m):default_zero(sum:kubernetes_state.container.status_report.count.waiting{reason:imagepullbackoff} by {kube_cluster_name,kube_namespace,pod_name}) >= 1
```

The final monitor thresholds and evaluation windows should match the deployed Terraform configuration.

## ArgoCD Monitoring

ArgoCD provides GitOps-based application deployment management.

Datadog monitors ArgoCD application synchronization status to identify applications that are not synchronized with their desired Git configuration.

Example monitor query:

```text
min(last_10m):default_zero(sum:argocd.app_controller.app.info{!sync_status:synced} by {name}) >= 1
```

This monitor detects applications whose synchronization status is not `synced`.

ArgoCD monitoring helps identify:

- Applications that are OutOfSync.
- Deployment configuration drift.
- Failed or incomplete synchronization.
- Potential deployment issues requiring investigation.

## Application Monitoring

MailCampdev uses Datadog for application-level observability.

The monitoring objectives include:

- HTTP request performance.
- Application response latency.
- Request failure rates.
- PHP-FPM and Nginx health.
- Application resource utilization.
- Redis and database dependency health, where telemetry is available.

### Application Performance Metrics

| Metric | Purpose |
|---|---|
| Request Count | Understand application traffic volume |
| Request Latency | Measure response performance |
| HTTP Error Rate | Identify failed requests |
| p95 Latency | Understand high-percentile response time |
| p99 Latency | Identify slow-tail request behavior |
| CPU Utilization | Identify CPU resource constraints |
| Memory Utilization | Identify memory pressure |

Application metrics should be collected through the appropriate APM instrumentation, integrations, or custom telemetry.

Metric names depend on the actual instrumentation and configured Datadog integrations.

## Datadog APM

Application Performance Monitoring provides visibility into application execution and service dependencies.

For MailCampdev, APM can help investigate:

- Slow PHP application requests.
- Database query latency.
- Redis dependency latency.
- Request failures.
- Service dependency performance.

Datadog APM and profiling are part of the application observability stack. Their coverage depends on the configured tracing and profiling instrumentation.

## Log Management

Datadog Logs provides centralized log collection and analysis.

Relevant log sources include:

- Nginx access and error logs.
- PHP-FPM application logs.
- Kubernetes container logs.
- Infrastructure and platform logs.
- CI/CD operational events where submitted.

Log monitoring helps investigate application errors, deployment failures, and infrastructure issues.

### Log Organization

Logs should use consistent attributes to support filtering and correlation.

Recommended attributes include:

| Attribute | Purpose |
|---|---|
| `service` | Identifies the monitored service |
| `env` | Identifies the environment |
| `hostname` | Identifies the originating host |
| `source` | Identifies the log integration or source |
| `status` | Identifies log severity |
| `team` | Identifies the responsible team |

### Log Ingestion Management

Log ingestion should be monitored to control observability costs and avoid unnecessary data collection.

Recommended practices:

- Exclude noisy logs that do not provide operational value.
- Avoid collecting repetitive debug messages unnecessarily.
- Apply processing rules where appropriate.
- Use consistent service and environment tags.
- Review ingestion volume by service and source.
- Preserve logs needed for incident investigation and operational troubleshooting.

## Synthetic Monitoring

Datadog Synthetic Monitoring provides external availability checks for application endpoints.

Configured monitoring targets include:

- `stag-templatenginx.crytera.com`
- `mailcamp.crytera.com`
- Crytera website endpoints.

Synthetic monitoring can detect:

- DNS resolution failures.
- TLS and certificate problems.
- HTTP availability failures.
- Unexpected response codes.
- Endpoint response-time degradation.

Detailed test configuration and coverage are documented in [synthetics.md](./synthetics.md).

## AWS Monitoring

Datadog integrates with AWS to provide infrastructure and service metrics.

The configured AWS integration includes the Singapore region:

```text
aws:ap-southeast-1
```

AWS monitoring provides an additional observability layer for cloud-hosted resources used by the application and supporting infrastructure.

The actual monitored AWS services depend on the enabled integration permissions and configuration.

## Terraform-Managed Datadog Configuration

Terraform is used to manage Datadog configuration as code.

This supports repeatable configuration, version control, and consistent monitoring setup.

The managed configuration scope includes:

- Datadog monitors.
- Monitor tags and priorities.
- Notification rules.
- Team and service organization.
- Integration configuration where supported by the Terraform implementation.

### Monitoring Configuration Principles

- Keep monitor definitions in version-controlled Terraform configuration.
- Use consistent environment and team tags.
- Apply meaningful alert priorities.
- Group monitor results using relevant infrastructure dimensions.
- Avoid unnecessary duplicate notifications.
- Validate monitor queries before publishing them.

### Tagging Strategy

The monitoring implementation uses tags to organize services and route alerts.

Examples include:

| Tag | Purpose |
|---|---|
| `env:staging` | Identifies the staging environment |
| `team:devops-sre` | Identifies the responsible SRE team |
| `team:product-engineering` | Identifies the product engineering team |
| `integration:kubernetes` | Identifies Kubernetes-related monitoring |
| `integration:argocd` | Identifies ArgoCD-related monitoring |
| `priority:p3` | Identifies the configured monitor priority |

Tags should be applied consistently to support dashboard filtering, monitor management, and notification routing.

## Alerting Integration

Datadog monitors provide the detection layer for operational issues.

Notifications are routed through the configured incident management and communication integrations.

| Integration | Responsibility |
|---|---|
| Datadog Monitors | Detect infrastructure and application conditions |
| PagerDuty | Incident notification and escalation |
| Slack | SRE team notifications and communication |

Detailed configurations are documented in:

- [Datadog Monitors](../alerting/datadog-monitors.md)
- [PagerDuty](../alerting/pagerduty.md)
- [Slack](../alerting/slack.md)

## SLO and Reliability Measurement

Datadog can be used to measure service reliability through Service Level Indicators and Service Level Objectives.

Potential measurements include:

- Application availability.
- HTTP request success rate.
- Request latency.
- Synthetic availability.
- Error-budget consumption.

The SLO definitions and calculation methodology are documented separately:

- [SLI and SLO](../fundamentals/sli-slo.md)
- [Error Budget](../fundamentals/error-budget.md)

An SLO should only be treated as an operational target once its underlying metric, measurement window, and target have been configured and validated.

## Operational Best Practices

The following practices guide the Datadog implementation:

1. Monitor user-facing application availability, not only infrastructure health.
2. Use meaningful metrics and avoid unnecessary telemetry.
3. Standardize service, environment, and team tags.
4. Monitor Kubernetes workload failures and resource pressure.
5. Use dashboards to identify operational trends.
6. Configure actionable monitors with appropriate thresholds and evaluation windows.
7. Route incidents to the responsible team.
8. Review log ingestion and metric usage regularly.
9. Validate monitoring integrations after infrastructure or application changes.
10. Use SLOs and error budgets to guide reliability improvements.

## Related Documentation

- [Observability Overview](./README.md)
- [Dashboards](./dashboards.md)
- [Synthetic Monitoring](./synthetics.md)
- [SRE Architecture](../architecture/README.md)
- [On-Premises Architecture](../architecture/On-Premises.md)
- [MailCampdev Architecture](../architecture/mailcampdev.md)
- [SLI and SLO](../fundamentals/sli-slo.md)
- [Error Budget](../fundamentals/error-budget.md)
- [Datadog Monitors](../alerting/datadog-monitors.md)
- [PagerDuty](../alerting/pagerduty.md)
