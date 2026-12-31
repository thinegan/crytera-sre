# GitOps

![GitOps](../diagrams/gitops-mailcampdev.png)

GitOps is used to manage application deployment configuration through version-controlled repositories.

The approach provides an auditable source of truth for deployment changes and supports repeatable application delivery across Kubernetes environments.

The Crytera platform uses ArgoCD and GitOps repositories as part of its deployment architecture, alongside Codefresh CI/CD automation.

## Objectives

- Maintain deployment configuration in Git.
- Provide traceability for application releases.
- Support declarative Kubernetes deployment management.
- Detect differences between desired and live application states.
- Enable controlled application updates and recovery.
- Reduce manual configuration drift.

## GitOps Architecture

The general GitOps workflow connects source code, CI/CD, container registries, GitOps configuration, ArgoCD, and Kubernetes.

```mermaid
flowchart TD
    A[Application Source Repository] --> B[Codefresh Pipeline]
    B --> C[Build and Validate]
    C --> D[Container Registry]
    D --> E[Update GitOps Manifest]
    E --> F[GitOps Repository]
    F --> G[ArgoCD]
    G --> H[Kubernetes Cluster]
    H --> I[Application Workloads]
    I --> J[Datadog Monitoring]
```

This represents the GitOps-based deployment path. Some Codefresh workflows can also apply Kubernetes manifests directly using kubectl.

## GitOps Repository

The application deployment workflow uses the GitOps repository:

```text
crytera/codefresh-gitops
```

The repository contains application deployment configuration, including application manifests and Helm-related parameters.

The repository provides version history for changes to application deployment definitions.

## ArgoCD

ArgoCD provides GitOps-based continuous delivery for Kubernetes applications.

It monitors configured Git repositories and compares the desired application state with the live Kubernetes state.

The current ArgoCD installation is hosted on:

```text
stag-eks-baremetal3
```

Its UI is exposed at:

```text
stag-eks-baremetal3-argocd.crytera.com
```

The installation uses Helm chart version 8.1.4.

Authentication is integrated with Authentik, with Dex disabled.

### ArgoCD Responsibilities

- Monitor configured Git repositories.
- Compare desired and live application state.
- Identify OutOfSync applications.
- Report application health.
- Synchronize application resources according to configured policies.
- Provide deployment visibility and history.

The exact synchronization and automated-pruning behavior depends on each ArgoCD Application configuration.

## Codefresh Integration

Codefresh is responsible for application CI/CD automation.

The MailCamp development workflow includes:

1. Clone application source.
2. Build PHP and NGINX images.
3. Run automated tests.
4. Execute security and quality validation.
5. Push container images to the registry.
6. Update the GitOps manifest with the new image tag.
7. Validate the generated Helm configuration.
8. Execute the configured deployment workflow.
9. Perform additional validation, including staging load testing.

The pipeline updates the GitOps repository using tools such as `yq`.

The application deployment configuration is therefore traceable through Git commits.

## Deployment Models

There are two related deployment mechanisms in the current environment.

### GitOps Reconciliation

In a GitOps-managed workflow:

1. Codefresh updates the GitOps repository.
2. ArgoCD detects the repository change.
3. ArgoCD compares the desired state with the live state.
4. ArgoCD synchronizes resources according to the Application configuration.

### Direct Codefresh Deployment

Some pipeline stages use kubectl to apply Kubernetes manifests directly.

This is distinct from ArgoCD reconciliation.

The deployment mechanism should be verified for each application to avoid ambiguity about which system is responsible for applying a particular change.

When both mechanisms are used, define ownership and synchronization behavior carefully to avoid conflicting changes.

## GitOps Benefits

### Version control

Deployment changes are recorded in Git history.

### Auditability

Changes can be reviewed through commits and pull requests.

### Consistency

The desired deployment configuration can be reused and validated.

### Recovery

Previous deployment configuration can be restored through Git history or an automated rollback workflow.

### Drift visibility

ArgoCD can identify differences between the desired state and live Kubernetes resources.

## GitOps and Rollback

The existing Codefresh rollback workflow restores the previous application image tag in the GitOps manifest.

The rollback process:

1. Reads the previous image tag from `LAST_TAG`.
2. Updates the application manifest.
3. Commits and pushes the rollback change.
4. Applies the updated manifest to the selected Kubernetes context.

This provides a version-controlled record of the rollback.

See [Deployment Rollback](deployment-rollback.md) for the detailed workflow.

## Monitoring GitOps Health

ArgoCD application synchronization status is monitored through Datadog.

The intended monitoring coverage includes applications that are not synchronized with their desired state.

Example query:

```text
min(last_10m):default_zero(sum:argocd.app_controller.app.info{!sync_status:synced} by {name}) >= 1
```

Validate the metric and tag behavior against the installed Datadog integration before using the query in a production monitor.

An OutOfSync application does not necessarily mean the application is unavailable. Investigate the desired and live state to determine the operational impact.

## Operational Recommendations

- Keep deployment configuration in version control.
- Review GitOps changes before merging.
- Validate Helm values and Kubernetes manifests before deployment.
- Monitor ArgoCD synchronization and application health.
- Avoid uncontrolled manual changes to GitOps-managed resources.
- Clearly define whether ArgoCD or Codefresh owns deployment application for each workload.
- Preserve Git history for deployment and rollback operations.

## Related Documentation

- [Reliability Overview](README.md)
- [Kubernetes Reliability](kubernetes.md)
- [Deployment Rollback](deployment-rollback.md)
- [Datadog Monitors](../alerting/datadog-monitors.md)
- [Performance Validation](../performance/performance-validation.md)
