# 06. Security, RBAC, Helm & CI/CD — Interview Q&A

[← Back to Interview Index](./README.md)

---

### Q1. What is Authentication vs Authorization in Kubernetes?
**Answer:**
- **Authentication:** *"Who are you?"* (Checks certificates, tokens, cloud IAM, or OIDC.)
- **Authorization:** *"What are you allowed to do?"* (Usually checked by **RBAC** — can you read/delete Pods in `prod`?)

---

### Q2. What is RBAC and what are its 4 main objects?
**Answer:**  
**RBAC (Role-Based Access Control)** controls who can access which Kubernetes resources and what actions (`get`, `list`, `create`, `delete`, etc.) they can perform.
1. **`Role`:** Permissions inside **one namespace**.
2. **`ClusterRole`:** Permissions across **the whole cluster** (or cluster-scoped objects like Nodes).
3. **`RoleBinding`:** Gives a `Role` (or `ClusterRole`) to a user/group/ServiceAccount inside **one namespace**.
4. **`ClusterRoleBinding`:** Gives a `ClusterRole` across **all namespaces**.

---

### Q3. How do you check if a user or ServiceAccount has permission to do something?
**Answer:**
```bash
kubectl auth can-i delete pods -n prod --as=alice
kubectl auth can-i get secrets -n prod --as=system:serviceaccount:prod:my-sa
```

---

### Q4. What is a `ServiceAccount`?
**Answer:**  
A **ServiceAccount** is an **identity for Pods/apps** (not humans) when they need to talk to the Kubernetes API Server.  
**Best practice:** Give every app its own ServiceAccount with **only** the permissions it needs (**least privilege**). Don't use the `default` ServiceAccount with broad permissions.

---

