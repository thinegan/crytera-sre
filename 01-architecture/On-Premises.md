# On-Premises Office Infrastructure Reliability Architecture

![On-Premises Reliability Architecture](../diagrams/On-Premises-Reliability-Architecture.png)

## Overview

The on-premises office infrastructure provides the Kubernetes environments and supporting services used to run, manage, and monitor application workloads.

The infrastructure uses Kubernetes, Terraform, Codefresh, Argo CD, Calico, MetalLB, Envoy Gateway, Authentik, and Datadog to implement infrastructure automation, GitOps-based deployment management, network connectivity, service exposure, identity management, observability, and operational alerting.

The architecture separates infrastructure provisioning, application delivery, deployment management, networking, and monitoring responsibilities.

The environment operates multiple Kubernetes clusters, with separate responsibilities for platform management, CI/CD execution, and production application workloads.

## Infrastructure Components

| Component | Technology | Responsibility |
|---|---|---|
| Container Orchestration | Kubernetes | Manage application and infrastructure workloads |
| Infrastructure as Code | Terraform | Manage infrastructure and platform configuration |
| Kubernetes Packaging | Helm | Install and manage Kubernetes applications |
| CI/CD | Codefresh | Execute application delivery and deployment pipelines |
| GitOps | Argo CD | Manage Kubernetes application deployment synchronization |
| Networking | Calico | Provide Kubernetes pod networking and network policy capabilities |
| Load Balancing | MetalLB | Provide LoadBalancer IP addresses for Kubernetes services |
| Gateway and Ingress | Envoy Gateway | Manage external HTTP and HTTPS traffic using Kubernetes Gateway API |
| Observability | Datadog | Collect and monitor infrastructure and application telemetry |
| Identity and Access | Authentik | Provide authentication and access management for supported services |
| Secrets Management | Infisical and External Secrets Operator | Manage and synchronize application secrets |

## Kubernetes Cluster Architecture

The on-premises office infrastructure includes multiple Kubernetes environments.

The primary architecture documented here focuses on:

- `stag-eks-baremetal3` – Staging platform services and Argo CD management.
- `stag-eks-baremetal4` – Production Kubernetes environment and Codefresh execution infrastructure.

| Cluster | API Endpoint | Responsibility |
|---|---|---|
| `stag-eks-baremetal3` | `192.168.100.50:6443` | Staging platform services and Argo CD management |
| `stag-eks-baremetal4` | `192.168.100.70:6443` | Production workloads and Codefresh execution infrastructure |

The architecture uses BM3 for centralized Argo CD management and BM4 as the production workload deployment target.

Argo CD running on BM3 manages application deployment synchronization against the target Kubernetes cluster.

Codefresh runtime components operate on BM4 to support CI/CD execution.

### Cluster Architecture

```mermaid
flowchart TB
    GIT["GitOps Repository"]

    subgraph BM3["stag-eks-baremetal3 - Staging / Management"]
        K8S3["Kubernetes Cluster"]
        ARGO["Argo CD"]
        AUTH["Authentik"]
        PLATFORM["Platform Services"]
        K8S3 --- ARGO
        K8S3 --- AUTH
        K8S3 --- PLATFORM
    end

    subgraph BM4["stag-eks-baremetal4 - Production"]
        K8S4["Kubernetes Cluster"]
        CF["Codefresh Runtime"]
        APP["Production Application Workloads"]
        K8S4 --- CF
        K8S4 --- APP
    end

    TF["Terraform"]
    DD["Datadog"]

    GIT --> ARGO
    ARGO -->|"Deployment reconciliation"| K8S4
    CF -->|"CI/CD execution"| K8S4
    TF -->|"Infrastructure and platform configuration"| K8S3
    TF -->|"Infrastructure and platform configuration"| K8S4

    K8S3 --> DD
    K8S4 --> DD
```

The diagram represents the logical responsibilities of the two environments. Terraform, Codefresh, and Argo CD perform different roles in infrastructure management and application delivery.

## Infrastructure Provisioning

Terraform manages infrastructure and platform configuration.

The infrastructure configuration uses providers such as:

- Kubernetes
- Helm
- Kubectl
- AWS
- Infisical

Terraform provides a repeatable way to manage infrastructure resources and platform integrations through version-controlled configuration.

Infrastructure configuration is maintained as code to support reviewable and consistent changes.

### Infrastructure Management Workflow

