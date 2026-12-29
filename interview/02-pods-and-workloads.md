# 02. Pods & Workloads — Interview Q&A

[← Back to Interview Index](./README.md)

---

### Q1. What is a Pod in Kubernetes?
**Answer:**  
A **Pod** is the **smallest unit** you can create and manage in Kubernetes.  
It wraps one or more containers that live together on the same Node. Containers inside the same Pod share:
- The **same IP address** and port space (they can talk using `localhost`)
- The **same storage volumes**

---

### Q2. Why doesn't Kubernetes run containers directly? Why use Pods?
**Answer:**  
A Pod gives a wrapper around containers so Kubernetes can:
- Run a main app container alongside helper containers (like log shippers or proxies)
- Share network (`localhost`) and storage easily between them
- Manage all of them together as one unit (start, stop, move, restart).

---

### Q3. Can we run multiple containers in one Pod? When should we?
**Answer:**  
**Yes**, but only when they are **tightly coupled** and must always scale and die together.  
**Good examples:**
- A **log shipper** (Fluent Bit) reading logs from the main app
- A **service mesh proxy** (Envoy/Istio) sitting next to the app
- An **init container** setting up configs before the app starts

**Bad example:** Putting a backend API and a database in the same Pod (they should scale separately!).

---

### Q4. What is an Init Container?
**Answer:**  
An **Init Container** runs **before** the main app container starts. It must finish successfully before the next init container or main container begins.  
**Common uses:**
- Waiting for a database Service to become ready
- Downloading config files or running database migrations
- Setting folder permissions on a volume.

---

### Q5. What is a Sidecar Container?
**Answer:**  
A **Sidecar Container** runs **alongside** the main app container inside the same Pod to add extra features without changing app code — like log collection, metrics export, or SSL proxy.

---

### Q6. What are the Pod lifecycle phases?
**Answer:**
1. **Pending:** Accepted by cluster, waiting to be scheduled or pulling images.
2. **Running:** Assigned to a Node and at least one container is running/restarting.
3. **Succeeded:** All containers finished cleanly (exit code `0`) — common for Jobs.
4. **Failed:** All containers stopped, and at least one failed (non-zero exit code).
5. **Unknown:** Cluster lost connection to the Node's kubelet.

---

### Q7. What is a Static Pod?
**Answer:**  
A **Static Pod** is managed directly by the **kubelet** on a single Node — **not** by the API Server.  
Its YAML file sits in a folder on the Node (usually `/etc/kubernetes/manifests/`).  
**Example:** Control Plane components (`kube-apiserver`, `etcd`, `kube-scheduler`, `kube-controller-manager`) in a `kubeadm` cluster run as Static Pods.

---

### Q8. What is the difference between a Pod and a Deployment?
**Answer:**
- If a **standalone Pod** dies or its Node crashes, it is **gone forever**.
- A **Deployment** manages Pods through a ReplicaSet. It keeps the desired count running, restarts dead Pods, and supports **rolling updates** and **rollbacks**.  
In real life, almost never create bare Pods — use a Deployment.

---

### Q9. What is a ReplicaSet?
**Answer:**  
A **ReplicaSet** makes sure a fixed number of identical Pods are always running.  
Usually, you don't create ReplicaSets directly — a **Deployment** creates and manages them for you.

---

### Q10. Why do we use Deployment instead of ReplicaSet directly?
**Answer:**  
Because a Deployment adds features on top of ReplicaSet:
- **Rolling updates** (zero-downtime version upgrades)
- **Rollback** to an older version in one command (`kubectl rollout undo`)
- **Pause and resume** rollouts
- Keeps revision history automatically.

---

### Q11. What is a StatefulSet and when do you use it?
**Answer:**  
A **StatefulSet** is for **stateful apps** like databases (**MySQL, PostgreSQL, MongoDB, Kafka, Redis**).  
Unlike a Deployment, a StatefulSet gives every Pod:
1. A **fixed, predictable name** (`db-0`, `db-1`, `db-2`)
2. A **stable DNS name**
3. Its **own dedicated persistent storage (PVC)** that stays attached even after restart
4. **Ordered** startup, scaling, and shutdown (`0 → 1 → 2`, stop `2 → 1 → 0`).

---

