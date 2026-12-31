# Incident Management

Incident management defines how operational disruptions are detected, acknowledged, investigated, mitigated, and resolved.

The Crytera SRE approach uses Datadog for monitoring and alert detection, PagerDuty for incident notification and escalation, and Slack for team communication.

## Objectives

- Minimize service disruption and customer impact.
- Establish clear incident ownership.
- Standardize incident response.
- Coordinate investigation and mitigation activities.
- Maintain clear incident communication.
- Capture lessons learned and prevent recurrence.

## Incident Management Workflow

```mermaid id="b5h3sq"
flowchart TD
    A[Monitoring Detects Issue] --> B[Alert Triggered]
    B --> C[PagerDuty and Slack Notification]
    C --> D[Incident Acknowledged]
    D --> E[Assess Severity and Impact]
    E --> F[Assign Incident Owner]
    F --> G[Investigate]
    G --> H[Mitigate]
    H --> I[Validate Service Recovery]
    I --> J{Service Recovered?}
    J -->|No| G
    J -->|Yes| K[Resolve Incident]
    K --> L{Postmortem Required?}
    L -->|Yes| M[Incident Review]
    L -->|No| N[Close Incident Records]
    M --> O[Corrective Actions]
```

## Incident Detection

Incidents may be detected through:

- Datadog monitor alerts.
- Datadog synthetic monitoring.
- Application logs and APM.
- Kubernetes workload failures.
- ArgoCD synchronization problems.
- Performance test failures.
- Reports from engineers or users.

Detection should be supported by measurable evidence, such as error rates, response times, pod health, and service availability.

## Incident Severity

Severity should reflect actual service impact, urgency, and scope.

The following is a proposed classification for consistent incident handling.

| Severity | Description | Example |
|---|---|---|
| SEV1 | Critical service disruption with major business or customer impact. | Production service unavailable across the environment. |
| SEV2 | Significant service degradation affecting important functionality or a substantial group of users. | Major application functionality unavailable or persistent elevated error rates. |
| SEV3 | Limited service degradation with a workaround or restricted impact. | A non-critical workload is unhealthy but the main service remains available. |
| SEV4 | Minor operational issue with limited immediate impact. | Non-critical warning or isolated infrastructure issue. |

This classification is an operational recommendation, not a claim that a formal severity policy is already configured in PagerDuty.

## Incident Roles

| Role | Responsibility |
|---|---|
| Incident Commander | Coordinates incident response and prioritizes actions. |
| Technical Responder | Investigates and implements mitigation. |
| Communications Owner | Provides updates to affected stakeholders. |
| Service Owner | Provides application or platform-specific knowledge. |

For smaller incidents, one engineer may perform multiple roles.

For larger incidents, responsibilities should be separated to maintain coordination and reduce confusion.

## Incident Response Procedure

### 1. Acknowledge

Acknowledge the incident through PagerDuty when the alert creates a PagerDuty incident.

Confirm that the alert is understood and that an engineer is investigating.

### 2. Assess impact

Determine:

- Affected service.
- Environment.
- Customer or user impact.
- Start time and duration.
- Number of affected workloads or components.
- Whether the issue is ongoing.

### 3. Assign ownership

Identify the engineer responsible for coordinating the response.

For platform-related incidents, DevOps-SRE is the primary operational team.

Application-specific incidents should involve the relevant service owners.

### 4. Investigate

Use the available observability and operational tools:

| Tool | Investigation purpose |
|---|---|
| Datadog | Review metrics, logs, APM, and monitor state. |
| PagerDuty | Review incident status and acknowledgement history. |
| Slack | Coordinate responders and share updates. |
| Kubernetes | Inspect pods, deployments, events, and nodes. |
| ArgoCD | Inspect application synchronization and health. |
| Codefresh | Review pipeline executions and deployment history. |

### 5. Mitigate

Prioritize restoring service.

Possible mitigation actions include:

- Restarting or replacing unhealthy workloads when appropriate.
- Scaling workloads when capacity is insufficient.
- Restoring application configuration.
- Rolling back a problematic application release.
- Correcting ingress, networking, or dependency problems.
- Disabling a problematic feature when an approved mitigation exists.

Use approved operational procedures and understand the impact before executing changes.

### 6. Validate recovery

Confirm that the affected service has recovered.

Review:

- Application availability.
- HTTP request failure rates.
- Response-time metrics.
- Kubernetes workload health.
- Application logs.
- Synthetic monitoring results.
- Datadog monitor recovery state.

### 7. Resolve

Resolve the PagerDuty incident after confirming that the service is operating within acceptable conditions.

Document the mitigation and any remaining follow-up work.

## Incident Communication

Slack provides a shared communication channel:

```text
slack-sre-alerts
```

PagerDuty provides the incident notification and acknowledgement workflow.

Incident updates should communicate:

- What happened.
- Which service is affected.
- The observed impact.
- What is being investigated.
- What mitigation has been attempted.
- Whether service has recovered.
- Any remaining risks.

Avoid posting secrets, access tokens, credentials, or sensitive customer information in incident channels.

## Incident Records

Significant incidents should retain enough information for later review.

Recommended fields include:

| Field | Description |
|---|---|
| Incident ID | Unique incident reference. |
| Title | Short description. |
| Severity | Incident severity. |
| Service | Affected application or infrastructure component. |
| Environment | Production, staging, or other environment. |
| Start time | When the incident began. |
| Detection time | When it was detected. |
| Acknowledgement time | When a responder accepted the incident. |
| Resolution time | When service was restored. |
| Impact | User and operational impact. |
| Root cause | Confirmed or suspected cause. |
| Mitigation | Actions taken to restore service. |
| Follow-up actions | Improvements identified. |

## Incident Metrics

Incident management can be evaluated using operational metrics.

| Metric | Purpose |
|---|---|
| MTTD | Mean Time to Detect an incident. |
| MTTA | Mean Time to Acknowledge an incident. |
| MTTR | Mean Time to Restore or Resolve service. |
| Incident frequency | Number of incidents over a defined period. |
| Repeat incidents | Number of recurring incidents. |
| Customer impact duration | Duration of customer-facing disruption. |

Define the exact start and end points for each metric before comparing results across reporting periods.

## Post-Incident Review

A postmortem should be considered for significant incidents, recurring failures, and incidents that reveal weaknesses in the reliability strategy.

The objective is to identify contributing factors and improve the system rather than assign individual blame.

See [Postmortems](postmortems.md).

## Related Documentation

- [Operations Overview](README.md)
- [Datadog Monitors](../alerting/datadog-monitors.md)
- [PagerDuty](../alerting/pagerduty.md)
- [Slack](../alerting/slack.md)
- [Runbooks](runbooks.md)
- [Postmortems](postmortems.md)
