# 01. Kubernetes Basics & Architecture — Interview Q&A

[← Back to Interview Index](./README.md)

---

### Q1. What is Kubernetes?
**Answer:**  
Kubernetes (also called **K8s**) is an open-source tool that manages containers automatically.  
If you have hundreds of containers running across many servers, Kubernetes handles:
- Starting and stopping containers
- Restarting crashed containers (**self-healing**)
- Scaling up or down based on traffic
- Updating apps with **zero downtime**
- Sharing traffic between containers (**load balancing**)

**Easy analogy:** Think of containers as **shipping boxes** and Kubernetes as the **port manager** who decides which ship carries which box and replaces damaged boxes automatically.

---

### Q2. Why is Kubernetes called "K8s"?
**Answer:**  
Because there are **8 letters** between **K** and **s** in `K-ubernete-s`.

---

### Q3. What is the difference between Docker and Kubernetes?
**Answer:**
| Docker | Kubernetes |
|--------|------------|
| Builds and runs **containers** on a single machine | Manages **many containers** across many machines |
| No built-in auto-scaling or multi-node failover | Built-in auto-scaling, self-healing, rolling updates |
| Like a **car** | Like a **traffic control system** |

**Note:** Docker and Kubernetes are not competitors — Docker builds images, and Kubernetes runs and manages them (using a runtime like `containerd`).

---

### Q4. What problems does Kubernetes solve?
**Answer:**
1. **Downtime:** Restarts failed containers automatically.
2. **Traffic spikes:** Adds or removes Pods automatically using HPA.
3. **Manual deployments:** Supports smooth rolling updates and instant rollbacks.
4. **Waste of servers:** Schedules containers smartly so CPU and RAM are used well.
5. **Portability:** Runs the same way on AWS, GCP, Azure, or on-premise servers.

---

### Q5. What is a Kubernetes Cluster?
**Answer:**  
A cluster is a group of servers (physical or virtual machines) working together. It has two main parts:
- **Control Plane (Master Node):** The **brain** — makes decisions.
- **Worker Nodes:** The **workers** — actually run your applications (Pods).

---

### Q6. Explain the Control Plane components.
**Answer:**
1. **kube-apiserver:** The **front door**. Every `kubectl` command and component talks to the API Server.
2. **etcd:** The **database**. Stores all cluster state and data in key-value pairs.
3. **kube-scheduler:** The **planner**. Decides which Worker Node a new Pod should run on.
4. **kube-controller-manager:** The **watchdog**. Checks if actual state matches desired state (e.g., if you want 3 Pods and 1 dies, it creates a new one).
5. **cloud-controller-manager:** Connects the cluster to cloud providers (AWS/GCP/Azure) for LoadBalancers, volumes, and nodes.

---

### Q7. Explain the Worker Node components.
**Answer:**
1. **kubelet:** An agent running on every Worker Node. It talks to the API Server and makes sure the containers inside its Pods are running and healthy.
2. **kube-proxy:** Manages network rules on each node so Services can send traffic to the right Pods.
3. **Container Runtime (e.g., containerd, CRI-O):** The software that actually pulls container images and runs containers.

---

### Q8. What is `etcd` and why is it so important?
**Answer:**  
`etcd` is a distributed key-value database that stores **everything** about your cluster — Pods, Deployments, Secrets, ConfigMaps, Nodes, etc.  
If `etcd` data is lost and you have no backup, you lose your entire cluster configuration. That is why regular `etcd` backups are mandatory in production.

---

### Q9. What is the difference between Desired State and Actual State?
**Answer:**  
- **Desired State:** What you *ask* Kubernetes for (e.g., *"Run 3 copies of nginx"*).
- **Actual State:** What is *really running* right now (e.g., *"Only 2 copies are running because 1 crashed"*).

Kubernetes controllers constantly compare both and fix any gap automatically.

---

