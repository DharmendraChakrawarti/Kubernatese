# Kubernetes Interview Questions & Answers (Easy Language)

A simple, interview-ready Kubernetes Q&A guide written in **easy English** with short answers, real-life analogies, and quick commands you can remember and explain clearly.

---

## Topic Files

| # | Topic | File | Questions Covered |
|---|-------|------|-------------------|
| 01 | **Basics & Architecture** | [01-basics-and-architecture.md](./01-basics-and-architecture.md) | What is Kubernetes, Docker vs K8s, Control Plane, Worker Node, etcd, Scheduler, kubelet, kube-proxy |
| 02 | **Pods & Workloads** | [02-pods-and-workloads.md](./02-pods-and-workloads.md) | Pods, Init/Sidecar containers, Probes, Deployment, ReplicaSet, StatefulSet, DaemonSet, Job, CronJob |
| 03 | **Services, Networking & Ingress** | [03-services-networking-ingress.md](./03-services-networking-ingress.md) | ClusterIP, NodePort, LoadBalancer, Headless Service, DNS, Ingress, NetworkPolicy, CNI |
| 04 | **Storage, ConfigMaps & Secrets** | [04-storage-config-secrets.md](./04-storage-config-secrets.md) | Volumes, PV, PVC, StorageClass, Access Modes, Reclaim Policy, ConfigMap vs Secret |
| 05 | **Scheduling, Resources & Scaling** | [05-scheduling-resources-scaling.md](./05-scheduling-resources-scaling.md) | Namespaces, Requests & Limits, QoS, Affinity, Taints & Tolerations, Cordon/Drain, HPA/VPA, PDB |
| 06 | **Security, RBAC, Helm & CI/CD** | [06-security-rbac-helm-cicd.md](./06-security-rbac-helm-cicd.md) | RBAC, ServiceAccount, SecurityContext, Helm, GitOps, ArgoCD, Monitoring & Logging |
| 07 | **Troubleshooting & Scenarios** | [07-troubleshooting-and-scenarios.md](./07-troubleshooting-and-scenarios.md) | CrashLoopBackOff, ImagePullBackOff, Pending, OOMKilled, DNS, Node NotReady, 502/503, etcd backup |

---

## Quick Tips for Answering in Interviews

1. **Start with a 1-line simple definition** — e.g., *"A Service gives a fixed IP and DNS name to a group of Pods."*
2. **Add a real-life example or use case** — e.g., *"We use a StatefulSet for databases like MySQL, and a Deployment for stateless web apps."*
3. **Mention one useful command** — e.g., `kubectl describe pod <name>` or `kubectl logs <name> --previous`.
4. **Be honest if you don't know** — explain how you would debug or check docs instead of guessing.

---

## Related Guides

- [Study Notes](../notes/01-introduction.md) — full beginner-to-advanced Kubernetes modules (`01`–`18`)
- [Troubleshooting Guide](../troubleshooting/notes.md) — detailed step-by-step fixes (`01`–`12`)
