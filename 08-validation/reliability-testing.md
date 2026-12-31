# Reliability Testing

Reliability testing evaluates whether applications and infrastructure can maintain expected service behavior under normal operating conditions, increased workloads, component failures, and deployment changes.

The objective is to identify reliability weaknesses before they affect users and to verify that operational recovery mechanisms work as expected.

## Testing Objectives

- Validate application availability and responsiveness.
- Measure performance under expected and increased traffic.
- Identify application and infrastructure bottlenecks.
- Verify Kubernetes workload recovery behavior.
- Validate deployment and rollback workflows.
- Confirm monitoring and alerting effectiveness.
- Reduce the risk of production incidents.

## Reliability Testing Categories

### 1. Functional and Application Health Testing

Application health testing verifies that the application responds correctly and its essential functionality remains available.

Validation examples:

- HTTP endpoint availability.
- Expected HTTP response codes.
- Application health endpoint responses.
- Authentication and critical application workflows.
- Database and dependency connectivity.
- Application error responses.

For MailCampdev, application validation should be performed against the appropriate staging environment before promoting changes.

### 2. Performance and Load Testing

Performance testing evaluates application behavior under different traffic conditions.

The MailCampdev project uses k6 and k6 Cloud.

Key performance measurements:

| Metric | Description |
|---|---|
| `http_reqs` | Total HTTP requests generated |
| `http_req_failed` | Proportion of failed HTTP requests |
| `http_req_duration` | HTTP request duration |
| p90 | 90th percentile response time |
| p95 | 95th percentile response time |
| p99 | 99th percentile response time |
| `checks` | Number of successful and failed checks |
| `vus` | Number of virtual users |
| `iterations` | Number of completed iterations |

Performance tests should evaluate:

- Normal expected traffic.
- Increased traffic.
- Sustained traffic over time.
- Response time degradation.
- HTTP failure rates.
- Resource utilization during load.

Example k6 command:

```bash
k6 run \
  --out cloud \
  --out json=./k6-raw.json \
  --summary-export=./k6-summary.json \
  loadtests/mailcampdevtest.js
```

The actual test script, thresholds, and execution settings should be maintained in the project repository.

### 3. Kubernetes Reliability Testing

Kubernetes reliability testing validates how workloads behave when infrastructure or application-level problems occur.

| Scenario | Expected behavior |
|---|---|
| Pod restart | Kubernetes recreates or restarts the affected workload according to its configuration |
| Container crash | Workload controller attempts to restore the desired replica count |
| ImagePullBackOff | Monitoring detects the image pull failure and operators can identify the cause |
| CrashLoopBackOff | Monitoring detects repeated container startup failures |
| OOMKilled | Memory-related container termination is detected |
| Pending pod | Scheduling problems are visible through Kubernetes status and monitoring |
| Node unavailable | Workloads recover where scheduling capacity and workload configuration permit |

Testing should be performed in a controlled environment.

For example, a temporary workload can be used to validate whether Datadog detects a Pending pod or a container restart condition.

Do not introduce deliberate node failures or resource exhaustion in production without an approved test plan.

### 4. Deployment Reliability Testing

Deployment testing validates that application changes can be deployed and recovered safely.

For MailCampdev, the Codefresh pipeline performs multiple validation stages before and after deployment.

Typical validation stages include:

1. Build application images.
2. Run automated application tests.
3. Execute security and quality checks.
4. Push container images to the registry.
5. Update the GitOps application manifest.
6. Validate Helm-rendered Kubernetes resources.
7. Apply the deployment.
8. Execute staging performance validation.

The deployment process must also verify the resulting application health.

#### Automated Rollback Validation

MailCampdev includes an automated rollback workflow triggered when the staging k6 load-test stage fails.

The rollback process:

1. Retrieves the previous application image tag using `LAST_TAG`.
2. Updates the GitOps application manifest using `yq`.
3. Commits and pushes the rollback manifest to the GitOps repository.
4. Selects the configured Kubernetes context.
5. Applies the restored application manifest using kubectl.

The relevant Codefresh condition is:

```yaml
condition:
  all:
    - K6Loadtest_Staging.result == 'failure'
```

The rollback restores the previous application image tag through the deployment manifest.

It does not automatically reverse database schema changes, persistent data modifications, or unrelated infrastructure changes. Those require separate recovery procedures.

Rollback validation should confirm:

- The previous image tag is restored.
- The GitOps manifest contains the expected version.
- Kubernetes applies the restored configuration.
- The application becomes healthy.
- The service responds correctly after recovery.