### Q5. What is `SecurityContext`?
**Answer:**  
`SecurityContext` defines **security rules** for a Pod or container, such as:
- `runAsNonRoot: true` (don't run as root user!)
- `readOnlyRootFilesystem: true` (block file edits inside container)
- `allowPrivilegeEscalation: false`
- `capabilities.drop: ["ALL"]` (remove dangerous Linux powers)

---

### Q6. What are Pod Security Standards (PSS)?
**Answer:**  
Kubernetes built-in security profiles (replaced the old `PodSecurityPolicy`):
1. **`Privileged`:** No restrictions (for system components).
2. **`Baseline`:** Blocks known dangerous settings.
3. **`Restricted`:** Strictest — requires non-root, dropped capabilities, no privilege escalation. (Recommended for production apps.)

---

### Q7. What is an Admission Controller?
**Answer:**  
An **Admission Controller** intercepts every request to the API Server **after** authentication & authorization, right **before** it is saved in `etcd`.
- **Mutating:** Can *change* the YAML (e.g., inject an Istio sidecar).
- **Validating:** Can *accept or reject* the YAML (e.g., **OPA Gatekeeper** or **Kyverno** blocking images without tags or Pods running as root).

---

### Q8. What are top 5 Kubernetes security best practices?
**Answer:**
1. Follow **least-privilege RBAC** (no unnecessary `cluster-admin`).
2. Run containers as **non-root** with minimal images (like Alpine/Distroless) and scan images for vulnerabilities (e.g., **Trivy**).
3. Use **NetworkPolicies** to block unwanted Pod traffic.
4. Keep **Secrets encrypted** (use Vault / External Secrets / etcd encryption).
5. Keep Kubernetes and Nodes **updated/patched** regularly.

---

### Q9. What is Helm and why do we use it?
**Answer:**  
**Helm** is the **package manager for Kubernetes** (like `apt`, `yum`, or `npm`).  
Instead of copying and editing 10 YAML files for `dev`, `staging`, and `prod`, Helm lets you bundle them into one reusable **Chart** with customizable `values.yaml` files.

---

### Q10. Explain Helm Chart, Release, Repository, and Values.
**Answer:**
- **Chart:** The template package (Deployments, Services, Ingress YAMLs).
- **Values (`values.yaml`):** The settings you plug into the template (image tag, replicas, domain).
- **Release:** One **installed copy** of a Chart running in your cluster.
- **Repository:** Place where Charts are stored and shared (like Docker Hub for charts).

---

### Q11. What are the most common Helm commands?
**Answer:**
```bash
helm install my-app ./chart -f values-prod.yaml   # Install
helm upgrade --install my-app ./chart             # Install or upgrade
helm list -A                                      # Show all releases
helm template my-app ./chart                      # Preview final YAML locally
helm rollback my-app 1                            # Roll back to revision 1
helm uninstall my-app                             # Remove release
```

---

### Q12. What is the difference between Helm and Kustomize?
**Answer:**
- **Helm:** Uses **templates** (`{{ .Values.replicas }}`), packages apps, and tracks release history/rollbacks.
- **Kustomize:** Uses **plain YAML + overlays/patches** (no templating syntax) and is built right into `kubectl apply -k`.

---

### Q13. What is GitOps?
**Answer:**  
**GitOps** means **Git is the single source of truth** for your cluster.  
You push YAML/Helm changes to Git; a tool inside the cluster (like **ArgoCD** or **Flux**) watches the repo and **automatically syncs** the cluster to match Git. If someone edits the cluster manually, GitOps detects drift and fixes it.

---

### Q14. What is the difference between CI and CD in Kubernetes?
**Answer:**
- **CI (Continuous Integration):** Run tests, build the Docker image, scan it, and push it to a registry (e.g., GitHub Actions, Jenkins, GitLab CI).
- **CD (Continuous Delivery/Deployment):** Update the image tag in Kubernetes YAML/Helm and deploy it to the cluster (e.g., **ArgoCD**, Flux, Helm).

---

### Q15. How do Monitoring and Logging differ?
**Answer:**
- **Monitoring (Metrics):** *Numbers over time* — CPU, RAM, error rate, request speed (e.g., **Prometheus + Grafana**). Helps you get **alerts**.
- **Logging:** *Text records of events* — stack traces, app messages (e.g., **Fluent Bit / Promtail + Loki or Elasticsearch/Kibana**). Helps you find **why** something failed.

---

### Q16. What is Prometheus and Grafana?
**Answer:**
- **Prometheus:** Scrapes and stores **metrics** (time-series database) and triggers alerts via **Alertmanager**.
- **Grafana:** Connects to Prometheus (and Loki) to show beautiful **dashboards and graphs**.

---

### Q17. What is `metrics-server` vs Prometheus?
**Answer:**
- **`metrics-server`:** Lightweight, stores only short-term live CPU/RAM metrics in memory. Used for **`kubectl top`** and **HPA**.
- **Prometheus:** Full monitoring database with history, custom app metrics, graphs, and alerting.

---

### Q18. What is a Service Mesh (like Istio or Linkerd)?
**Answer:**  
A **Service Mesh** adds a smart proxy sidecar (like Envoy) next to your Pods to handle:
- **mTLS** (automatic encrypted Pod-to-Pod traffic)
- **Traffic shifting** (canary releases, retries, timeouts)
- **Observability** (traces, latency metrics)  
— all without changing your app code.

---

### Q19. What is a CRD (CustomResourceDefinition) and an Operator?
**Answer:**
- **CRD:** Lets you **create your own custom Kubernetes resource type** (e.g., `kind: Database` or `kind: Certificate`).
- **Operator:** A custom controller that watches those CRDs and automates complex human tasks — like database backups, failovers, and upgrades (e.g., Cert-Manager, Prometheus Operator).

---

### Q20. What does `kubectl top` do?
**Answer:**  
Shows live **CPU and Memory usage** of Nodes (`kubectl top nodes`) and Pods (`kubectl top pods`). Requires `metrics-server` to be running.

---

*[← 05. Scheduling, Resources & Scaling](./05-scheduling-resources-scaling.md) | [Next: 07. Troubleshooting & Scenarios →](./07-troubleshooting-and-scenarios.md)*
