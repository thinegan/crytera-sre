# Service Level Indicators (SLI) and Service Level Objectives (SLO)

## Overview

Service Level Indicators (SLIs) and Service Level Objectives (SLOs) provide a measurable way to define and evaluate service reliability.

Rather than relying only on infrastructure health, SRE focuses on the actual experience of users interacting with an application.

This document defines the proposed reliability indicators and objectives for the MailCampdev application and explains how they can be measured using Datadog.

## Service Level Indicator (SLI)

An SLI is a quantitative measurement of a service's reliability or performance.

SLIs should represent meaningful aspects of the user experience.

The primary SLIs considered for MailCampdev are:

| SLI | Description | Measurement |
|---|---|---|
| Availability | Measures successful application requests. | Successful valid requests / Total valid requests |
| Latency | Measures application response time. | Percentage of requests completed within a defined latency threshold |
| Error Rate | Measures unsuccessful application requests. | Failed valid requests / Total valid requests |
| Synthetic Availability | Measures whether external synthetic checks succeed. | Successful synthetic executions / Total synthetic executions |

### 1. Availability SLI

Availability measures the percentage of valid application requests that complete successfully.

Formula:

```text
Availability (%) =
  (Successful Requests / Total Valid Requests) × 100
```

Example:

```text
Total valid requests: 100,000
Successful requests: 99,950

Availability = (99,950 / 100,000) × 100
             = 99.95%
```

A successful request should be defined according to the application's expected behavior. For example, a valid request returning an expected successful HTTP response may count as successful.

Health checks, monitoring traffic, and intentionally excluded requests should be handled consistently to avoid distorting the measurement.

### 2. Latency SLI

Latency measures how quickly the application responds to requests.

A latency objective can be expressed as the percentage of requests completed within a defined threshold.

Formula:

```text
Latency SLI (%) =
  (Requests Within Latency Threshold / Total Valid Requests) × 100
```

Example:

```text
Total valid requests: 100,000
Requests completed within 500 ms: 99,000

Latency SLI = (99,000 / 100,000) × 100
            = 99%
```

Latency should be evaluated using a defined threshold and measurement window. Percentile metrics such as p95 and p99 are also useful for understanding slow requests.

### 3. Error Rate SLI

Error rate measures the proportion of failed application requests.

Formula:

```text
Error Rate (%) =
  (Failed Valid Requests / Total Valid Requests) × 100
```

Example:

```text
Total valid requests: 100,000
Failed requests: 50

Error Rate = (50 / 100,000) × 100
           = 0.05%
```

Availability and error rate are complementary measurements when they use the same request population and success criteria.

### 4. Synthetic Availability SLI

Synthetic monitoring evaluates application availability from an external monitoring perspective.

For example, Datadog Synthetic tests can periodically verify whether the MailCampdev endpoint is accessible and returns the expected response.

Formula:

```text
Synthetic Availability (%) =
  (Successful Synthetic Executions / Total Synthetic Executions) × 100
```

Synthetic availability is useful for detecting external accessibility problems, DNS failures, TLS issues, and application endpoint failures.

It should be treated as a separate measurement from real user request availability.

## Service Level Objective (SLO)

An SLO defines the target reliability level for an SLI over a specific measurement window.

For example, an availability SLO of 99.9% over 30 days means that at least 99.9% of eligible requests should succeed during that period.

### Proposed MailCampdev SLO

The following is an initial example target, not a claim that a formal SLO has already been configured in Datadog.

| SLI | Proposed SLO | Measurement Window |
|---|---:|---|
| Application Availability | 99.9% | Rolling 30 days |
| Request Latency | 99% within 500 ms | Rolling 30 days |
| Error Rate | No more than 0.1% | Rolling 30 days |
| Synthetic Availability | 99.9% | Rolling 30 days |

These targets should be reviewed against actual application traffic, user expectations, and observed performance before being adopted as production objectives.

The latency and error-rate objectives should use clearly defined request populations and measurement criteria.

## SLI and SLO Measurement with Datadog

Datadog provides the observability platform for collecting application and infrastructure metrics.

Potential measurement sources include:

| Measurement | Datadog Source |
|---|---|
| HTTP request count | Application or web server telemetry |
| Successful HTTP requests | Application or web server telemetry |
| Failed HTTP requests | Application or web server telemetry |
| Request latency | APM or HTTP request duration metrics |
| Synthetic availability | Datadog Synthetic Monitoring |
| Kubernetes health | Kubernetes integration |

The exact metric names depend on the configured instrumentation and integrations.

### Recommended Datadog SLO Configuration

For an availability SLO:

- Define a request-based SLI using successful and total eligible requests.
- Set the target to 99.9%.
- Use a rolling 30-day evaluation window.
- Exclude monitoring traffic and requests that should not represent user-facing availability.
- Review error-budget consumption and SLO history.

For a latency SLO:

- Define the percentage of eligible requests completing within the agreed latency threshold.
- Set the target and measurement window.
- Review latency trends and percentile distributions.

## SLO Monitoring and Operational Decisions

SLO measurements should support operational decisions rather than serve only as reporting metrics.

Examples:

- Investigate sustained availability degradation.
- Review latency increases before they affect users.
- Prioritize recurring application failures.
- Review error-budget consumption before high-risk releases.
- Use performance testing to validate application changes.

## Important Considerations

- An SLI is a measurement; an SLO is a target.
- Infrastructure health does not automatically represent user-facing availability.
- Synthetic monitoring and real request monitoring measure different aspects of reliability.
- SLO targets should be based on actual service requirements and historical performance.
- SLO configuration and alerting should be validated before being treated as operational controls.

## Related Documentation

- [SRE Fundamentals](./README.md)
- [Error Budget](./error-budget.md)
- [Datadog](../observability/datadog.md)
- [Dashboards](../observability/dashboards.md)
- [Synthetics](../observability/synthetics.md)
- [Performance Validation](../performance/performance-validation.md)
