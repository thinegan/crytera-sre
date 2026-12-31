# Operational Runbooks

Runbooks provide documented, repeatable procedures for investigating and resolving common infrastructure and application problems.

They help engineers respond consistently to incidents and reduce the time required to identify and mitigate operational failures.

## Objectives

- Standardize troubleshooting procedures.
- Reduce incident investigation time.
- Provide safe and repeatable recovery steps.
- Improve knowledge sharing across engineering teams.
- Support incident response and operational handovers.

## Runbook Principles

### Clear instructions

Every procedure should describe the symptoms, investigation steps, and expected outcomes.

### Safe execution

Commands that modify production resources should clearly identify their impact and required approvals.

### Evidence-based troubleshooting

Use logs, metrics, events, and resource status to identify the underlying issue before applying changes.

### Verification

Every recovery procedure should include steps to confirm that the service has returned to a healthy state.

### Maintenance

Review runbooks after significant platform changes and relevant incidents.

## Standard Runbook Structure

Each operational runbook should include:

1. Title and purpose.
2. Symptoms and alert conditions.
3. Impact and scope.
4. Prerequisites and access requirements.
5. Investigation steps.
6. Recovery or mitigation procedure.
7. Verification steps.
8. Escalation guidance.
9. Related documentation.

## Kubernetes Runbooks

### Pending Pods

**Symptoms**

Pods remain in Pending state and are not scheduled successfully.

**Investigation**

```bash
kubectl get pods -A
kubectl describe pod <pod-name> -n <namespace>
kubectl get events -n <namespace> --sort-by=.lastTimestamp
kubectl get nodes
kubectl describe node <node-name>
```

**Common causes**

- Insufficient node resources.
- Node selector or affinity constraints.
- Untolerated node taints.
- Persistent volume provisioning problems.
- Scheduling restrictions.

**Recovery**

1. Identify the scheduling failure reason.
2. Verify node capacity and resource availability.
3. Review pod requests, affinity, selectors, and tolerations.
4. Investigate storage provisioning if relevant.
5. Apply the required configuration correction through the approved deployment workflow.
6. Verify that the pod reaches Running and Ready.

### CrashLoopBackOff

**Symptoms**

A container repeatedly exits and Kubernetes restarts it.

**Investigation**

```bash
kubectl get pods -n <namespace>

kubectl describe pod <pod-name> -n <namespace>

kubectl logs <pod-name> -n <namespace>

kubectl logs <pod-name> -n <namespace> --previous

kubectl get events -n <namespace> --sort-by=.lastTimestamp
```

**Common causes**

- Application startup failure.
- Incorrect environment configuration.
- Missing secrets.
- Dependency connection failures.
- Runtime exceptions.
- Incorrect health-check configuration.

**Recovery**

1. Inspect current and previous container logs.
2. Identify the failure reason.
3. Verify application configuration and dependencies.
4. Correct the underlying issue.
5. Deploy the corrected configuration through the approved workflow.
6. Confirm that the container remains healthy without repeated restarts.

### ImagePullBackOff

**Symptoms**

Kubernetes cannot retrieve the requested container image.

**Investigation**

```bash
kubectl describe pod <pod-name> -n <namespace>

kubectl get pod <pod-name> -n <namespace> \
  -o jsonpath='{.spec.containers[*].image}'

kubectl get events -n <namespace> --sort-by=.lastTimestamp
```

**Common causes**

- Incorrect image tag.
- Missing image manifest.
- Registry authentication failure.
- Registry connectivity problem.
- Incorrect image pull secret.

**Recovery**

1. Confirm the image repository and tag.
2. Verify that the image exists in the container registry.
3. Check registry authentication and image pull secrets.
4. Verify network connectivity to the registry.
5. Correct the image reference or registry configuration.
6. Recheck pod status.

### OOMKilled

**Symptoms**

A container is terminated because it exceeds its memory limit.

