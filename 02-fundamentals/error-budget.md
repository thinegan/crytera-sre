# Error Budget

## Overview

An error budget represents the acceptable amount of unreliability within a defined SLO measurement window.

It is derived directly from the Service Level Objective (SLO).

Error budgets provide a measurable way to balance service reliability with development and deployment velocity.

When a service operates within its error budget, teams have room to deliver changes while maintaining the agreed reliability target.

When the error budget is consumed too quickly or exhausted, reliability improvements should take priority.

## Error Budget Calculation

The error budget is the difference between 100% reliability and the SLO target.

Formula:

```text
Error Budget (%) = 100% - SLO (%)
```

For a 99.9% availability SLO:

```text
Error Budget = 100% - 99.9%
             = 0.1%
```

This means 0.1% of eligible requests can fail during the measurement window while the service remains within its availability objective.

## Time-Based Error Budget

For a time-based availability objective, the error budget can be expressed as allowable downtime.

Formula:

```text
Error Budget (Time) =
  Measurement Window × (1 - SLO)
```

### Example: 99.9% Availability SLO

For a 99.9% availability SLO, the error budget is 0.1%.

| Measurement Window | Total Duration | Error Budget |
|---|---:|---:|
| 30 days | 43,200 minutes | 43.2 minutes |
| 90 days | 129,600 minutes | 129.6 minutes |

Calculation for 30 days:

```text
30 days × 24 hours × 60 minutes = 43,200 minutes

43,200 × 0.001 = 43.2 minutes
```

Calculation for 90 days:

```text
90 days × 24 hours × 60 minutes = 129,600 minutes

129,600 × 0.001 = 129.6 minutes
```

<caption>These are time-equivalent illustrations for a time-based availability model. For a request-based SLO, the error budget is measured in eligible failed requests, not necessarily minutes of downtime.</caption>

## Error Budget Examples

The following examples show how different SLO targets affect the available error budget.

| Availability SLO | Error Budget | 30-Day Time Equivalent | 90-Day Time Equivalent |
|---|---:|---:|---:|
| 99.0% | 1.0% | 7h 12m | 21h 36m |
| 99.5% | 0.5% | 3h 36m | 10h 48m |
| 99.9% | 0.1% | 43m 12s | 2h 9m 36s |
| 99.95% | 0.05% | 21m 36s | 1h 4m 48s |
| 99.99% | 0.01% | 4m 19s | 12m 58s |

A higher availability target provides a smaller error budget and therefore requires stricter reliability management.

## Error Budget Consumption

Error-budget consumption measures how much of the available error budget has been used.

Formula:

```text
Error Budget Consumption (%) =
  (Consumed Error Budget / Total Error Budget) × 100
```

Example:

```text
Availability SLO: 99.9%
Total Error Budget: 43.2 minutes
Observed Unavailability: 20 minutes

Consumption = (20 / 43.2) × 100
            = 46.3%
```

In this example, approximately 46.3% of the available 30-day time-equivalent error budget has been consumed.

Remaining budget:

```text
43.2 - 20 = 23.2 minutes
```

## Error Budget Policy

An error-budget policy defines how teams should respond as reliability deteriorates.

The following is a proposed policy for the SRE implementation.

| Error Budget Consumed | Status | Recommended Action |
|---|---|---|
| 0–49% | Healthy | Continue normal deployment activities and monitoring |
| 50–74% | Warning | Review recent incidents and monitor reliability trends |
| 75–99% | Critical | Prioritize reliability improvements and assess deployment risk |
| 100% or more | Exhausted | Pause non-essential high-risk releases and focus on restoring reliability |

These thresholds are operational policy suggestions. They should be reviewed and formally agreed upon before enforcement.

## Error Budget and Deployment Decisions

Error budgets help determine whether the team should prioritize new features or reliability improvements.

```mermaid
flowchart TD
    START[SLO Measurement]
    CHECK{Error Budget Available?}

    NORMAL[Normal Deployment Activities]
    WARNING[Review Reliability Trends]
    CRITICAL[Prioritize Reliability Improvements]
    EXHAUSTED[Pause Non-Essential High-Risk Releases]

    START --> CHECK
    CHECK -->|Healthy| NORMAL
    CHECK -->|50-74% Consumed| WARNING
    CHECK -->|75-99% Consumed| CRITICAL
    CHECK -->|100% or More Consumed| EXHAUSTED
```

An exhausted error budget does not automatically mean all deployments must stop.

Emergency fixes, security updates, and changes that directly improve reliability may still be necessary. Release decisions should consider risk, urgency, and the nature of the change.

## Applying Error Budgets to MailCampdev

For MailCampdev, an availability SLO can be used to measure application reliability over a rolling 30-day window.

Potential data sources include:

- Successful and failed HTTP requests.
- Application response metrics.
- Datadog Synthetic Monitoring results.
- Application availability dashboards.

The SLO should use a consistent definition of eligible requests and successful responses.

The existing k6 performance validation and automated rollback workflow complement error-budget management:

| Mechanism | Purpose |
|---|---|
| SLI/SLO | Measure and define expected service reliability |
| Error Budget | Quantify acceptable unreliability |
| Datadog | Monitor service behavior and reliability trends |
| k6 | Validate application performance during deployment |
| Automated Rollback | Restore the previous application image when performance validation fails |

**Important:** A failed k6 threshold triggers the configured deployment rollback workflow. It does not, by itself, mean the SLO error budget has been exhausted. These are separate reliability controls.

## Error Budget Reporting

Error-budget reporting should include:

- SLO target and measurement window.
- Current SLI performance.
- Total error budget.
- Consumed error budget.
- Remaining error budget.
- Error-budget consumption trend.
- Relevant incidents and reliability events.

Datadog SLOs can provide SLO history and error-budget reporting once the underlying SLI and SLO are configured.

## Related Documentation

- [SRE Fundamentals](./README.md)
- [SLI and SLO](./sli-slo.md)
- [Datadog](../observability/datadog.md)
- [Datadog Monitors](../alerting/datadog-monitors.md)
- [Performance Validation](../performance/performance-validation.md)
- [Deployment Rollback](../reliability/deployment-rollback.md)
