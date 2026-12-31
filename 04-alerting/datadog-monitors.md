# Datadog Monitors

Datadog monitors continuously evaluate metrics and telemetry to detect conditions that may affect application availability, infrastructure health, or deployment reliability.

This document describes the monitor strategy for the Crytera SRE environment, including Kubernetes workload monitoring, ArgoCD synchronization, alert evaluation, and notification routing.

## Objectives

- Detect unhealthy Kubernetes workloads.
- Identify deployment and GitOps synchronization problems.
- Notify the responsible engineering teams when actionable conditions occur.
- Reduce false positives through suitable evaluation windows and thresholds.
- Provide visibility into monitor state and recovery.

## Monitoring Architecture

Datadog collects metrics from Kubernetes, applications, and integrated services. Monitors evaluate these metrics against defined conditions and trigger notifications when the configured thresholds are met.

```mermaid
flowchart TD
    A[Kubernetes and Applications] --> B[Datadog Agent and Integrations]
    B --> C[Datadog Metrics]
    C --> D[Datadog Monitor Evaluation]
    D --> E{Threshold Breached?}
    E -->|Yes| F[Alert Triggered]
    E -->|No| G[Monitor OK]
    F --> H[Notification Rules]
    H --> I[Slack]
    H --> J[PagerDuty]
    I --> K[Engineering Investigation]
    J --> K
```

## Kubernetes Monitors

Kubernetes workload monitoring helps identify conditions that can prevent applications from starting, remaining healthy, or serving traffic.

### Pending Pods

A pod in the Pending phase has not yet been scheduled or has not completed the steps required to start running.

Possible causes include:

- Insufficient CPU or memory resources.
- Node scheduling constraints.
- Persistent volume provisioning issues.
- Node availability problems.
- Unsatisfied pod affinity or anti-affinity rules.

Example Datadog query:

```text
avg(last_10m):default_zero(max:kubernetes_state.pod.status_phase{pod_phase:pending} by {kube_cluster_name,kube_namespace,pod_name}) >= 1
```

The example evaluates Pending pod state over a 10-minute window.

The intended threshold is at least one matching Pending pod. The query should be validated against the metrics and tags available in the Datadog account before deployment.

### CrashLoopBackOff

CrashLoopBackOff indicates that a container repeatedly exits and Kubernetes is attempting to restart it.

Possible causes include:

- Application startup failures.
- Invalid application configuration.
- Missing environment variables or secrets.
- Dependency connection failures.
- Application runtime errors.

Example metric filter:

```text
kubernetes_state.container.status_report.count.waiting{reason:crashloopbackoff}
```

A monitor can group the metric by cluster, namespace, and pod to identify the affected workload.

### ImagePullBackOff

ImagePullBackOff indicates that Kubernetes cannot successfully retrieve a container image.

Possible causes include:

- Incorrect image repository or tag.
- Registry authentication failures.
- Missing image manifests.
- Registry connectivity problems.
- Image pull permission issues.

Example metric filter:

```text
kubernetes_state.container.status_report.count.waiting{reason:imagepullbackoff}
```

The intended evaluation window for this condition is 10 minutes to avoid alerting on short-lived image-pull delays.

### OOMKilled

OOMKilled indicates that a container was terminated because it exceeded its available memory limit.

Possible causes include:

- Application memory leaks.
- Insufficient container memory limits.
- Unexpected traffic increases.
- Memory-intensive application operations.

Container memory usage and Kubernetes termination information should be considered together when investigating this condition.

A monitor should distinguish a single historical restart from a recurring or sustained memory problem.

## ArgoCD Monitor

ArgoCD monitors help identify applications that are not synchronized with their desired GitOps state.

The intended monitoring coverage includes applications whose synchronization status is not `Synced`.

Example query:

```text
min(last_10m):default_zero(sum:argocd.app_controller.app.info{!sync_status:synced} by {name}) >= 1
```

This query is an illustrative starting point. Validate the metric name, tag availability, and query behavior against the installed ArgoCD Datadog integration.

Potential causes of synchronization problems include:

- Git repository changes that cannot be applied.
- Invalid Helm values or Kubernetes manifests.
- Resource conflicts.
- Insufficient Kubernetes permissions.
- Unavailable dependencies or destination clusters.

An out-of-sync application is not necessarily an application outage. The alert should prompt investigation of the desired and live states, rather than automatically being treated as a confirmed service failure.

## Monitor Configuration Strategy

The following table summarizes the intended monitoring coverage and evaluation approach.

