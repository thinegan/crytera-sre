# Alerting

![Alerting](../diagrams/alert-monitor-list.png)

This directory documents the alerting strategy used across the Crytera SRE environment.

The objective is to detect service degradation, infrastructure failures, and deployment issues early, then notify the appropriate engineering team through the configured notification channels.

## Objectives

- Detect application and infrastructure failures.
- Identify Kubernetes workload problems before they cause prolonged service disruption.
- Monitor GitOps synchronization and deployment health.
- Route actionable alerts to the responsible teams.
- Reduce alert noise through appropriate thresholds, evaluation windows, and recovery conditions.
- Support incident response through clear ownership and escalation paths.

## Alerting Architecture

The alerting workflow follows this general process:

1. Applications and infrastructure generate metrics and telemetry.
2. Datadog collects and evaluates the relevant signals.
3. Datadog monitors detect conditions that exceed configured thresholds.
4. Notification rules route alerts to the appropriate destination.
5. Slack and PagerDuty provide notification and incident-response workflows.
6. Engineers investigate, mitigate, and resolve the underlying issue.

```mermaid
flowchart TD
    A[Applications and Infrastructure] --> B[Datadog Metrics and Telemetry]
    B --> C[Datadog Monitors]
    C --> D{Alert Condition}
    D -->|Triggered| E[Datadog Notification Rules]
    D -->|Recovered| F[Monitor Recovery]
    E --> G[Slack]
    E --> H[PagerDuty]
    G --> I[Engineering Response]
    H --> I
    I --> J[Investigation and Remediation]
    J --> F
```

## Documentation

| Document | Description |
|---|---|
| [Datadog Monitors](datadog-monitors.md) | Monitor strategy, monitored conditions, query examples, and alert configuration. |
| [PagerDuty](pagerduty.md) | Incident escalation, on-call notification, and incident response integration. |
| [Slack](slack.md) | Slack notification integration and alert delivery. |

## Monitoring Coverage

The alerting strategy covers the following areas:

| Area | Signals and conditions |
|---|---|
| Kubernetes | Pending pods, CrashLoopBackOff, ImagePullBackOff, and container failures. |
| GitOps | ArgoCD application synchronization status. |
| Application availability | Synthetic monitoring and service availability. |
| Application performance | Latency, request failures, and service health. |
| Infrastructure | Infrastructure and platform resource conditions. |

The exact monitors and thresholds should be maintained in the corresponding Datadog configuration and reviewed as the environment evolves.

## Severity and Ownership

Alerts should be assigned an appropriate priority based on their impact and urgency.

The current alerting work uses Datadog priority tags and team ownership to help route notifications.

Examples include:

- `priority:p3`
- `integration:kubernetes`
- `integration:argocd`

Relevant engineering teams include:

- DevOps-SRE
- Product-Engineering
- Data-Team

Alert routing should follow service ownership and operational responsibility rather than sending every notification to every team.

## Alerting Principles

### Actionable alerts

An alert should indicate a condition that requires investigation or action. Avoid creating alerts for metrics that have no operational response.

### Meaningful thresholds

Thresholds should reflect actual service requirements and operational experience. Avoid overly sensitive thresholds that generate unnecessary notifications.

### Evaluation windows

Use an evaluation window appropriate to the condition. A transient metric fluctuation should not automatically become an incident.

### Recovery notifications

Monitors should clearly report when the triggering condition has recovered. Recovery notifications help engineers understand whether an incident is still active.

### Ownership and routing

Every important alert should have a clear owner and an appropriate notification destination.

## Related Documentation

- [SRE Fundamentals](../fundamentals/README.md)
- [Observability](../observability/README.md)
- [Reliability](../reliability/README.md)
- [Operations](../operations/README.md)