```mermaid
flowchart LR
    DEV["Engineer"]
    GIT["Infrastructure Git Repository"]
    ATLANTIS["Atlantis"]
    CHECKOV["Checkov Security Scan"]
    PLAN["Terraform Plan"]
    REVIEW["Code Review"]
    APPLY["Terraform Apply"]
    K8S["Kubernetes Infrastructure"]

    DEV --> GIT
    GIT --> ATLANTIS
    ATLANTIS --> CHECKOV
    CHECKOV --> PLAN
    PLAN --> REVIEW
    REVIEW --> APPLY
    APPLY --> K8S
```

Atlantis provides pull-request-based Terraform automation, while Checkov performs Infrastructure as Code security scanning within the Terraform automation environment.

Terraform is used to manage platform resources and configuration. Application deployment remains the responsibility of the CI/CD and GitOps workflows.

## GitOps and Application Deployment

Argo CD provides the GitOps management interface and deployment synchronization.

The Argo CD management interface is hosted on `stag-eks-baremetal3`, while the architecture supports deployment of workloads to `stag-eks-baremetal4`.

The GitOps repository contains the desired Kubernetes application configuration.

### GitOps Deployment Workflow

```mermaid
flowchart TB
    DEV["Developer"]
    APPREPO["Application Source Repository"]
    CF["Codefresh CI/CD"]
    IMAGE["Container Image Registry"]
    GITOPS["GitOps Repository"]
    ARGO["Argo CD on BM3"]
    BM4["Kubernetes BM4"]
    APP["Production Application Workloads"]

    DEV --> APPREPO
    APPREPO --> CF
    CF --> IMAGE
    CF --> GITOPS
    GITOPS --> ARGO
    ARGO --> BM4
    BM4 --> APP
```

The deployment responsibilities are separated:

- Codefresh executes the application build and delivery workflow.
- Container images are published to the configured container registry.
- GitOps deployment configuration is maintained in Git.
- Argo CD monitors the GitOps repository and reconciles the target Kubernetes cluster.
- Kubernetes runs the application workloads.

GitOps configuration is maintained in Git, allowing deployment changes to be version-controlled and reviewed.

Codefresh also executes deployment workflows and interacts with the configured Kubernetes contexts. The exact deployment mechanism depends on the pipeline stage and application configuration.

## Networking Architecture

The Kubernetes environments use Calico, MetalLB, and Envoy Gateway to provide pod connectivity and external service exposure.

NGINX Ingress is not part of this architecture.

### Networking Components

| Component | Responsibility |
|---|---|
| Calico | Kubernetes pod networking and network policy capabilities |
| MetalLB | LoadBalancer service IP allocation |
| Envoy Gateway | Gateway API-based HTTP and HTTPS traffic management |
| Envoy Proxy | Data-plane proxy handling traffic according to the configured gateway resources |
| Authentik | Authentication and identity integration for supported services |

### Network Traffic Flow

The logical external traffic flow is:

```mermaid
flowchart TB
    CLIENT["External Client"]
    LB["MetalLB"]
    GW["Envoy Gateway"]
    PROXY["Envoy Proxy"]
    SVC["Kubernetes Service"]
    POD["Application Pod"]
    CALICO["Calico Pod Networking"]

    CLIENT --> LB
    LB --> GW
    GW --> PROXY
    PROXY --> SVC
    SVC --> POD
    POD --- CALICO
```

MetalLB provides LoadBalancer service IP allocation.

Envoy Gateway manages gateway configuration and traffic routing through Kubernetes Gateway API resources. Envoy Proxy handles the corresponding data-plane traffic.

Calico provides pod networking and network policy capabilities within the Kubernetes environments.

The actual traffic path depends on the deployed Gateway, GatewayClass, HTTPRoute, Service, and LoadBalancer configurations.

## Observability and Monitoring

Datadog provides centralized observability across the Kubernetes environments.

Monitoring covers Kubernetes health, workload status, application availability, and supporting infrastructure.

### Infrastructure Monitoring

The monitoring scope includes:

- Kubernetes node and cluster health.
- Pod Pending states.
- CrashLoopBackOff conditions.
- ImagePullBackOff conditions.
- Container OOMKilled events.
- Container restart activity.
- Argo CD application synchronization status.
- Application availability through synthetic monitoring.
- Infrastructure resource utilization.

### Monitoring and Incident Response Flow

