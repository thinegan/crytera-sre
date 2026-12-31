# Operations

This directory documents operational procedures and incident-management practices used across the Crytera SRE environment.

The objective is to provide a consistent approach to detecting, investigating, mitigating, and learning from operational incidents.

## Objectives

- Establish a consistent incident-response process.
- Define incident ownership and communication responsibilities.
- Provide repeatable troubleshooting procedures.
- Reduce incident resolution time.
- Document operational knowledge through runbooks.
- Improve system reliability through postmortems and corrective actions.

## Operational Architecture

The operational workflow connects monitoring, alerting, incident response, troubleshooting, and recovery.

```mermaid id="a9k5vx"
flowchart TD
    A[Applications and Infrastructure] --> B[Datadog Monitoring]
    B --> C[Datadog Monitors]
    C --> D{Incident Detected?}
    D -->|Yes| E[PagerDuty Notification]
    D -->|Informational| F[Slack Notification]
    E --> G[Incident Acknowledgement]
    F --> H[Team Coordination]
    G --> I[Investigation]
    H --> I
    I --> J[Runbook Procedures]
    J --> K[Mitigation and Recovery]
    K --> L[Service Validation]
    L --> M[Incident Resolution]
    M --> N[Postmortem]
    N --> O[Reliability Improvements]
```

## Documentation

| Document | Description |
|---|---|
| [Incident Management](incident-management.md) | Incident lifecycle, severity, ownership, communication, and response procedures. |
| [Runbooks](runbooks.md) | Standard troubleshooting and recovery procedures for common operational failures. |
| [Postmortems](postmortems.md) | Blameless incident reviews, root-cause analysis, and corrective actions. |

## Operational Tooling

| Tool | Responsibility |
|---|---|
| Datadog | Metrics, logs, APM, synthetic monitoring, and alert detection. |
| PagerDuty | Incident notification, acknowledgement, and escalation. |
| Slack | Team communication and incident coordination. |
| Kubernetes | Workload and infrastructure troubleshooting. |
| ArgoCD | GitOps application health and synchronization. |
| Codefresh | CI/CD execution, deployment validation, and rollback workflows. |
| Terraform | Infrastructure and platform configuration management. |
| k6 | Performance and load-test validation. |

## Incident Management Principles

### Detect early

Use monitoring and alerting to identify reliability issues before they cause prolonged service disruption.

### Establish ownership

Every active incident should have a clearly identified incident owner or responder.

### Prioritize service restoration

Focus first on reducing customer and operational impact. Detailed root-cause investigation can continue after service recovery.

### Communicate clearly

Keep relevant stakeholders informed about impact, mitigation progress, and recovery status.

### Follow documented procedures

Use runbooks to ensure troubleshooting and recovery actions are consistent and repeatable.

### Learn from incidents

Document significant incidents and identify improvements that reduce the likelihood or impact of recurrence.

## Operational Lifecycle

1. Detection and alerting.
2. Incident acknowledgement.
3. Impact assessment.
4. Investigation and diagnosis.
5. Mitigation and recovery.
6. Service validation.
7. Incident resolution.
8. Post-incident review where appropriate.

## Related Documentation

- [Alerting](../alerting/README.md)
- [Observability](../observability/README.md)
- [Reliability](../reliability/README.md)
- [Performance Engineering](../performance/README.md)
- [SLI and SLO](../fundamentals/sli-slo.md)
- [Error Budget](../fundamentals/error-budget.md)
