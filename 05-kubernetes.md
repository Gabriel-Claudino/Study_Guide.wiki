# Kubernetes – Production & Orchestration

This section focuses on Kubernetes concepts, internals, and operational practices commonly discussed in senior DevOps and Infrastructure interviews.

---

## What problem does Kubernetes actually solve?

Kubernetes solves the problem of running and operating distributed applications consistently at scale.

It provides a control plane that continuously reconciles the **desired state** with the **actual state**, handling scheduling, restarts, scaling, and rolling updates automatically.

Rather than scripting behavior, operators declare intent and Kubernetes enforces it.

---

## Walk through what happens from `kubectl apply` to a running pod

1. The manifest is sent to the Kubernetes API server
2. The desired state is validated and stored in etcd
3. The scheduler selects a suitable node
4. The kubelet on that node pulls images and starts containers
5. Readiness probes determine when the pod can receive traffic

Kubernetes continuously reconciles state until the desired configuration is met.

---

## What happens when a pod crashes?

When a container crashes:

- The kubelet detects the failure
- The container is restarted or the pod is recreated, depending on the controller
- Traffic is blocked until readiness probes pass

Failure is expected behavior in Kubernetes and is handled automatically.

---

## What is the difference between liveness and readiness probes?

- **Liveness probes** determine whether a container should be restarted
- **Readiness probes** determine whether a container should receive traffic

Misconfigured probes are a common cause of cascading production failures.

---

## How does Kubernetes scale applications?

Kubernetes supports scaling through:

- **Horizontal Pod Autoscaler (HPA)** for pods
- **Cluster Autoscaler** for nodes

Scaling decisions are driven by metrics and must account for startup time, warm-up behavior, and resource limits.

---

## Why are resource requests and limits important?

Resource requests influence scheduling decisions.

Resource limits protect nodes from resource exhaustion. Without limits, a single container can destabilize an entire node.

Correct resource configuration is essential for cluster stability.

---

## How do you debug a pod that is repeatedly restarting?

A structured debugging approach includes:

- Inspecting events with `kubectl describe`
- Reviewing container logs
- Checking exit codes
- Verifying probe configuration
- Reviewing resource requests and limits

Most issues are configuration-related rather than Kubernetes bugs.

---

## What happens when a Kubernetes node fails?

When a node fails:

- It is marked `NotReady`
- Pods are evicted after a grace period
- Workloads are rescheduled onto healthy nodes

Stateful workloads may require storage reattachment or manual intervention.

Node failure is an expected condition in Kubernetes.

---

## How do you deploy databases on Kubernetes?

Databases require stronger guarantees than stateless workloads.

Common patterns include:

- **StatefulSets** for stable identity
- **PersistentVolumeClaims** for durable storage
- **Headless Services** for stable networking
- **Pod Disruption Budgets** for availability
- Explicit resource requests and limits

Databases on Kubernetes require disciplined operational practices.

---

## What are the risks of running databases on Kubernetes?

Key risks include:

- Storage performance limitations
- Increased operational complexity
- Backup and restore challenges
- Upgrade and migration risk

Running databases on Kubernetes should be a deliberate decision, not a default.

---

## How do you manage configuration and secrets in Kubernetes?

Best practices include:

- ConfigMaps for non-sensitive configuration
- Secrets for sensitive data
- External secret managers when possible
- Least-privilege access via RBAC

Secrets should never be baked into images.

---

## How do you secure Kubernetes clusters?

Security measures include:

- RBAC with least privilege
- NetworkPolicies
- Pod Security Standards
- Image scanning and signing
- Regular patching of nodes and control plane

Kubernetes security is layered and requires defense in depth.

---

## How do you perform safe Kubernetes upgrades?

Safe upgrades involve:

- Testing in lower environments
- Upgrading control plane components first
- Draining nodes gradually
- Monitoring workloads during rollout
- Maintaining rollback plans

Upgrades should be routine, not exceptional events.

---

## What are common Kubernetes anti-patterns?

Common anti-patterns include:

- Running everything as root
- Missing resource requests and limits
- Overloading namespaces
- Treating Kubernetes as a VM scheduler
- Lack of observability

These patterns increase fragility and operational risk.

---

## Summary

Kubernetes provides a powerful abstraction for running distributed systems, but it does not remove operational responsibility.

At a senior level, success with Kubernetes comes from understanding failure modes, enforcing guardrails, and designing for recovery.

---
