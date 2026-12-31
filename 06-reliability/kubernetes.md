# Kubernetes Reliability

![Kubernetes Reliability](../diagrams/kubernetes-overview.png)

Kubernetes provides the container orchestration platform for the Crytera on-premises office infrastructure and staging environments.

It manages application workloads, scheduling, networking, service discovery, and workload recovery.

This document describes the Kubernetes architecture and reliability practices used across the bare-metal environments.

## Objectives

- Maintain healthy application workloads.
- Improve workload availability and recovery.
- Monitor pod scheduling and container failures.
- Maintain reliable cluster networking.
- Manage application resource requirements.
- Detect infrastructure and workload degradation.

## Kubernetes Environments

The current environment includes multiple bare-metal Kubernetes clusters.

| Cluster | API endpoint | Kubernetes version | Purpose |
|---|---|---|---|
| `stag-eks-baremetal3` | `192.168.100.50:6443` | v1.33.8 | Main staging and platform-management cluster. |
| `stag-eks-baremetal4` | `192.168.100.70:6443` | v1.37.0 | Production cluster, Codefresh execution and application deployment target. |

The main staging cluster uses Calico v3.31.3 for networking.

Cluster versions and endpoint details should be reviewed as part of regular platform maintenance.

## Cluster Architecture

### stag-eks-baremetal3

The BM3 cluster is the main staging and platform-management environment.

Key components include:

- Kubernetes control plane and worker nodes.
- Calico networking.
- MetalLB for LoadBalancer services.
- Envoy Gateway for external application traffic routing.
- Datadog monitoring.
- Authentik authentication.
- ArgoCD for GitOps management.

ArgoCD is exposed through:

```text
stag-eks-baremetal3-argocd.crytera.com
```

The ArgoCD installation uses Helm chart version 8.1.4, with Dex disabled and Authentik used for authentication.

### stag-eks-baremetal4

BM4 provides the production Kubernetes environment, Codefresh execution environment and application deployment target.

API endpoint:

```text
192.168.100.70:6443
```

The deployment workflow uses the configured Kubernetes context to target the intended cluster.

ArgoCD remote-cluster registration and reconciliation behavior should be documented according to the actual live configuration.

## Networking

The Kubernetes environments use several networking components to provide pod connectivity, service discovery and external application access.

| Component | Responsibility |
|---|---|
| Calico | Pod networking and network policy capabilities. |
| MetalLB | LoadBalancer IP allocation for bare-metal Kubernetes services. |
| Envoy Gateway | External HTTP and HTTPS traffic routing using Kubernetes Gateway API resources. |
| Kubernetes Services | Internal service discovery and workload access. |

### Calico

Calico provides Kubernetes networking and network policy functionality.

The main staging cluster uses Calico v3.31.3.

Reliable networking requires monitoring:

- Node connectivity.
- Pod-to-pod communication.
- Service connectivity.
- Network policy behavior.
- IP address allocation.
- Network plugin health.

### MetalLB

MetalLB provides LoadBalancer service support in the bare-metal environment.

The BM1 environment has a configured address pool:

```text
10.10.1.130-10.10.1.139
```

Other cluster address pools should be maintained according to their respective MetalLB configurations.

### Envoy Gateway

Envoy Gateway provides external HTTP and HTTPS traffic routing for Kubernetes applications and platform services.

It implements the Kubernetes Gateway API and uses Envoy as the data-plane proxy for processing incoming traffic.

Gateway API resources provide a structured approach to configuring traffic routing and application exposure.

Reliability depends on:

- Healthy Envoy Gateway controller components.
- Healthy Envoy proxy data-plane instances.
- Correct GatewayClass and Gateway configuration.
- Valid HTTPRoute and other supported route configurations.
- Correct listener and hostname configuration.
- Valid TLS certificates and termination configuration.
- Backend service and endpoint availability.
- DNS resolution.
- LoadBalancer IP allocation.
- Network connectivity between the gateway and backend workloads.

