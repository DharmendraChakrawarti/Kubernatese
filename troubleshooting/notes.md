# Kubernetes Troubleshooting Guide – Master Index

A comprehensive, example-driven reference for common Kubernetes issues.  
Each topic has its own detailed file with **symptoms, causes, exact YAML examples, and step-by-step resolutions**.

---

## Topic Files

| # | Topic | File | What's Covered |
|---|-------|------|----------------|
| 01 | **Pod Issues** | [01-pod-issues.md](./01-pod-issues.md) | CrashLoopBackOff, ImagePullBackOff, Pending, OOMKilled, Stuck Terminating, CreateContainerConfigError, RunContainerError, Init container failures |
| 02 | **Service & Networking** | [02-service-networking.md](./02-service-networking.md) | No Endpoints, ClusterIP access, pod-to-pod connectivity, port mismatches, NetworkPolicy debugging |
| 03 | **Storage & Volumes** | [03-storage-volumes.md](./03-storage-volumes.md) | PVC Pending, Permission Denied, Multi-Attach errors, dynamic provisioning failures |
| 04 | **Node Issues** | [04-node-issues.md](./04-node-issues.md) | NotReady, Disk/Memory Pressure, Taints, node draining, kubelet crashes |
| 05 | **Deployment & Scaling** | [05-deployment-scaling.md](./05-deployment-scaling.md) | Rollout stuck, HPA not scaling, rolling update downtime, replica mismatches |
| 06 | **RBAC & Security** | [06-rbac-security.md](./06-rbac-security.md) | Forbidden errors, ServiceAccount tokens, PodSecurityPolicy/Standards, SecurityContext |
| 07 | **DNS Issues** | [07-dns-issues.md](./07-dns-issues.md) | CoreDNS failures, internal/external resolution, ndots tuning, custom DNS |
| 08 | **Cluster-Level Issues** | [08-cluster-issues.md](./08-cluster-issues.md) | etcd problems, API server down, certificate expiry, control plane recovery |
| 09 | **Helm Issues** | [09-helm-issues.md](./09-helm-issues.md) | Install/Upgrade failures, stuck releases, values debugging, chart templating |
| 10 | **Ingress Issues** | [10-ingress-issues.md](./10-ingress-issues.md) | 404/502 errors, TLS/HTTPS, path routing, ingress controller debugging |
| 11 | **Logging & Monitoring** | [11-logging-monitoring.md](./11-logging-monitoring.md) | Empty logs, Metrics Server, Prometheus/Grafana setup issues |
| 12 | **Debugging Commands** | [12-debugging-commands.md](./12-debugging-commands.md) | Cheat sheet of all essential kubectl debugging commands with examples |

---

## Quick Troubleshooting Flowchart

```
Pod not running?
│
├─ Status: Pending
│  ├─ "Insufficient cpu/memory"     → See 01-pod-issues.md § 1.3
│  ├─ "no PV to bind"              → See 03-storage-volumes.md § 3.1
│  └─ "node selector mismatch"     → See 04-node-issues.md § 4.3
│
├─ Status: CrashLoopBackOff
│  ├─ App error in logs             → See 01-pod-issues.md § 1.1
│  ├─ Missing ConfigMap/Secret      → See 01-pod-issues.md § 1.6
│  └─ Probe failing                 → See 01-pod-issues.md § 1.1 (probes)
│
├─ Status: ImagePullBackOff
│  ├─ Wrong image/tag               → See 01-pod-issues.md § 1.2
│  └─ Private registry auth         → See 01-pod-issues.md § 1.2
│
├─ Status: Running but unreachable
│  ├─ Service has no endpoints       → See 02-service-networking.md § 2.1
│  ├─ NetworkPolicy blocking         → See 02-service-networking.md § 2.3
│  └─ DNS not resolving              → See 07-dns-issues.md § 7.1
│
└─ Cluster-wide problems
   ├─ API server unreachable         → See 08-cluster-issues.md § 8.2
   ├─ Certificate expired            → See 08-cluster-issues.md § 8.3
   └─ Node NotReady                  → See 04-node-issues.md § 4.1
```

---

*Last updated: 2026-10-31*
