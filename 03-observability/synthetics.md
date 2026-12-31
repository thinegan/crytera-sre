# Datadog Synthetic Monitoring

![Synthetic Monitoring](../diagrams/synthetics-uptime.png)

## Overview

Datadog Synthetic Monitoring provides external validation of application and website availability.

Synthetic tests periodically execute requests against application endpoints to verify that services remain accessible and respond as expected.

Unlike infrastructure monitoring, synthetic monitoring evaluates service accessibility from the perspective of an external client.

This helps detect issues that may not be visible from Kubernetes or application infrastructure metrics alone.

## Synthetic Monitoring Objectives

The synthetic monitoring implementation focuses on:

- External application availability.
- HTTP response validation.
- DNS resolution.
- TLS and certificate validation.
- Endpoint response time.
- Service accessibility.
- Early detection of application outages.

## Monitored Endpoints

The existing synthetic monitoring scope includes the following endpoints:

| Endpoint | Purpose |
|---|---|
| `stag-templatenginx.crytera.com` | Staging template application availability |
| `mailcamp.crytera.com` | MailCamp production application availability |
| Crytera website | Public website availability |

The exact test frequency, locations, assertions, and notification settings should be maintained according to the deployed Datadog Synthetic test configuration.

## Synthetic Monitoring Architecture

```mermaid
flowchart TB
    subgraph Targets["External Service Endpoints"]
        APP[MailCamp]
        TEMPLATE[Template Nginx]
        WEBSITE[Crytera Website]
    end

    SYN[Datadog Synthetic Monitoring]
    ASSERT[HTTP and Response Assertions]
    RESULT{Test Successful?}
    DD[Datadog Monitor]
    PD[PagerDuty]
    SLACK[Slack]

    SYN --> APP
    SYN --> TEMPLATE
    SYN --> WEBSITE

    APP --> ASSERT
    TEMPLATE --> ASSERT
    WEBSITE --> ASSERT

    ASSERT --> RESULT
    RESULT -->|Yes| SUCCESS[Test Passed]
    RESULT -->|No| DD
    DD --> PD
    DD --> SLACK
```

## Synthetic Test Types

Datadog supports different synthetic test types depending on the monitoring requirement.

### 1. HTTP Tests

HTTP tests validate application endpoints by sending HTTP requests and evaluating the responses.

Recommended assertions include:

- Expected HTTP status code.
- Response-time threshold.
- Expected response content.
- Redirect behavior.
- TLS certificate validity.
- Successful DNS resolution.

Example:

```text
Target: https://mailcamp.crytera.com

Assertions:
- HTTP status code is successful
- Response time is within the defined threshold
- TLS certificate is valid
- DNS resolution succeeds
```

### 2. API Tests

API tests validate application endpoints and service behavior beyond basic website availability.

Potential checks include:

- API response status.
- Response payload structure.
- Required response fields.
- Authentication behavior.
- API response latency.

API tests should use safe, non-destructive requests and test credentials where authentication is required.

### 3. Browser Tests

Browser tests simulate user interactions through a browser.

They can validate critical user journeys such as:

- Login page accessibility.
- Authentication workflows.
- Navigation between application pages.
- Essential application functionality.

Browser tests should be introduced where HTTP checks alone cannot validate the required user experience.

## Synthetic Test Execution

Synthetic tests execute independently of the application's deployment pipeline.

A typical monitoring workflow is:

1. Datadog executes the configured synthetic test.
2. The test sends a request to the target endpoint.
3. DNS, TLS, HTTP response, and configured assertions are evaluated.
4. Datadog records the execution result and response time.
5. Failed tests contribute to synthetic availability monitoring.
6. Configured monitors notify the appropriate incident response channels.

## Synthetic Availability Measurement

Synthetic availability measures the proportion of successful synthetic executions over a defined measurement window.

Formula:

```text
Synthetic Availability (%) =
  (Successful Executions / Total Executions) × 100
```

Example:

```text
Total synthetic executions: 1,000
Successful executions: 998

Synthetic Availability = (998 / 1,000) × 100
                        = 99.8%
```

Synthetic availability should be treated as a separate SLI from real user request availability.

A successful synthetic test does not guarantee that every application function is working correctly. Likewise, a failed synthetic test may reflect a monitoring-location or network issue rather than a complete application outage.

## Synthetic Monitoring and SLO

Synthetic monitoring can support an availability SLO when the objective is explicitly defined using synthetic executions as its measurement source.

However, external synthetic availability and real user request availability should not be combined without a clearly defined measurement model.

For MailCampdev, synthetic checks provide an additional external perspective alongside application request telemetry.

Refer to:

- [SLI and SLO](../fundamentals/sli-slo.md)
- [Error Budget](../fundamentals/error-budget.md)

## Alerting Integration

Synthetic test failures can be connected to Datadog monitors.

The alerting workflow can notify:

| Integration | Responsibility |
|---|---|
| Datadog | Evaluate synthetic test results |
| PagerDuty | Escalate service availability incidents |
| Slack | Notify the SRE team |

Alerting should account for test frequency, failure conditions, and recovery behavior to reduce unnecessary notifications.

For additional details:

- [Datadog Monitors](../alerting/datadog-monitors.md)
- [PagerDuty](../alerting/pagerduty.md)
- [Slack](../alerting/slack.md)

## Operational Best Practices

1. Monitor critical application endpoints from external locations.
2. Use appropriate HTTP status and response assertions.
3. Monitor TLS certificate validity and expiration.
4. Establish reasonable response-time thresholds.
5. Avoid overly frequent tests that provide little additional value.
6. Review recurring synthetic failures and investigate their root causes.
7. Use synthetic tests to validate availability after deployments.
8. Separate synthetic availability from real user request availability.
9. Route actionable failures to the appropriate incident response channels.
10. Periodically review test coverage and endpoint relevance.

## Related Documentation

- [Observability Overview](./README.md)
- [Datadog](./datadog.md)
- [Dashboards](./dashboards.md)
- [SLI and SLO](../fundamentals/sli-slo.md)
- [Datadog Monitors](../alerting/datadog-monitors.md)
- [PagerDuty](../alerting/pagerduty.md)