Gateway API resources and Envoy Gateway configuration should be reviewed during application deployment and infrastructure changes.

## Workload Reliability

Kubernetes workload health should be monitored continuously.

Important conditions include:

| Condition | Meaning | Operational concern |
|---|---|---|
| Pending | Pod cannot complete scheduling or startup prerequisites. | Resource capacity, scheduling constraints, or storage. |
| CrashLoopBackOff | Container repeatedly fails and restarts. | Application startup or runtime failures. |
| ImagePullBackOff | Container image cannot be retrieved. | Registry access, image tag, or authentication. |
| OOMKilled | Container was terminated due to memory exhaustion. | Memory limits, application behavior, or workload demand. |
| NotReady | Pod is not ready to receive traffic. | Application health or dependency availability. |

These conditions should be correlated with Kubernetes events, container logs, and Datadog metrics during investigation.

## Resource Management

Application workloads should define appropriate resource requests and limits.

- CPU requests help Kubernetes schedule workloads.
- Memory requests reserve capacity for scheduling decisions.
- CPU limits constrain CPU consumption.
- Memory limits establish the container memory boundary.

Incorrect resource allocation can cause scheduling failures, throttling, or OOMKilled events.

Resource settings should be reviewed using actual application usage and load-test results.

## Health Probes

Kubernetes health probes help determine whether an application is ready to serve traffic and whether it should be restarted.

| Probe | Purpose |
|---|---|
| Startup probe | Allows an application time to initialize. |
| Readiness probe | Determines whether a pod should receive traffic. |
| Liveness probe | Detects an unhealthy application process that may require restarting. |

Probe configuration should reflect application startup and recovery behavior. Overly aggressive probes can cause unnecessary restarts.

## Observability and Alerting

Datadog provides visibility into Kubernetes metrics and workload health.

The monitoring strategy includes:

- Pending pods.
- CrashLoopBackOff.
- ImagePullBackOff.
- OOMKilled events.
- Node and cluster health.
- Application performance.
- Envoy Gateway controller health.
- Envoy proxy availability.
- Gateway and route configuration health.
- Application backend connectivity.

See:

- [Datadog Observability](../observability/datadog.md)
- [Datadog Monitors](../alerting/datadog-monitors.md)

## Operational Commands

Useful commands for Kubernetes reliability investigations:

```bash
# List nodes
kubectl get nodes -o wide

# List pods across namespaces
kubectl get pods -A

# Identify unhealthy pods
kubectl get pods -A | grep -v Running

# Inspect pod details and events
kubectl describe pod <pod-name> -n <namespace>

# Review namespace events
kubectl get events -n <namespace> --sort-by=.lastTimestamp

# Review container logs
kubectl logs <pod-name> -n <namespace>

# Review previous container logs after a restart
kubectl logs <pod-name> -n <namespace> --previous

# Review resource utilization
kubectl top nodes
kubectl top pods -A

# Inspect Gateway API resources
kubectl get gatewayclass
kubectl get gateways -A
kubectl get httproutes -A

# Inspect Gateway API resource details
kubectl describe gateway <gateway-name> -n <namespace>
kubectl describe httproute <route-name> -n <namespace>
```

Use the appropriate Kubernetes context before executing commands against a cluster.

## Reliability Recommendations

- Maintain sufficient node capacity for application workloads.
- Define resource requests and limits.
- Configure appropriate health probes.
- Monitor pod and node conditions.
- Maintain reliable storage and networking.
- Monitor Envoy Gateway controller and proxy health.
- Validate Gateway API resources and route configuration.
- Maintain reliable TLS certificate management.
- Review Kubernetes version and component upgrades.
- Test application recovery behavior.
- Document operational procedures for recurring failures.

## Related Documentation

- [Reliability Overview](README.md)
- [GitOps](gitops.md)
- [Deployment Rollback](deployment-rollback.md)
- [Datadog Monitors](../alerting/datadog-monitors.md)
- [Runbooks](../operations/runbooks.md)