**Investigation**

```bash
kubectl describe pod <pod-name> -n <namespace>

kubectl get pod <pod-name> -n <namespace> \
  -o jsonpath='{.status.containerStatuses[*].lastState.terminated.reason}'

kubectl top pod <pod-name> -n <namespace>

kubectl top nodes
```

**Common causes**

- Memory leaks.
- Insufficient memory limits.
- High application concurrency.
- Unexpected workload increases.
- Memory-intensive operations.

**Recovery**

1. Review container memory usage.
2. Inspect application logs and recent changes.
3. Identify whether the failure is caused by application behavior or insufficient capacity.
4. Adjust resource configuration when justified.
5. Deploy the change.
6. Monitor memory usage and restart behavior.

Do not increase memory limits blindly without reviewing available node capacity.

## GitOps Runbooks

### ArgoCD OutOfSync

**Symptoms**

An ArgoCD application reports that its live state differs from the desired Git state.

**Investigation**

1. Open the ArgoCD UI.
2. Identify the affected application.
3. Review synchronization status.
4. Inspect the resource differences.
5. Review the latest GitOps repository commit.
6. Check whether the difference is expected or caused by an operational issue.

**Recovery**

1. Confirm that the Git configuration is valid.
2. Review Helm values and Kubernetes manifests.
3. Investigate resource conflicts or permission errors.
4. Correct the desired configuration in Git.
5. Synchronize according to the application's configured deployment policy.
6. Confirm that the application reaches the expected health and synchronization states.

Do not manually force synchronization without understanding the difference between desired and live state.

## Deployment Runbooks

### Failed Staging Performance Test

**Symptoms**

The Codefresh staging k6 test stage reports failure.

**Investigation**

Review:

- Codefresh pipeline execution.
- k6 Cloud test results.
- Failed threshold information.
- HTTP request failure rate.
- p95 and p99 latency.
- Application logs.
- Datadog metrics.

**Recovery**

The existing pipeline can trigger the automated rollback workflow when:

```text
K6Loadtest_Staging.result == 'failure'
```

The rollback workflow:

1. Restores the previous image tag using `LAST_TAG`.
2. Updates the application manifest.
3. Commits and pushes the change to the GitOps repository.
4. Applies the updated manifest to the selected Kubernetes context.
5. Requires post-rollback workload and application health verification.

See [Deployment Rollback](../reliability/deployment-rollback.md).

## Incident Investigation Checklist

The following checklist can be used during operational investigations.

- [ ] Identify the affected service and environment.
- [ ] Confirm the incident and its impact.
- [ ] Review the Datadog monitor and relevant metrics.
- [ ] Inspect application logs.
- [ ] Inspect Kubernetes pod and node status.
- [ ] Review recent deployment and configuration changes.
- [ ] Identify the probable cause.
- [ ] Apply an approved mitigation.
- [ ] Verify service recovery.
- [ ] Record investigation findings and follow-up actions.

## Escalation

Escalate an incident when:

- The issue has significant customer impact.
- The cause cannot be identified using the available runbook.
- Recovery requires access or expertise outside the responding team.
- The issue affects multiple applications or infrastructure components.
- The service does not recover after the documented mitigation.

Use the PagerDuty escalation policy and appropriate engineering team ownership.

## Runbook Maintenance

Runbooks should be reviewed:

- After significant incidents.
- Following infrastructure or application architecture changes.
- When monitoring conditions change.
- When recovery procedures are updated.
- During periodic operational reviews.

## Related Documentation

- [Operations Overview](README.md)
- [Incident Management](incident-management.md)
- [Postmortems](postmortems.md)
- [Kubernetes Reliability](../reliability/kubernetes.md)
- [GitOps](../reliability/gitops.md)
- [Deployment Rollback](../reliability/deployment-rollback.md)
- [Datadog Monitors](../alerting/datadog-monitors.md)
