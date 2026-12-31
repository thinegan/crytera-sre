# Reliability Validation

This directory documents the validation practices used to assess the reliability, availability, performance, and operational readiness of Crytera's applications and infrastructure.

Reliability validation helps ensure that application changes, infrastructure updates, and deployment processes do not introduce unexpected failures or degrade service quality.

## Objectives

- Validate application availability and health.
- Verify Kubernetes workload and infrastructure stability.
- Evaluate application performance under load.
- Validate deployment and rollback procedures.
- Confirm monitoring and alerting behavior.
- Identify reliability risks before changes reach production.

## Validation Scope

| Area | Validation focus | Relevant tooling |
|---|---|---|
| Application | HTTP availability, application health, functional behavior | Datadog Synthetics, automated tests |
| Performance | Response time, throughput, request failures | k6, k6 Cloud |
| Kubernetes | Pod health, scheduling, container stability | Kubernetes, Datadog |
| Deployment | Deployment success, GitOps synchronization, rollback | Codefresh, ArgoCD, Kubernetes |
| Observability | Metrics, logs, traces, service health | Datadog |
| Alerting | Monitor conditions and incident notifications | Datadog, PagerDuty, Slack |

## Validation Workflows

### 1. Application Validation

Application validation checks whether the application responds correctly and remains accessible.

Typical checks include:

- HTTP availability and response status.
- Application health endpoints.
- Functional and automated test results.
- Application error rates.
- Response time and latency.

### 2. Performance Validation

Performance validation evaluates application behavior under expected and increased traffic.

The MailCampdev project uses k6 and k6 Cloud to execute load tests and collect performance metrics.

Key measurements include:

- Total HTTP requests.
- HTTP request failure rate.
- Response time percentiles.
- p90, p95, and p99 latency.
- Test checks and threshold results.

See [Performance Validation](../performance/performance-validation.md) and [k6](../performance/k6.md).

### 3. Infrastructure Validation

Infrastructure validation checks the health and stability of Kubernetes workloads and supporting components.

Validation areas include:

- Pod scheduling and readiness.
- Container restart behavior.
- CrashLoopBackOff and ImagePullBackOff conditions.
- OOMKilled events.
- Kubernetes node and cluster health.
- Ingress and service availability.

### 4. Deployment Validation

Deployment validation verifies that application changes are deployed successfully and that the resulting workload is healthy.

The MailCampdev deployment workflow includes:

1. Build application container images.
2. Execute automated tests and security checks.
3. Update the GitOps deployment manifest.
4. Validate Helm-rendered Kubernetes resources.
5. Deploy the application.
6. Execute staging performance validation.
7. Trigger the configured rollback workflow when the staging k6 validation fails.

The rollback workflow restores the previous application image tag through the GitOps manifest and applies the updated manifest to Kubernetes.

See [Deployment Rollback](../reliability/deployment-rollback.md).

### 5. Monitoring and Alert Validation

Monitoring validation ensures that reliability signals are visible and actionable.

Examples include:

- Confirming Datadog receives Kubernetes metrics.
- Verifying application health and synthetic monitoring.
- Testing monitor conditions using controlled scenarios.
- Confirming notification delivery to Slack and PagerDuty.
- Checking whether alerts resolve after the underlying issue is corrected.

Alert testing should use controlled environments and avoid creating unnecessary production incidents.

## Validation Tools

| Tool | Purpose |
|---|---|
| k6 | Load and performance testing |
| k6 Cloud | Distributed load execution and test reporting |
| Codefresh | CI/CD pipeline execution and validation orchestration |
| Kubernetes | Workload and infrastructure health checks |
| ArgoCD | GitOps application synchronization and deployment status |
| Datadog | Metrics, logs, APM, synthetics, and monitors |
| PagerDuty | Incident notification and response |
| Slack | Operational alert notifications |
| Terraform | Infrastructure and monitoring configuration management |

## Documentation

| Document | Description |
|---|---|
| [Reliability Testing](./reliability-testing.md) | Reliability testing strategy, validation scenarios, and recommended practices |

## Continuous Improvement

Reliability validation should evolve as application architecture and infrastructure change.

Areas for continuous improvement include:

- Expand automated reliability tests.
- Establish measurable SLI and SLO targets.
- Validate alert delivery and escalation paths periodically.
- Test deployment rollback procedures.
- Introduce controlled failure scenarios where appropriate.
- Review performance trends and capacity requirements.
- Record validation outcomes and track corrective actions.

Reliability validation is an ongoing engineering practice, not a one-time deployment checklist.

