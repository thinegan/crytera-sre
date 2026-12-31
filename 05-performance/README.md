# Performance Engineering

This directory documents performance testing and validation practices used across the Crytera environment.

The objective is to validate application responsiveness, throughput, and reliability under expected workloads, identify performance regressions, and reduce the risk of deploying changes that negatively affect service performance.

## Objectives

- Measure application response times under load.
- Validate application behavior under expected traffic patterns.
- Identify performance regressions between releases.
- Monitor HTTP request failures and application checks.
- Validate performance against defined thresholds.
- Integrate performance validation into the CI/CD deployment workflow.
- Automatically roll back an application release when staging performance validation fails.

## Performance Testing Architecture

The performance workflow uses k6 for load generation and k6 Cloud for test execution and reporting.

```mermaid
flowchart TD
    A[Codefresh Pipeline] --> B[Build Application Images]
    B --> C[Deploy to Staging]
    C --> D[k6 Load Test]
    D --> E[k6 Cloud]
    E --> F[Performance Metrics and Thresholds]
    F --> G{Validation Passed?}
    G -->|Yes| H[Continue Pipeline]
    G -->|No| I[Rollback Stage]
    I --> J[Restore Previous Image Tag]
    J --> K[Commit GitOps Rollback]
    K --> L[Reapply Kubernetes Manifest]
```

## Documentation

| Document | Description |
|---|---|
| [k6](k6.md) | k6 load-testing configuration, execution, metrics, and Cloud integration. |
| [Performance Validation](performance-validation.md) | Performance acceptance criteria, CI/CD validation, failure handling, and rollback workflow. |

## Performance Testing Scope

Performance testing focuses on the following areas:

| Area | Objective |
|---|---|
| Response time | Measure application latency under load. |
| Throughput | Measure the number of HTTP requests processed. |
| HTTP failures | Identify unsuccessful HTTP requests. |
| Application checks | Validate expected application behavior during testing. |
| Thresholds | Determine whether measured performance meets the configured criteria. |
| Regression detection | Compare performance across application releases. |

## Testing Environment

The current load-testing workflow uses:

| Component | Configuration |
|---|---|
| Load-testing tool | k6 |
| Execution platform | k6 Cloud |
| k6 Cloud load zone | Singapore |
| k6 Cloud project | `Crytera-Staging` |
| Project ID | `3661438` |
| Load generator | `control1` |
| Target environment | Staging |
| Pipeline integration | Codefresh |

The load-testing environment should remain separate from uncontrolled production traffic.

## Performance Validation Principles

### Test realistic workloads

Load tests should represent realistic application usage, including request patterns, concurrency, and expected traffic volume.

### Define measurable thresholds

Performance requirements should be expressed as measurable thresholds, such as p95 response time, HTTP failure rate, and application check success.

### Validate application behavior

A fast response is not sufficient if the application returns incorrect results or fails expected checks.

### Integrate with deployment workflows

Performance validation should be performed against the deployed staging release before the pipeline proceeds to subsequent deployment stages.

### Preserve a recovery path

A failed performance validation should prevent an unhealthy release from progressing. The existing Codefresh rollback workflow restores the previous application image tag when the configured k6 staging test stage fails.

## Related Documentation

- [SRE Fundamentals](../fundamentals/README.md)
- [SLI and SLO](../fundamentals/sli-slo.md)
- [Error Budget](../fundamentals/error-budget.md)
- [Reliability](../reliability/README.md)
- [Deployment Rollback](../reliability/deployment-rollback.md)
- [Observability](../observability/README.md)
