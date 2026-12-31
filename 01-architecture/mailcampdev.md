# MailCampdev Application Reliability Architecture

![MailCampdev Architecture](../diagrams/mailcampdev-reliability.png)

## Overview

MailCampdev is the application-level SRE implementation used to demonstrate application reliability, deployment automation, performance validation, observability, and recovery.

The architecture integrates Codefresh CI/CD, container images, Kubernetes, GitOps configuration, k6 performance testing, and Datadog monitoring.

The primary objective is to validate application changes before promoting them and to provide an automated recovery mechanism when deployment validation fails.

## Architecture Components

| Component | Technology | Responsibility |
|---|---|---|
| Source Control | Git | Application source code and version control |
| CI/CD | Codefresh | Build, test, scan, deploy, and validate application releases |
| Container Registry | Docker Registry / Nexus | Store application container images |
| Application Runtime | PHP-FPM | Execute the MailCampdev application |
| Web Server | Nginx | Handle incoming HTTP requests |
| Orchestration | Kubernetes | Run and manage application workloads |
| Deployment Configuration | Helm | Define Kubernetes application resources |
| GitOps | ArgoCD | Manage and synchronize Kubernetes application configuration |
| Performance Testing | k6 | Execute load tests and validate performance thresholds |
| Observability | Datadog | Monitor application and infrastructure health |
| CDN | Cloudflare | Manage public traffic and cache purging |
| Static Asset Storage | AWS S3 | Store application static assets |

## Application Architecture

MailCampdev uses a containerized application architecture consisting of PHP-FPM and Nginx.

```mermaid
flowchart TB
    USER[Users]
    CF[Cloudflare]
    ING[NGINX Ingress]
    NGINX[Nginx Container]
    PHP[PHP-FPM Container]
    REDIS[Redis]
    DB[(Application Database)]
    S3[(AWS S3)]
    DD[Datadog]

    USER --> CF
    CF --> ING
    ING --> NGINX
    NGINX --> PHP
    PHP --> REDIS
    PHP --> DB
    PHP --> S3

    NGINX --> DD
    PHP --> DD
```

### Application Components

- **Nginx:** Handles HTTP requests and forwards application requests to PHP-FPM.
- **PHP-FPM:** Executes the MailCampdev application.
- **Redis:** Supports application session storage.
- **Database:** Stores application and campaign data.
- **AWS S3:** Provides object storage for application assets.
- **Datadog:** Provides application and infrastructure observability.

## CI/CD and Deployment Architecture

Codefresh automates the application delivery workflow.

The pipeline builds application images, performs automated checks, deploys the application, and validates the deployment through performance testing.

```mermaid
flowchart TB
    DEV[Developer]
    GIT[MailCampdev Git Repository]
    CF[Codefresh Pipeline]

    BUILD[Build PHP and Nginx Images]
    TEST[Automated Tests]
    SCAN[Quality and Security Checks]
    PUSH[Push Images to Container Registry]
    CONFIG[Update GitOps Configuration]
    VALIDATE[Helm Template Validation]
    DEPLOY[Deploy to Kubernetes]
    K6[k6 Performance Test]
    RESULT{Performance Thresholds Passed?}

    ROLLBACK[RollbackManifest]
    COMMIT[RollbackCommit]
    APPLY[RollbackKubectlCommands]

    DEV --> GIT
    GIT --> CF
    CF --> BUILD
    BUILD --> TEST
    TEST --> SCAN
    SCAN --> PUSH
    PUSH --> CONFIG
    CONFIG --> VALIDATE
    VALIDATE --> DEPLOY
    DEPLOY --> K6
    K6 --> RESULT

    RESULT -->|Yes| SUCCESS[Deployment Validation Passed]
    RESULT -->|No| ROLLBACK
    ROLLBACK --> COMMIT
    COMMIT --> APPLY
    APPLY --> RECOVERED[Previous Version Restored]
```

### Pipeline Responsibilities

| Stage | Responsibility |
|---|---|
| Build | Build PHP and Nginx container images |
| Test | Execute automated application tests |
| Security and Quality Checks | Run configured code and image checks |
| Image Publishing | Push versioned images to the container registry |
| GitOps Update | Update the application image tag in the GitOps repository |
| Helm Validation | Validate rendered Kubernetes manifests |
| Deployment | Deploy the application to the staging Kubernetes environment |
| Performance Validation | Execute k6 tests against the deployed application |
| Rollback | Restore the previous image tag when the performance validation stage fails |

## Performance Validation and Automated Rollback

Performance validation is part of the deployment workflow rather than an independent activity.

The k6 test evaluates application performance against configured thresholds. A failed k6 pipeline stage triggers the rollback workflow.

The rollback implementation consists of three stages:

### 1. RollbackManifest

Uses `mikefarah/yq` to restore the previous image tag in the GitOps application manifest.

```yaml
RollbackManifest:
  stage: rollback
  image: mikefarah/yq:latest
  working_directory: "${{clone_gitops}}"
  commands:
    - TAG="${LAST_TAG}" yq e -i '.spec.source.helm.parameters[0].value = strenv(TAG)' ${{APP_NAME}}/application.yaml
```

### 2. RollbackCommit

Uses Git to commit and push the rollback manifest to the GitOps repository.

The commit identifies the restored image version.

```text
Rollback to ${LAST_TAG}
```

### 3. RollbackKubectlCommands

Uses the configured Kubernetes context to apply the restored application manifest.

The rollback workflow is triggered when the k6 performance validation stage fails.

**Important:** This rollback restores the previous application image configuration. It does not automatically reverse database schema changes or other external state changes.

## Observability Architecture

Datadog provides operational visibility into the application and its supporting infrastructure.

Monitoring focuses on:

- Application availability.
- HTTP request performance.
- Application and container health.
- Kubernetes workload health.
- Synthetic availability checks.
- Performance trends and resource utilization.

## Reliability Objectives

| Objective | Implementation |
|---|---|
| Deployment consistency | Automated Codefresh pipeline |
| Application quality | Automated tests and configured quality checks |
| Performance assurance | k6 performance validation |
| Deployment recovery | Automated rollback to the previous image tag |
| Application observability | Datadog monitoring |
| Availability monitoring | Datadog synthetic tests |
| Configuration management | GitOps repository and Helm |

## Related Documentation

- [SRE Architecture](./README.md)
- [On-Premises Infrastructure Architecture](./On-Premises.md)
- [k6 Performance Testing](../performance/k6.md)
- [Performance Validation](../performance/performance-validation.md)
- [Deployment Rollback](../reliability/deployment-rollback.md)
- [Datadog Monitoring](../observability/datadog.md)