### Q12. Deployment vs StatefulSet — quick summary?
**Answer:**
| Deployment | StatefulSet |
|------------|-------------|
| Stateless apps (web, APIs) | Stateful apps (databases, queues) |
| Random Pod names (`web-7d9f`) | Ordered names (`db-0`, `db-1`) |
| Shared or no storage | Dedicated PVC per Pod |
| Starts/stops in any order | Starts/stops in strict order |

---

### Q13. What is a DaemonSet? Give examples.
**Answer:**  
A **DaemonSet** ensures **exactly one copy of a Pod runs on every Node** (or matching nodes). When you add a new Node to the cluster, the Pod starts there automatically.  
**Common examples:**
- Log collectors (**Fluentd, Promtail**)
- Monitoring agents (**Node Exporter, Datadog agent**)
- Networking plugins (**Calico, Flannel**).

---

### Q14. What is the difference between a Job and a CronJob?
**Answer:**
- **Job:** Runs a task **once** until it finishes successfully (e.g., data migration, one-time report).
- **CronJob:** Runs a Job on a **schedule** using cron format (e.g., database backup every night at 2 AM).

---

### Q15. Explain the three types of Probes in Kubernetes.
**Answer:**
1. **Liveness Probe:** *"Is the app still alive?"* — If it fails, Kubernetes **restarts** the container.
2. **Readiness Probe:** *"Is the app ready to take traffic?"* — If it fails, Kubernetes **removes** the Pod from the Service (stops sending traffic), but does **not** restart it.
3. **Startup Probe:** *"Has a slow app finished starting?"* — Disables liveness/readiness checks until the app starts properly, so slow apps don't get killed too early.

---

### Q16. What is the difference between Liveness and Readiness Probe?
**Answer:**
- **Liveness fails** → **Restart** the container.
- **Readiness fails** → **Stop sending traffic** to that Pod (keep it running).

**Easy tip:** Liveness = *alive?* | Readiness = *ready for users?*

---

### Q17. What are the Deployment update strategies?
**Answer:**
1. **RollingUpdate (default):** Replaces old Pods with new Pods **slowly, a few at a time**. Zero downtime.
2. **Recreate:** **Kills all old Pods first**, then creates new Pods. Causes brief downtime (useful when old and new versions cannot run together).

---

### Q18. What are `maxSurge` and `maxUnavailable`?
**Answer:**  
They control speed and safety during a RollingUpdate:
- **`maxSurge`:** How many **extra** Pods above the desired count can run during the update.
- **`maxUnavailable`:** How many Pods are allowed to be **down** during the update.

For zero downtime: set `maxUnavailable: 0` and `maxSurge: 1` (or `25%`).

---

### Q19. How do you roll back a bad Deployment?
**Answer:**
```bash
# Check rollout history
kubectl rollout history deployment/my-app

# Roll back to the previous version
kubectl rollout undo deployment/my-app

# Roll back to a specific revision
kubectl rollout undo deployment/my-app --to-revision=2
```

---

### Q20. What are Blue-Green and Canary deployments?
**Answer:**
- **Blue-Green:** Run old version (**Blue**) and new version (**Green**) side by side. Once Green is tested, switch **100% traffic** to Green. Easy rollback by switching back.
- **Canary:** Send a **small % of traffic** (e.g., 5–10%) to the new version first. If there are no errors, gradually increase to 100%.

---

### Q21. What is `imagePullPolicy` and what are its values?
**Answer:**  
It tells Kubernetes when to download the container image:
- **`Always`:** Pulls the image every time a Pod starts (default for `:latest` tag).
- **`IfNotPresent`:** Pulls only if the image isn't already on the Node (default for fixed tags like `:1.2`).
- **`Never`:** Never pulls; uses only a local image on the Node.

---

### Q22. What happens when a Pod is deleted? (Graceful Shutdown)
**Answer:**
1. Pod is marked `Terminating` and **removed from Service endpoints** (no new traffic).
2. Kubernetes runs the **`preStop` hook** (if configured).
3. Kubernetes sends **`SIGTERM`** so the app can finish current requests cleanly.
4. It waits up to `terminationGracePeriodSeconds` (default **30 seconds**).
5. If the app is still running after 30s, Kubernetes sends **`SIGKILL`** to force stop it.

---

*[← 01. Basics & Architecture](./01-basics-and-architecture.md) | [Next: 03. Services, Networking & Ingress →](./03-services-networking-ingress.md)*