### 5. Observability and Alert Testing

Reliability testing must also validate whether operational tooling detects and communicates failures.

Examples:

| Test | Expected result |
|---|---|
| Application endpoint unavailable | Availability monitoring detects the failure |
| Pod enters Pending | Kubernetes monitor identifies the affected pod |
| Container enters CrashLoopBackOff | Monitor detects the container failure |
| Container enters ImagePullBackOff | Monitor identifies the image pull issue |
| ArgoCD application becomes OutOfSync | GitOps monitoring detects synchronization drift |
| Synthetic check fails | Datadog records the failed check and triggers configured alerting |
| Monitor enters alert state | Notification is routed to the configured destination |

Notification testing should verify the complete path:

```text
Failure condition
      |
      v
Datadog monitor
      |
      v
Notification routing
      |
      +------> Slack
      |
      +------> PagerDuty
```

The actual notification destinations depend on the monitor and routing configuration.

## Reliability Test Matrix

The following matrix provides a practical baseline for validating reliability.

| Test area | Scenario | Validation method | Priority |
|---|---|---|---|
| Application | HTTP endpoint unavailable | Synthetic monitoring | High |
| Application | Application returns errors | Application metrics and logs | High |
| Performance | Increased request volume | k6 load test | High |
| Performance | High response latency | k6 percentile metrics | High |
| Kubernetes | Pod remains Pending | Kubernetes status and Datadog | High |
| Kubernetes | Container repeatedly restarts | Pod status and monitor | High |
| Deployment | New deployment fails validation | Codefresh pipeline | High |
| Rollback | Staging load test fails | Automated rollback workflow | High |
| GitOps | Application becomes OutOfSync | ArgoCD and Datadog | Medium |
| Alerting | Notification delivery | Controlled monitor test | High |

Priority indicates the suggested importance of the validation scenario, not a configured incident severity.

## Reliability Acceptance Criteria

A deployment should meet its defined validation criteria before being considered successful.

Recommended acceptance criteria include:

### Application

- Critical application endpoints are reachable.
- Expected application functionality works.
- No unexpected application errors are observed.

### Performance

- HTTP failure rate remains within the defined threshold.
- Response time remains within the agreed performance target.
- Required k6 checks pass.
- No unexpected resource exhaustion occurs.

### Kubernetes

- Expected workloads become Ready.
- No unexpected restart loops occur.
- No unresolved image pull failures remain.
- Application services remain reachable.

### Deployment and Recovery

- Deployment completes successfully.
- The deployed image tag matches the intended release.
- Rollback restores the expected previous application version.
- The application becomes healthy after rollback.

### Monitoring and Alerting

- Relevant metrics and logs are available.
- Expected monitor conditions are evaluated correctly.
- Notifications reach the configured destinations.
- Alerts resolve after recovery.

Exact numerical thresholds should be defined in the relevant SLI/SLO and performance-test configuration rather than assumed to be universal.

## Test Execution and Evidence

Each reliability test should produce evidence that can be reviewed later.

Recommended evidence includes:

- Codefresh pipeline execution results.
- k6 summary and Cloud test reports.
- Datadog monitor events.
- Kubernetes workload status.
- ArgoCD application synchronization status.
- Rollback execution logs.
- Incident or test observations.

Where practical, retain the test date, environment, application version, test scenario, result, and relevant execution links.

## Testing Environments

Reliability tests should be executed in an environment appropriate to the risk.

| Environment | Recommended testing |
|---|---|
| Development | Functional tests, integration tests, basic failure scenarios |
| Staging | Performance tests, deployment validation, rollback testing, alert validation |
| Production | Passive monitoring, synthetic checks, approved low-risk validation |

Destructive testing should not be performed against production without explicit approval, an appropriate recovery plan, and safeguards.

## Continuous Improvement

Reliability testing should be reviewed regularly as application behavior and infrastructure evolve.

Recommended improvements:

- Establish measurable reliability acceptance criteria.
- Expand automated application health checks.
- Maintain repeatable k6 test scenarios.
- Test rollback workflows after significant pipeline changes.
- Validate Datadog-to-PagerDuty and Slack notification paths.
- Introduce controlled failure testing for Kubernetes workloads.
- Review performance trends and resource utilization.
- Use incident findings to create new reliability test cases.

Reliability testing provides the feedback loop between engineering changes, operational monitoring, and continuous service improvement.