### Q10. What happens step-by-step when you run `kubectl apply -f deployment.yaml`?
**Answer:**
1. `kubectl` sends your YAML request to the **API Server**.
2. The API Server checks **authentication**, **authorization (RBAC)**, and validates the YAML.
3. The API Server saves the object in **etcd**.
4. **Controller Manager** sees a new Deployment and creates a ReplicaSet, which creates Pod objects (no node assigned yet).
5. **kube-scheduler** picks the best Worker Node for each Pod and updates the API Server.
6. The **kubelet** on that Worker Node sees the Pod assigned to it and tells the **Container Runtime** to pull the image and start the container.
7. **kube-proxy** updates network rules if there is a Service.

---

### Q11. What is `kubectl`?
**Answer:**  
`kubectl` is the command-line tool used to talk to a Kubernetes cluster through the API Server.  
It reads the cluster address and login credentials from the **kubeconfig** file (usually `~/.kube/config`).

---

### Q12. What is declarative vs imperative approach in Kubernetes?
**Answer:**
- **Imperative:** You tell Kubernetes *what command to run right now*.  
  Example: `kubectl run nginx --image=nginx`
- **Declarative:** You write the final state in a YAML file and apply it.  
  Example: `kubectl apply -f nginx.yaml`

**In production:** Always prefer **declarative** because YAML files can be saved in Git, reviewed, and reused.

---

### Q13. Does Kubernetes support Docker directly today?
**Answer:**  
Kubernetes removed the old `dockershim` in v1.24. Today it uses container runtimes that support **CRI (Container Runtime Interface)**, such as **containerd** or **CRI-O**.  
You can still build images with Docker — Docker images follow the **OCI standard** and work perfectly on Kubernetes.

---

### Q14. What is Minikube, Kind, and kubeadm?
**Answer:**
- **Minikube:** Runs a single-node local Kubernetes cluster on your laptop for learning.
- **Kind (Kubernetes in Docker):** Runs Kubernetes nodes inside Docker containers (great for fast local testing and CI).
- **kubeadm:** Official tool to install and set up production-like multi-node Kubernetes clusters on Linux servers.

---

### Q15. What is a Managed Kubernetes service? Give examples.
**Answer:**  
A managed service lets the cloud provider handle the Control Plane (API Server, etcd, upgrades, backups), while you focus on your apps and Worker Nodes.  
Examples: **AWS EKS**, **Google GKE**, **Azure AKS**.

---

### Q16. What is the difference between a Node and a Pod?
**Answer:**  
- A **Node** is a machine (VM or physical server).
- A **Pod** is the smallest deployable unit in Kubernetes that holds one or more containers.  
One Node can run many Pods.

---

### Q17. What is a kubeconfig file?
**Answer:**  
It is a YAML file (default: `~/.kube/config`) that tells `kubectl`:
- Which **clusters** exist (API Server URL & CA certificate)
- Which **users** can log in (tokens or client certificates)
- Which **context** (cluster + user + namespace) is currently active.

---

### Q18. What is the difference between `kubectl apply` and `kubectl create`?
**Answer:**
- **`kubectl create`:** Only creates a new resource. Fails if the resource already exists.
- **`kubectl apply`:** Creates the resource if missing, or **updates** it if it already exists. Better for CI/CD and GitOps.

---

### Q19. Can a Pod run on the Control Plane (Master) node?
**Answer:**  
By default, **no** — the Control Plane has a **taint** (`NoSchedule`) so regular app Pods don't affect cluster brain components.  
Only system Pods (or Pods with a matching **toleration**) can run there. In small test clusters (like Minikube), this taint is removed.

---

### Q20. What are Labels, Selectors, and Annotations?
**Answer:**
- **Labels:** Short key-value tags used to **identify and group** objects (e.g., `app: web`, `env: prod`).
- **Selectors:** Filters that **pick** objects matching specific labels (used by Deployments and Services).
- **Annotations:** Extra non-identifying metadata for tools/humans (e.g., descriptions, Nginx ingress rules, build commit IDs). You cannot select objects by annotations.

---

*[← Back to Interview Index](./README.md) | [Next: 02. Pods & Workloads →](./02-pods-and-workloads.md)*
