# Datadog Dashboards

## Overview

Datadog Dashboards provide a centralized view of application performance, infrastructure health, and service reliability.

Dashboards help engineers understand system behavior, identify abnormal trends, investigate incidents, and evaluate the impact of deployments.

This document describes the dashboard organization and recommended monitoring views for the MailCampdev application and on-premises Kubernetes environments.

## Dashboard Objectives

The dashboards should provide visibility into:

- Application availability and performance.
- HTTP request volume and failure rates.
- Application response latency.
- Kubernetes cluster and workload health.
- Container resource utilization.
- ArgoCD application synchronization.
- Synthetic availability results.
- SLO and error-budget consumption.

## Dashboard Architecture

```mermaid
flowchart TB
    APP[MailCampdev]
    K8S[Kubernetes Clusters]
    ARGO[ArgoCD]
    SYN[Datadog Synthetics]
    DD[Datadog Metrics and Logs]

    APP --> DD
    K8S --> DD
    ARGO --> DD
    SYN --> DD

    DD --> APPD[Application Dashboard]
    DD --> K8SD[Kubernetes Dashboard]
    DD --> GITD[GitOps Dashboard]
    DD --> RELD[Reliability Dashboard]
```

## Recommended Dashboard Organization

### 1. Application Reliability Dashboard

**Purpose:** Monitor the user-facing health and performance of MailCampdev.

| Widget | Metric or Measurement | Purpose |
|---|---|---|
| Request Volume | HTTP requests over time | Understand traffic patterns |
| Request Success Rate | Successful requests / total eligible requests | Measure application availability |
| HTTP Error Rate | Failed requests / total eligible requests | Detect application failures |
| Request Latency | Average and percentile latency | Understand response performance |
| p95 Latency | 95th percentile request duration | Detect elevated response times |
| p99 Latency | 99th percentile request duration | Identify slow-tail behavior |
| Application Errors | Application error logs | Investigate failures |
| Synthetic Availability | Synthetic test results | Verify external accessibility |

### 2. Kubernetes Infrastructure Dashboard

**Purpose:** Monitor the health and resource utilization of the Kubernetes environments.

The dashboard should support filtering by cluster, namespace, workload, and node.

| Widget | Measurement | Purpose |
|---|---|---|
| Cluster Overview | Cluster and node health | High-level infrastructure status |
| Node CPU | CPU utilization | Detect CPU pressure |
| Node Memory | Memory utilization | Detect memory pressure |
| Pod Status | Running, Pending, Failed | Understand workload availability |
| Container Restarts | Restart count | Detect unstable workloads |
| Pending Pods | Pending pod count | Identify scheduling issues |
| CrashLoopBackOff | Waiting container count | Detect repeated container failures |
| ImagePullBackOff | Waiting container count | Identify image retrieval problems |
| OOMKilled | Container termination events | Identify memory-related failures |

### 3. GitOps and Deployment Dashboard

**Purpose:** Monitor application deployment and synchronization health.

| Widget | Measurement | Purpose |
|---|---|---|
| ArgoCD Application Status | Application health status | Understand application health |
| Sync Status | Synced / OutOfSync | Detect configuration drift |
| Deployment Activity | Deployment events | Review release activity |
| Workload Availability | Available replicas | Verify workload readiness |
| Rollback Activity | Rollback pipeline events | Track deployment recovery |

### 4. SRE Reliability Dashboard

**Purpose:** Provide a consolidated view of service reliability.

| Widget | Measurement | Purpose |
|---|---|---|
| Availability SLI | Successful requests / total requests | Measure service availability |
| Availability SLO | Configured SLO target | Evaluate reliability against target |
| Error Budget Remaining | Remaining error budget | Understand reliability capacity |
| Error Budget Consumption | Consumed budget percentage | Track reliability degradation |
| Synthetic Availability | Successful synthetic executions | Monitor external availability |
| Open Alerts | Active monitor alerts | Understand current operational issues |

SLO and error-budget widgets should only be presented as live measurements after the corresponding Datadog SLOs have been configured and validated.

## Dashboard Filtering and Tags

Consistent tags allow dashboards to be filtered across environments and services.

Recommended tags include:

| Tag | Example |
|---|---|
| Environment | `env:staging` |
| Team | `team:devops-sre` |
| Application | `service:mailcampdev` |
| Cluster | `kube_cluster_name:stag-eks-baremetal3` |
| Integration | `integration:kubernetes` |
| Integration | `integration:argocd` |

Use the actual tag keys emitted by each integration when configuring dashboard filters.

## Dashboard Design Principles

1. Prioritize user-facing availability and performance.
2. Display critical service indicators prominently.
3. Group widgets by application, infrastructure, and reliability concerns.
4. Use consistent environment and team filters.
5. Include time-series visualizations to identify trends.
6. Provide enough context to investigate failures.
7. Avoid unnecessary widgets and duplicated metrics.
8. Ensure dashboard metrics correspond to validated telemetry sources.

## Operational Usage

Dashboards support several operational activities:

- Reviewing application health before and after deployments.
- Investigating performance degradation.
- Identifying Kubernetes resource constraints.
- Reviewing pod restart and scheduling issues.
- Monitoring synthetic availability.
- Evaluating SLO and error-budget trends.
- Supporting incident investigation and postmortem analysis.

Dashboards provide visibility but do not replace actionable monitors. Critical conditions should have appropriate alerting policies.

## Related Documentation

- [Observability Overview](./README.md)
- [Datadog](./datadog.md)
- [Synthetic Monitoring](./synthetics.md)
- [SLI and SLO](../fundamentals/sli-slo.md)
- [Error Budget](../fundamentals/error-budget.md)
- [Datadog Monitors](../alerting/datadog-monitors.md)