```mermaid
flowchart LR
    K8S["Kubernetes Clusters"]
    ARGO["Argo CD"]
    SYN["Datadog Synthetics"]
    DD["Datadog"]
    PD["PagerDuty"]
    SLACK["Slack"]
    SRE["SRE Team"]

    K8S --> DD
    ARGO --> DD
    SYN --> DD

    DD --> PD
    DD --> SLACK

    PD --> SRE
    SLACK --> SRE
```

Datadog monitors detect operational conditions and route notifications to the configured incident response channels.

PagerDuty provides incident escalation, while Slack supports team notification and communication.

### Infrastructure Health Monitoring

| Monitoring Area | Purpose |
|---|---|
| Kubernetes Nodes | Detect node availability and resource problems |
| Kubernetes Pods | Identify unhealthy or unscheduled workloads |
| Container Restarts | Detect repeated container failures |
| Memory Utilization | Identify resource exhaustion |
| Argo CD Synchronization | Detect GitOps deployment synchronization issues |
| Application Availability | Validate externally accessible services |
| Infrastructure Metrics | Monitor cluster and supporting platform health |

## Identity and Secrets Management

### Authentik

Authentik provides identity and access management for supported infrastructure administration interfaces and applications.

The integration supports centralized authentication where configured.

Authentication is complemented by Kubernetes RBAC and application-specific authorization controls.

### Infisical and External Secrets Operator

Infisical provides external secrets management, while External Secrets Operator integrates external secret stores with Kubernetes workloads.

The logical secret delivery workflow is:

```mermaid
flowchart TB
    INF["Infisical"]
    ESO["External Secrets Operator"]
    K8S["Kubernetes Secret"]
    APP["Application Pod"]

    INF --> ESO
    ESO --> K8S
    K8S --> APP
```

This separates sensitive application configuration from Git-managed deployment manifests.

Access to external secret stores and Kubernetes Secret resources should be restricted to the identities and workloads that require them.

## Infrastructure Reliability Objectives

| Objective | Implementation |
|---|---|
| Infrastructure consistency | Terraform |
| Infrastructure automation | Atlantis |
| IaC security validation | Checkov |
| Workload orchestration | Kubernetes |
| Network connectivity | Calico |
| Service IP allocation | MetalLB |
| Gateway and HTTP routing | Envoy Gateway |
| Deployment management | Argo CD and GitOps |
| CI/CD execution | Codefresh |
| Secrets management | Infisical and External Secrets Operator |
| Identity and access management | Authentik |
| Infrastructure observability | Datadog |
| Failure detection | Kubernetes and Argo CD monitors |
| Incident escalation | PagerDuty |
| Team communication | Slack |

## Reliability and Operational Considerations

The on-premises environment relies on multiple infrastructure and platform components. Their reliability should be monitored independently and as part of the overall application delivery path.

Important operational considerations include:

- Monitor Kubernetes node and control-plane availability.
- Monitor Calico networking health.
- Monitor MetalLB service IP allocation and availability.
- Monitor Envoy Gateway and Envoy Proxy health.
- Validate Gateway API routing and backend service connectivity.
- Monitor Argo CD synchronization and application health.
- Monitor Codefresh runtime availability and pipeline execution.
- Protect Terraform state and infrastructure credentials.
- Review Kubernetes RBAC and service account permissions.
- Monitor secret synchronization through External Secrets Operator.
- Validate application availability independently of Kubernetes pod health.

A healthy Kubernetes cluster does not necessarily mean an application is externally reachable. Gateway routing, load balancing, service endpoints, and application health should therefore be monitored as separate parts of the service path.

## Related Documentation

- [SRE Architecture](./README.md)
- [MailCampdev Application Architecture](./mailcampdev.md)
- [Kubernetes Reliability](../05-reliability/kubernetes.md)
- [GitOps](../05-reliability/gitops.md)
- [Datadog Monitoring](../03-observability/datadog.md)
- [Datadog Monitors](../04-alerting/datadog-monitors.md)
- [PagerDuty](../04-alerting/pagerduty.md)

## Architecture Principle

The on-premises infrastructure is designed around separation of responsibilities, controlled infrastructure changes, declarative application deployment, and centralized observability.

Terraform and Atlantis provide infrastructure change management. Kubernetes provides the workload platform. Calico, MetalLB, and Envoy Gateway provide networking and service exposure. Codefresh and Argo CD support application delivery and GitOps reconciliation.

Datadog, PagerDuty, and Slack provide the monitoring and incident notification capabilities needed to maintain operational visibility.

**Infrastructure reliability depends on the health of the complete service path: infrastructure, networking, gateway, deployment platform, and application workloads.**
