# Postmortems

Postmortems are structured reviews conducted after significant operational incidents to understand what happened, identify contributing factors, and define improvements that reduce the likelihood or impact of future incidents.

The Crytera SRE approach uses blameless postmortems to improve system reliability and operational practices.

## Objectives

- Understand the events that caused an incident.
- Identify technical and operational contributing factors.
- Evaluate incident detection and response effectiveness.
- Document the impact and recovery process.
- Define corrective and preventive actions.
- Improve reliability through continuous learning.

## Postmortem Principles

### Blameless culture

Postmortems focus on systems, processes, tooling, and conditions rather than assigning personal blame.

Engineers should be able to report mistakes and operational difficulties openly.

### Evidence-based analysis

Use timestamps, logs, metrics, deployment history, and incident records to reconstruct what happened.

### Focus on contributing factors

Complex incidents often involve multiple contributing conditions rather than one isolated failure.

### Actionable improvements

Every postmortem should identify concrete actions with owners and expected outcomes.

### Continuous improvement

Postmortems should lead to improvements in monitoring, alerting, deployment safety, architecture, and operational procedures.

## When to Conduct a Postmortem

A postmortem is recommended for:

- Major production outages.
- Significant application availability degradation.
- Repeated Kubernetes workload failures.
- Failed deployments that cause significant service impact.
- Incidents involving data integrity or recovery.
- Security or infrastructure incidents with operational impact.
- Recurring incidents that indicate an unresolved reliability problem.

The decision to conduct a postmortem should be based on impact, risk, and learning opportunities.

## Postmortem Workflow

```mermaid id="m1bn8v"
flowchart TD
    A[Incident Resolved] --> B[Collect Evidence]
    B --> C[Build Incident Timeline]
    C --> D[Analyze Contributing Factors]
    D --> E[Identify Detection and Response Gaps]
    E --> F[Define Corrective Actions]
    F --> G[Assign Owners and Priorities]
    G --> H[Review and Publish]
    H --> I[Track Improvements]
    I --> J[Validate Effectiveness]
```

## Postmortem Template

Use the following template for significant incidents.

### 1. Incident Summary

| Field | Description |
|---|---|
| Incident ID | Unique incident reference. |
| Incident title | Short description of the incident. |
| Severity | SEV1, SEV2, SEV3, or SEV4. |
| Affected service | Application or infrastructure component. |
| Environment | Production, staging, or other environment. |
| Incident date | Date the incident occurred. |
| Duration | Total duration of customer or operational impact. |
| Incident owner | Person coordinating the incident review. |
| Review date | Date of postmortem review. |

### 2. Executive Summary

Describe:

- What happened.
- Which service was affected.
- The impact.
- How the incident was detected.
- How the service was restored.

Keep this section concise and understandable to both technical and non-technical readers.

### 3. Impact Assessment

Document:

- Affected users or services.
- Availability impact.
- Performance degradation.
- Data integrity concerns.
- Operational impact.
- Start and end of customer-facing impact.

Where possible, quantify the impact using monitoring and incident data.

### 4. Incident Timeline

| Time | Event |
|---|---|
| HH:MM | Incident condition began. |
| HH:MM | Monitoring detected the issue. |
| HH:MM | Responder acknowledged the incident. |
| HH:MM | Investigation identified contributing factors. |
| HH:MM | Mitigation was applied. |
| HH:MM | Service recovery was verified. |
| HH:MM | Incident was resolved. |

Use a consistent timezone when recording timestamps.

### 5. Technical Analysis

Document:

- Relevant application and infrastructure components.
- Error messages and logs.
- Datadog metrics and monitor history.
- Kubernetes events and workload status.
- Recent deployment or configuration changes.
- Relevant Git commits and pipeline executions.
- Contributing technical factors.

### 6. Root Cause and Contributing Factors

Explain the underlying technical cause and the conditions that allowed the incident to occur or increase its impact.

Avoid reducing complex incidents to statements such as "human error" without identifying the system and process conditions involved.

### 7. Detection and Response Review

Evaluate:

- Was the incident detected quickly?
- Did the correct monitor trigger?
- Were notifications delivered to the correct team?
- Was the incident acknowledged promptly?
- Were runbooks useful?
- Was the recovery process effective?
- Were there unnecessary delays or communication gaps?

### 8. Corrective Actions

| Action | Priority | Owner | Status |
|---|---|---|---|
| Improve monitoring coverage | High | DevOps-SRE | Open |
| Update the relevant runbook | Medium | Service Owner | Open |
| Add automated validation | Medium | Engineering | Open |

These are example actions. Replace them with incident-specific improvements and assign actual owners and due dates.

### 9. Lessons Learned

Document:

- What worked well.
- What did not work well.
- What could be improved.
- Which assumptions were incorrect.
- Which reliability improvements would have reduced the impact.

### 10. Follow-Up

Track corrective actions until completion.

A postmortem is not complete merely because the document has been published. The identified improvements should be implemented and their effectiveness reviewed.

## Reliability Metrics

Postmortems can provide information for improving operational metrics.

| Metric | Purpose |
|---|---|
| MTTD | Measure how quickly incidents are detected. |
| MTTA | Measure how quickly incidents are acknowledged. |
| MTTR | Measure how quickly service is restored or incidents are resolved. |
| Incident frequency | Identify recurring reliability problems. |
| Repeat incident rate | Measure the effectiveness of corrective actions. |
| Error budget consumption | Understand the impact on the service reliability target. |

See:

- [SLI and SLO](../fundamentals/sli-slo.md)
- [Error Budget](../fundamentals/error-budget.md)

## Postmortem Storage

Postmortems should be stored in a consistent location within the operational documentation or an approved incident-management repository.

Recommended naming convention:

```text
YYYY-MM-DD-incident-short-description.md
```

Example:

```text
2026-12-21-staging-application-performance-degradation.md
```

Avoid including credentials, access tokens, personal information, or sensitive customer data in postmortem documents.

## Related Documentation

- [Operations Overview](README.md)
- [Incident Management](incident-management.md)
- [Runbooks](runbooks.md)
- [Reliability Overview](../reliability/README.md)
- [SLI and SLO](../fundamentals/sli-slo.md)
- [Error Budget](../fundamentals/error-budget.md)
- [Datadog Monitors](../alerting/datadog-monitors.md)