| Monitor | Detection condition | Evaluation approach |
|---|---|---|
| Kubernetes Pending | One or more pods remain Pending | 10-minute window; threshold 1 |
| CrashLoopBackOff | Container repeatedly enters CrashLoopBackOff | Evaluate waiting-state metrics |
| ImagePullBackOff | Container enters ImagePullBackOff | 10-minute evaluation window |
| OOMKilled | Container termination due to memory exhaustion | Evaluate termination and restart behavior |
| ArgoCD synchronization | Application is not Synced | 10-minute evaluation window |

These are documentation-level examples and intended settings. Confirm the deployed Terraform monitor definitions before treating every entry as an active production monitor.

## Alert Priority and Tags

Datadog monitor priority and tags provide context for notification routing and ownership.

Examples used in the current configuration work:

```text
priority:p3
integration:kubernetes
integration:argocd
```

Team ownership may include:

```text
team:devops-sre
team:product-engineering
```

Use consistent tags across related monitors to support filtering, reporting, and notification rules.

The priority should reflect operational impact. A monitor priority is not itself a complete incident-severity policy.

## Notification Routing

Datadog notification rules route monitor notifications to the relevant destinations.

The current alerting setup includes:

- Slack channel: `slack-sre-alerts`
- PagerDuty service: `DevOps_SRE_Crytera_Production_Uptime`
- PagerDuty team: `EP-DevOps-SRE`

The intended routing is to notify the responsible engineering team through Slack and use PagerDuty for incidents requiring on-call attention.

Actual routing depends on the configured notification rules, monitor messages, and integration settings.

See:

- [PagerDuty Integration](pagerduty.md)
- [Slack Integration](slack.md)

## Monitor Lifecycle

A monitor typically transitions through the following states:

| State | Meaning |
|---|---|
| OK | The monitored condition is healthy. |
| Alert | The configured alert condition has been met. |
| Warn | A warning threshold has been reached, if configured. |
| No Data | Datadog is not receiving sufficient data to evaluate the monitor, depending on its configuration. |
| Recovered | The condition that triggered the alert has returned to a healthy state. |

Monitor behavior depends on its evaluation settings, missing-data policy, and recovery thresholds.

For example, the configuration work has used settings such as:

```hcl
draft_status       = "published"
new_group_delay    = 60
on_missing_data    = "default"
require_full_window = false
```

These values are configuration examples from the monitor setup work, not universal defaults for every monitor. Apply settings according to the metric type and the consequences of missing data.

## Terraform Management

Datadog monitors and notification configuration should be managed through Terraform wherever practical.

Benefits include:

- Version-controlled monitor definitions.
- Reviewable changes through Git.
- Repeatable configuration across environments.
- Reduced manual configuration drift.
- Consistent monitor tags and ownership.

A typical workflow is:

1. Define or update the monitor in Terraform.
2. Review the monitor query, threshold, tags, and notification message.
3. Run Terraform validation and plan.
4. Review the proposed changes.
5. Apply the configuration.
6. Verify the monitor in Datadog.
7. Test the alert and recovery behavior where practical.

Avoid making undocumented manual changes to Terraform-managed monitors.

## Alert Validation

Monitor validation should cover both triggering and recovery behavior.

Recommended validation steps:

1. Confirm that the underlying metric is being reported.
2. Verify that the monitor query returns the expected series.
3. Check the evaluation window and threshold.
4. Trigger a controlled test condition where safe.
5. Confirm that the monitor enters the expected alert state.
6. Confirm that the notification reaches the intended Slack or PagerDuty destination.
7. Restore the test workload or condition.
8. Confirm that the monitor recovers and sends the expected recovery notification.

Do not create disruptive tests on production workloads without an approved test plan.

## Operational Considerations

### Avoid alert fatigue

Alert only on conditions that require investigation or action. Review recurring alerts and adjust thresholds or evaluation windows when they produce excessive noise.

### Investigate missing data

A monitor showing No Data may indicate an instrumentation or integration problem rather than a healthy service. Configure missing-data behavior deliberately.

### Monitor the impact, not just the symptom

A Pending pod or ArgoCD out-of-sync state is a useful operational signal, but neither necessarily proves customer impact. Correlate infrastructure alerts with application availability and performance signals.

### Review alert ownership

Ensure each monitor has a responsible team and a notification destination. Update ownership when services or operational responsibilities change.

## Related Documentation

- [Alerting Overview](README.md)
- [Datadog Observability](../observability/datadog.md)
- [SLI and SLO](../fundamentals/sli-slo.md)
- [Error Budget](../fundamentals/error-budget.md)
- [PagerDuty](pagerduty.md)
- [Slack](slack.md)
- [Incident Management](../operations/incident-management.md)
