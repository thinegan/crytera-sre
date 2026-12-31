# Deployment Rollback

![Deployment Rollback](../diagrams/mailcampdev-rollback.png)

Deployment rollback is a recovery mechanism used to restore an application to a previously known release when a new deployment fails validation or introduces operational problems.

The Crytera staging deployment workflow includes an automated rollback mechanism in Codefresh.

When the configured staging k6 load-test stage fails, the pipeline can restore the previous application image tag through the GitOps repository and reapply the application manifest.

## Objectives

- Reduce the impact of unsuccessful application releases.
- Restore a previous application image version.
- Preserve rollback changes in Git history.
- Connect performance validation with deployment recovery.
- Provide a repeatable recovery procedure.
- Verify application health after rollback.

## Rollback Architecture

```mermaid
flowchart TD
    A[Deploy New Application Release] --> B[Run Staging Validation]
    B --> C[k6 Load Test]
    C --> D{Validation Result}
    D -->|Success| E[Continue Pipeline]
    D -->|Failure| F[Rollback Workflow]
    F --> G[Restore Previous Image Tag]
    G --> H[Update GitOps Manifest]
    H --> I[Commit and Push Git Change]
    I --> J[Apply Kubernetes Manifest]
    J --> K[Verify Application Recovery]
```

## Rollback Trigger

The existing Codefresh pipeline uses the staging k6 test result as a rollback trigger.

The condition is:

```text
K6Loadtest_Staging.result == 'failure'
```

When the condition is met, the rollback workflow restores the previous application image tag.

A k6 stage can fail when a configured performance threshold is breached, even if the application checks themselves have passed.

The rollback condition therefore uses the overall stage result rather than assuming that only failed HTTP checks can trigger recovery.

## Rollback Workflow

The rollback workflow consists of three main stages.

### 1. RollbackManifest

This stage uses `mikefarah/yq:latest` to update the application manifest with the previous image tag.

```yaml
RollbackManifest:
  stage: rollback
  image: mikefarah/yq:latest
  working_directory: "${{clone_gitops}}"
  commands:
    - TAG="${LAST_TAG}" yq e -i '.spec.source.helm.parameters[0].value = strenv(TAG)' ${{APP_NAME}}/application.yaml
```

The environment variable:

```text
LAST_TAG
```

contains the previous application image tag.

The command updates the first Helm parameter's value in:

```text
${APP_NAME}/application.yaml
```

The updated manifest references the previous release rather than the failed release.

### 2. RollbackCommit

The next stage commits and pushes the updated application manifest.

The commit message follows this format:

```text
Rollback to ${LAST_TAG}
```

The GitOps repository is:

```text
crytera/codefresh-gitops
```

This creates a version-controlled record of the rollback operation.

It also preserves the previous deployment configuration in the repository history.

### 3. RollbackKubectlCommands

The final stage uses the Codefresh kubectl image to apply the restored application manifest.

The stage selects the target Kubernetes context through:

```text
KUBE_CONTEXT
```

The operation is conceptually equivalent to:

```bash
kubectl apply -f "${APP_NAME}/application.yaml"
```

The command applies the updated manifest to the selected cluster.

The resulting workload should use the restored application image tag, subject to successful manifest application and Kubernetes reconciliation.

## Rollback Scope

The current automated rollback mechanism restores the previous application image tag by updating the GitOps application manifest.

It is an application release rollback, not a complete environment rollback.

| Component | Covered by current rollback? |
|---|---|
| Application image tag in the targeted manifest | Yes |
| GitOps manifest update | Yes |
| Git rollback commit | Yes |
| Applying the updated manifest | Yes |
| Database schema rollback | No |
| Database data restoration | No |
| Persistent volume restoration | No |
| External service rollback | No |
| General infrastructure rollback | No |

Database migrations and infrastructure changes require separate recovery strategies.

## Post-Rollback Validation

A successful pipeline command does not automatically guarantee that the application has recovered.

After rollback, verify the following:

### GitOps configuration

```bash
git log -1 --oneline
```

Confirm that the rollback commit was created and pushed successfully.

Review the application manifest:

```bash
grep -n "value:" "${APP_NAME}/application.yaml"
```

Confirm that the expected previous image tag is configured.

### Kubernetes workload

Check the affected deployment:

```bash
kubectl get deployments -n <namespace>
```

Check the pods:

```bash
kubectl get pods -n <namespace> -o wide
```

Inspect the rollout:

```bash
kubectl rollout status deployment/<deployment-name> \
  -n <namespace>
```

Confirm that the running container image corresponds to the expected previous release.

### Application health

Validate:

- Application endpoint availability.
- HTTP response status.
- Application logs.
- Container restart behavior.
- Datadog application and infrastructure metrics.
- Relevant synthetic monitoring results.

The rollback should be considered successful only after the application has recovered to an acceptable operational state.

## GitOps Considerations

The rollback workflow updates the GitOps repository and also applies the manifest using kubectl.

If the application is managed by ArgoCD, its reconciliation behavior must be considered.

For example:

- ArgoCD may detect the updated GitOps configuration.
- ArgoCD may reconcile the application to the restored desired state.
- Automated synchronization settings determine whether changes are applied automatically.
- Manual synchronization may be required when automated sync is disabled.

The rollback workflow should be validated against the actual ArgoCD Application configuration to avoid conflicting deployment actions.

## Operational Risks

### Incorrect previous image tag

If `LAST_TAG` is missing or incorrect, the rollback may restore an unintended release.

Validate that the previous image tag exists in the container registry before applying the rollback.

### Git push failure

If the rollback commit cannot be pushed, the GitOps repository may not reflect the intended recovery state.

The pipeline should report this failure clearly.

### Kubernetes apply failure

A successful Git commit does not guarantee that Kubernetes accepted the manifest.

Check the kubectl command result and verify the resulting workload state.

### Database compatibility

A previous application image may not be compatible with database changes introduced by the newer release.

Database migrations should be designed with backward compatibility and a separate recovery strategy where possible.

### Incomplete recovery

The application may continue experiencing problems even after its previous image is restored.

Post-rollback health checks are necessary to confirm recovery.

## Rollback Improvements

Recommended improvements for the existing workflow include:

- Validate `LAST_TAG` before modifying the manifest.
- Verify that the previous image exists in the registry.
- Check that the expected manifest was modified.
- Fail the rollback stage if the Git push fails.
- Verify Kubernetes rollout completion.
- Execute an application health check after rollback.
- Report rollback success or failure to Datadog.
- Preserve rollback metadata for audit and troubleshooting.
- Test rollback behavior periodically in a controlled staging environment.

## Relationship with Performance Validation

The rollback workflow is directly connected to the staging performance validation process.

The k6 test evaluates application performance after deployment. If the test stage fails, Codefresh can trigger the rollback workflow.

See:

- [k6 Load Testing](../performance/k6.md)
- [Performance Validation](../performance/performance-validation.md)

## Related Documentation

- [Reliability Overview](README.md)
- [Kubernetes Reliability](kubernetes.md)
- [GitOps](gitops.md)
- [Datadog Monitors](../alerting/datadog-monitors.md)
- [Incident Management](../operations/incident-management.md)
- [Runbooks](../operations/runbooks.md)
