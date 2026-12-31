# PagerDuty Integration

![PagerDuty Integration](../diagrams/pagerduty-notification.png)

PagerDuty provides incident notification and escalation capabilities for the Crytera SRE environment.

It receives alerts from monitoring integrations such as Datadog and helps ensure that operational issues reach the responsible engineering team.

## Objectives

- Notify the responsible on-call team when actionable incidents occur.
- Provide a centralized incident-management workflow.
- Support acknowledgement and escalation.
- Track incident status and resolution.
- Reduce the risk of operational alerts being overlooked.

## Integration Architecture

The intended notification workflow connects Datadog monitors to PagerDuty through the Datadog integration.

```mermaid
flowchart TD
    A[Application and Infrastructure Metrics] --> B[Datadog]
    B --> C[Datadog Monitors]
    C --> D[Notification Rules]
    D --> E[PagerDuty Integration]
    E --> F[DevOps-SRE Escalation Policy]
    F --> G[On-Call Engineer]
    G --> H[Acknowledge Incident]
    H --> I[Investigate and Remediate]
    I --> J[Resolve Incident]
```

## PagerDuty Organization

The PagerDuty environment is configured with an organization-level email domain restriction.

The allowed organization domain is:

```text
crytera.com
```

This helps restrict access to approved organizational email identities.

## Teams

The PagerDuty organization includes the following teams:

| Team | Responsibility |
|---|---|
| DevOps-SRE | Platform infrastructure, Kubernetes, availability, and operational reliability. |
| Data-Team | Data platform and related operational responsibilities. |
| Product-Team | Product application and service responsibilities. |

The DevOps-SRE team is the primary owner for platform reliability incidents.

## Escalation Policy

The dedicated escalation policy is:

```text
EP-DevOps-SRE
```

It is intended to route production uptime and infrastructure incidents to the DevOps-SRE on-call team.

The escalation policy should define the responsible responders and any subsequent escalation steps if an incident is not acknowledged.

The exact responder sequence should be maintained in PagerDuty and reviewed as team responsibilities change.

## PagerDuty Service

The production uptime service is identified by the Terraform service name:

```text
DevOps_SRE_Crytera_Production_Uptime
```

The service is intended to receive availability-related alerts from Datadog.

### Service Configuration

| Setting | Configuration |
|---|---|
| Service | `DevOps_SRE_Crytera_Production_Uptime` |
| Escalation policy | `EP-DevOps-SRE` |
| Acknowledgement timeout | 3600 seconds (1 hour) |
| Auto-resolution timeout | 14400 seconds (4 hours) |
| Urgency | High |
| Signal Intelligence | Disabled during the initial manual setup |

These values describe the service configuration established during the setup work. Review the live PagerDuty service before changing operational policies.

### Acknowledgement Timeout

The acknowledgement timeout is configured for one hour.

This determines the configured interval before PagerDuty proceeds with its acknowledgement/escalation behavior for an unacknowledged incident, subject to the escalation policy and service settings.

### Auto-Resolution

The auto-resolution timeout is configured for four hours.

Auto-resolution should be used carefully. An incident should not be considered resolved solely because a timer expires if the underlying service problem remains active.

Where possible, use monitoring recovery events to drive incident resolution.

## Datadog Integration

Datadog is the monitoring source for the PagerDuty integration.

The general workflow is:

1. Datadog evaluates a monitor.
2. The monitor enters an alert state.
3. The notification configuration routes the event to PagerDuty.
4. PagerDuty creates or updates the corresponding incident.
5. The DevOps-SRE team receives the notification.
6. An engineer acknowledges and investigates the incident.
7. The issue is mitigated and resolved.

Only monitors configured to notify the PagerDuty integration should create PagerDuty incidents. Not every Datadog warning or informational alert needs to become an incident.

## Incident Response Lifecycle

| Stage | Action |
|---|---|
| Detection | Datadog identifies a monitored failure condition. |
| Notification | PagerDuty receives the alert. |
| Acknowledgement | An assigned responder acknowledges the incident. |
| Investigation | The responder identifies the cause and impact. |
| Mitigation | Actions are taken to restore service. |
| Resolution | The incident is resolved after service recovery. |
| Review | Significant incidents are documented and reviewed. |

## Operational Recommendations

### Verify escalation coverage

Ensure that the escalation policy has active responders and that notification methods are configured correctly.

### Test incident delivery

Periodically test the Datadog-to-PagerDuty integration to confirm that incidents are created and delivered to the intended team.

### Review auto-resolution behavior

Ensure that automatic resolution does not hide incidents that remain unresolved in the underlying environment.

### Keep service ownership current

Review team assignments, escalation policies, and service ownership when the platform or team structure changes.

### Document significant incidents

Use postmortems for significant reliability incidents to identify contributing factors and prevent recurrence.

## Related Documentation

- [Alerting Overview](README.md)
- [Datadog Monitors](datadog-monitors.md)
- [Slack Integration](slack.md)
- [Incident Management](../operations/incident-management.md)
- [Runbooks](../operations/runbooks.md)
- [Postmortems](../operations/postmortems.md)
