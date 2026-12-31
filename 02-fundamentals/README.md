# SRE Fundamentals

![SRE Fundamentals](../diagrams/slo-example.png)

![SRE Fundamentals](../diagrams/slo-detail-example.png)

## Overview

Site Reliability Engineering (SRE) applies software engineering principles to infrastructure and operations to improve service reliability, availability, and performance.

A key part of SRE is making reliability measurable. Instead of relying only on infrastructure health or subjective assessments, SRE uses service-level indicators, objectives, and error budgets to define and evaluate reliability.

This section documents the fundamental reliability concepts used in this SRE implementation.

## Core SRE Concepts

Three core concepts provide the foundation for measuring and managing service reliability.

| Concept | Description | Purpose |
|---|---|---|
| **Service Level Indicator (SLI)** | A quantitative measurement of a service's reliability or performance. | Measures actual service behavior. |
| **Service Level Objective (SLO)** | A target value or threshold for an SLI over a defined period. | Defines the expected reliability level. |
| **Error Budget** | The acceptable amount of unreliability within an SLO measurement window. | Balances service reliability with delivery velocity. |

### Relationship Between SLI, SLO, and Error Budget

```mermaid
flowchart TB
    SLI[Service Level Indicator]
    SLO[Service Level Objective]
    EB[Error Budget]
    ACTION[Operational Decisions]

    SLI --> SLO
    SLO --> EB
    EB --> ACTION
```

- **SLI:** Measures what users actually experience.
- **SLO:** Defines how reliable the service should be.
- **Error Budget:** Quantifies how much unreliability is acceptable before the SLO is breached.
- **Operational Decisions:** Uses error-budget consumption to guide release and reliability decisions.

## Reliability Measurement

Reliability should be measured using meaningful service-level signals.

Examples include:

| Reliability Area | Possible SLI |
|---|---|
| Availability | Successful requests divided by total valid requests |
| Latency | Percentage of requests completed within a defined latency threshold |
| Error Rate | Failed requests divided by total valid requests |
| Synthetic Availability | Successful synthetic test executions divided by total executions |

The selected indicators should reflect actual service behavior and user experience rather than infrastructure metrics alone.

For example, a Kubernetes pod being healthy does not necessarily mean that the application is available to users.

## SRE Documentation

### 1. Service Level Indicators and Objectives

[sl​i-slo.md](./sli-slo.md)

Documents:

- SLI definitions and measurement methods.
- Availability and latency indicators.
- SLO targets and measurement windows.
- SLO calculation examples.
- Application reliability measurement using Datadog.

### 2. Error Budget

[error-budget.md](./error-budget.md)

Documents:

- Error-budget concepts.
- Error-budget calculation.
- 30-day and 90-day measurement windows.
- Error-budget consumption.
- How error budgets influence deployment and reliability decisions.

## Application to This SRE Implementation

The SRE fundamentals are intended to support the MailCampdev application and on-premises infrastructure.

| Environment | Reliability Focus |
|---|---|
| MailCampdev | Application availability, request performance, HTTP errors, and synthetic monitoring |
| Homelab | Kubernetes workload health, infrastructure availability, and platform monitoring |

Datadog provides the observability platform for collecting operational signals. These signals can be used to evaluate service reliability against defined SLOs.

## Reliability Engineering Principles

The following principles guide the implementation:

1. **Measure user-facing reliability:** Prioritize service availability and performance over infrastructure health alone.
2. **Define measurable objectives:** Establish SLOs using meaningful SLIs and explicit measurement windows.
3. **Monitor reliability continuously:** Use observability and alerting to identify service degradation.
4. **Manage error budgets:** Use reliability measurements to inform release and operational decisions.
5. **Improve continuously:** Use incidents, performance tests, and monitoring data to identify reliability improvements.

## Related Documentation

- [SRE Architecture](../architecture/README.md)
- [SLI and SLO](./sli-slo.md)
- [Error Budget](./error-budget.md)
- [Observability](../observability/README.md)
- [Alerting](../alerting/README.md)
- [Performance Engineering](../performance/README.md)
