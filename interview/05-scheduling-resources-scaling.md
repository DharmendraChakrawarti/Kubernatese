# 05. Scheduling, Resources & Scaling — Interview Q&A

[← Back to Interview Index](./README.md)

---

### Q1. What is a Namespace in Kubernetes?
**Answer:**  
A **Namespace** is a **virtual folder** inside a cluster used to organize and separate resources — for example by environment (`dev`, `staging`, `prod`) or by team (`frontend`, `backend`).  
Default namespaces: `default`, `kube-system`, `kube-public`, `kube-node-lease`.

---

### Q2. Name some Kubernetes objects that are NOT namespaced (cluster-scoped).
**Answer:**  
`Nodes`, `PersistentVolumes (PV)`, `StorageClasses`, `Namespaces`, `ClusterRoles`, `ClusterRoleBindings`, `CustomResourceDefinitions (CRDs)`.

---

### Q3. What is the difference between Resource `requests` and `limits`?
**Answer:**
- **`requests`:** The **minimum** CPU/RAM a container needs. The **Scheduler** uses this to pick a Node with enough free space.
- **`limits`:** The **maximum** CPU/RAM a container is allowed to use.

**What happens when a container hits its limit?**
- **CPU limit reached:** Container is **throttled** (slowed down, **not** killed).
- **Memory limit reached:** Container is **killed** with **`OOMKilled`** (exit code `137`).

---

### Q4. What are the 3 QoS (Quality of Service) classes?
**Answer:**  
When a Node runs low on memory, Kubernetes uses QoS to decide which Pods to kill first:
1. **Guaranteed (safest):** Every container has `requests == limits` for both CPU and Memory.
2. **Burstable (middle):** At least one container has a request or limit set, and they aren't equal.
3. **BestEffort (killed first):** No requests or limits set at all.

---

### Q5. What is the difference between `ResourceQuota` and `LimitRange`?
**Answer:**
- **`ResourceQuota`:** Sets a **total cap for the whole namespace** (e.g., max 10 Pods, max 4 CPU total).
- **`LimitRange`:** Sets **default and min/max values for each individual Pod/Container** inside a namespace (e.g., every container gets `256Mi` memory if the developer forgets to specify it).

---

### Q6. How does the `kube-scheduler` pick a Node for a Pod?
**Answer:**  
In two quick steps:
1. **Filtering:** Removes Nodes that *cannot* run the Pod (not enough CPU/RAM, wrong label, untolerated taint, cordoned).
2. **Scoring:** Gives remaining Nodes a score and picks the **highest-scoring** Node.

---

### Q7. What is `nodeSelector` vs `nodeAffinity`?
**Answer:**
- **`nodeSelector`:** The **simple** way — exact key-value match only (e.g., `disktype: ssd`).
- **`nodeAffinity`:** The **advanced** way — supports rules like `In`, `NotIn`, `Exists`, plus:
  - **Hard rule** (`requiredDuringScheduling...`): *Must* match, else Pod stays `Pending`.
  - **Soft rule** (`preferredDuringScheduling...`): *Prefer* matching Node, but run elsewhere if needed.

---

### Q8. What is Pod Affinity vs Pod Anti-Affinity?
**Answer:**
- **Pod Affinity:** *"Run my Pod **close to** another Pod"* (e.g., web app on the same Node/AZ as its cache for lower latency).
- **Pod Anti-Affinity:** *"Keep my Pods **apart from** each other"* (e.g., spread replicas across different Nodes/AZs for high availability).

---

### Q9. What are Taints and Tolerations?
**Answer:**
- **Taint (placed on a Node):** A *"Keep Out"* sign that stops regular Pods from running on that Node.
- **Toleration (placed on a Pod):** A *"Permission Pass"* that allows a Pod to run on a tainted Node.

**Easy analogy:** A tainted Node is a **VIP room**; a toleration is the **VIP ticket**. *(Note: A toleration allows a Pod to enter, it does NOT force it there — combine with Affinity to force placement.)*

