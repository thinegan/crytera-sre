# Performance Validation

![Performance Validation](../diagrams/mailcampdev-performance.png)

Performance validation ensures that an application release meets defined performance and reliability requirements before it progresses through the deployment workflow.

The Crytera staging workflow uses k6 load testing as a validation step within Codefresh.

If the staging k6 test fails, the pipeline can trigger an automated rollback to the previous application image tag.

## Objectives

- Validate application performance after deployment to staging.
- Detect response-time regressions.
- Identify excessive HTTP request failures.
- Verify application checks under load.
- Prevent releases that fail configured performance thresholds from progressing.
- Restore the previous application release when staging performance validation fails.

## Validation Workflow

```mermaid
flowchart TD
    A[Build Application Images] --> B[Deploy Release to Staging]
    B --> C[Execute k6 Load Test]
    C --> D[Collect Performance Results]
    D --> E[Evaluate Checks and Thresholds]
    E --> F{Test Successful?}
    F -->|Yes| G[Continue Deployment Workflow]
    F -->|No| H[Trigger Rollback]
    H --> I[Restore LAST_TAG]
    I --> J[Update GitOps Manifest]
    J --> K[Commit Rollback Change]
    K --> L[Apply Kubernetes Manifest]
    L --> M[Verify Restored Release]
```

## Validation Criteria

Performance validation should evaluate multiple signals rather than relying on a single latency measurement.

| Validation area | Measurement | Purpose |
|---|---|---|
| Response time | p90, p95, p99 | Detect slow requests and latency regressions. |
| HTTP reliability | HTTP request failure rate | Identify unsuccessful requests. |
| Application behavior | Passed and failed checks | Verify expected application responses. |
| Throughput | Total HTTP requests | Understand the amount of traffic generated. |
| Threshold evaluation | Failed thresholds | Determine whether performance requirements were breached. |
| Execution status | k6 exit code | Determine the overall test execution result. |

### Threshold-Based Acceptance

A performance test is successful only when the configured acceptance criteria are met.

For example:

```javascript
export const options = {
  thresholds: {
    http_req_failed: ['rate<0.01'],
    http_req_duration: [
      'p(95)<200',
      'p(99)<400',
    ],
    checks: ['rate>0.99'],
  },
};
```

This example sets a maximum HTTP failure rate below 1% and a p95 response-time target below 500 milliseconds.

These values are illustrative. Production acceptance criteria should be based on approved service requirements and SLOs.

## Codefresh Pipeline Integration

The Codefresh pipeline executes the k6 load test after deploying the application to staging.

The test result is used to decide whether the deployment workflow can continue or should initiate rollback.

The rollback condition is:

```text
K6Loadtest_Staging.result == 'failure'
```

This means that a failed k6 pipeline stage can trigger the rollback workflow.

Importantly, a k6 stage may fail because a threshold was breached even when individual application checks have passed. The pipeline should therefore evaluate the overall k6 result rather than relying only on the number of failed checks.

## Automated Rollback

The existing Codefresh rollback workflow restores the previous application image tag through the GitOps repository and reapplies the application manifest.

The rollback consists of the following stages.

### 1. Restore the Previous Image Tag

The `RollbackManifest` stage uses `mikefarah/yq` to update the application manifest.

```yaml
RollbackManifest:
  stage: rollback
  image: mikefarah/yq:latest
  working_directory: "${{clone_gitops}}"
  commands:
    - TAG="${LAST_TAG}" yq e -i '.spec.source.helm.parameters[0].value = strenv(TAG)' ${{APP_NAME}}/application.yaml
```

The `LAST_TAG` variable identifies the previous application image tag.

The command updates the first Helm parameter's value in the application manifest.

### 2. Commit the Rollback

The `RollbackCommit` stage uses Git to commit and push the restored manifest to the GitOps repository.

The commit message identifies the restored image tag:

```text
Rollback to ${LAST_TAG}
```

The GitOps repository is:

```text
crytera/codefresh-gitops
```

This preserves the rollback change in version control and provides an auditable deployment history.

### 3. Reapply the Kubernetes Manifest

The `RollbackKubectlCommands` stage uses the Codefresh kubectl image to apply the updated application manifest to the selected Kubernetes context.

Conceptually, the operation is:

```bash
kubectl apply -f "${APP_NAME}/application.yaml"
```

The target Kubernetes context is selected using the pipeline's `$KUBE_CONTEXT` configuration.

The result is that the application manifest is reapplied with the previous image tag.

### Rollback Scope

The current rollback workflow restores the previous application image tag through the GitOps manifest.

It does not automatically guarantee rollback of:

- Database schema changes.
- Database records or migrations.
- External service changes.
- Persistent volume contents.
- Infrastructure changes outside the application manifest.
- Other independent resources not included in the rollback operation.

Database and infrastructure recovery require separate strategies.

## Validation After Rollback

A successful rollback command does not automatically prove that the application has recovered.

Recommended post-rollback checks include:

1. Confirm that the GitOps manifest contains the expected previous image tag.
2. Confirm that the rollback commit was pushed successfully.
3. Confirm that the Kubernetes manifest was applied to the intended context.
4. Verify that the affected workload becomes healthy.
5. Verify that the application endpoint responds successfully.
6. Review Datadog metrics and logs for continuing errors.
7. Confirm that the application is no longer experiencing the original performance regression.

Where possible, include explicit health verification in the rollback workflow.

## Performance Regression Detection

Performance regression analysis compares results from different application releases under comparable test conditions.

Useful metrics include:

- p95 and p99 response times.
- HTTP request failure rate.
- Total request throughput.
- Failed application checks.
- Threshold failures.

A release may introduce a regression even if the application remains available.

Examples include:

- Increased response time.
- Reduced request throughput.
- Increased database query latency.
- Increased application memory consumption.
- Higher HTTP failure rates under concurrency.

Historical k6 Cloud results and Datadog telemetry can help identify these changes.

## SLI and SLO Relationship

Performance validation supports the broader SRE reliability strategy.

| Performance signal | Related reliability indicator |
|---|---|
| HTTP request failure rate | Availability or request success SLI |
| p95 response time | Latency SLI |
| Successful application checks | Functional reliability validation |
| Sustained throughput | Capacity and performance assessment |

A k6 threshold is a test acceptance criterion. It is not automatically an SLO.

An SLO measures service reliability over a defined period using an agreed SLI and measurement method. Load-test results provide evidence about application behavior under the tested workload.

See:

- [SLI and SLO](../fundamentals/sli-slo.md)
- [Error Budget](../fundamentals/error-budget.md)

## Operational Recommendations

### Keep test conditions consistent

Use comparable workload profiles when evaluating performance between releases.

### Investigate before retrying

A failed load test should be investigated before simply rerunning it. Determine whether the failure was caused by the application, infrastructure, load generator, or test configuration.

### Preserve rollback history

Keep rollback commits in the GitOps repository so that deployment changes remain traceable.

### Verify recovery

Always validate application health after rollback rather than assuming that applying the previous manifest guarantees recovery.

### Review thresholds periodically

Adjust thresholds as application requirements, workload patterns, and SLOs evolve.

## Related Documentation

- [Performance Overview](README.md)
- [k6 Load Testing](k6.md)
- [Deployment Rollback](../reliability/deployment-rollback.md)
- [GitOps Reliability](../reliability/gitops.md)
- [Kubernetes Reliability](../reliability/kubernetes.md)
- [Datadog Monitors](../alerting/datadog-monitors.md)
- [Incident Management](../operations/incident-management.md)