---

### Q10. What are the 3 Taint effects?
**Answer:**
1. **`NoSchedule`:** New Pods without toleration won't be scheduled here. Existing Pods keep running.
2. **`PreferNoSchedule`:** Scheduler *tries* to avoid this Node, but may use it if no other Node is free.
3. **`NoExecute`:** New Pods can't schedule **AND** existing Pods without toleration get **evicted** immediately.

---

### Q11. What is the difference between `cordon`, `drain`, and `uncordon`?
**Answer:**
- **`kubectl cordon <node>`:** Marks the Node as **unschedulable** (no *new* Pods). Existing Pods keep running.
- **`kubectl drain <node>`:** Cordons the Node **and safely evicts** all existing Pods (ignoring DaemonSets) so you can do maintenance/upgrades.
- **`kubectl uncordon <node>`:** Marks the Node ready again to accept new Pods.

---

### Q12. What is a `nodeName`?
**Answer:**  
Setting `spec.nodeName: worker-1` skips the Scheduler completely and forces the Pod straight onto that exact Node. Usually only used for debugging or system components.

---

### Q13. What is **HPA** (Horizontal Pod Autoscaler)?
**Answer:**  
**HPA** automatically **adds or removes Pod replicas** based on load (like CPU, memory, or custom metrics).  
For example: *"Keep CPU around 70%; scale between 2 and 10 Pods."*  
**Requirement:** **Metrics Server** must be installed (for CPU/memory metrics) and Pods must have **`requests`** set.

---

### Q14. What is **VPA** (Vertical Pod Autoscaler)?
**Answer:**  
**VPA** adjusts the **CPU and memory `requests`/`limits`** of your Pods automatically (making Pods *bigger or smaller* instead of adding more Pods).  
*Tip:* Avoid running HPA and VPA together on the **same metric** (like CPU), or they will fight each other.

---

### Q15. What is **Cluster Autoscaler** (and Karpenter)?
**Answer:**  
While HPA scales **Pods**, **Cluster Autoscaler** scales **Worker Nodes (VMs)**.
- If Pods are `Pending` because Nodes are full → it **adds** new Nodes.
- If Nodes are mostly empty → it **removes** unused Nodes to save money.

*(**Karpenter** is a faster, modern alternative widely used on AWS EKS.)*

---

### Q16. HPA vs VPA vs Cluster Autoscaler — one-line summary?
**Answer:**
- **HPA:** More or fewer **Pods**.
- **VPA:** Bigger or smaller **Pods** (CPU/RAM).
- **Cluster Autoscaler:** More or fewer **Nodes (servers)**.

---

### Q17. What is a **PDB** (PodDisruptionBudget)?
**Answer:**  
A **PDB** protects your app during planned maintenance (like `kubectl drain` or cluster upgrades) by guaranteeing a minimum number of Pods stay running.  
Example: *"During a node drain, keep at least `minAvailable: 2` (or `maxUnavailable: 1`) Pods alive."*

---

### Q18. What is Pod Priority and Preemption?
**Answer:**  
If a cluster is full and a **high-priority** critical Pod needs to run, Kubernetes can **evict (preempt)** lower-priority Pods to make room for it.

---

### Q19. What is `topologySpreadConstraints`?
**Answer:**  
It spreads Pods evenly across failure domains — like **Availability Zones**, **Regions**, or **Nodes** — so one zone going down doesn't take down your whole app.

---

### Q20. What does `eviction` mean in Kubernetes?
**Answer:**  
**Eviction** is when Kubernetes removes a running Pod from a Node — usually because the Node ran low on **memory or disk** (`MemoryPressure` / `DiskPressure`), during a `kubectl drain`, or due to preemption by a higher-priority Pod.

---

*[← 04. Storage, ConfigMaps & Secrets](./04-storage-config-secrets.md) | [Next: 06. Security, RBAC, Helm & CI/CD →](./06-security-rbac-helm-cicd.md)*
