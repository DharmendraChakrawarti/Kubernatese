# 04. Storage, ConfigMaps & Secrets — Interview Q&A

[← Back to Interview Index](./README.md)

---

### Q1. Why do we need Persistent Storage in Kubernetes?
**Answer:**  
Containers are temporary — when a container restarts or a Pod is deleted, any files written inside it are **lost**.  
Persistent storage (Volumes, PV, PVC) keeps data safe **outside** the container lifecycle so databases and uploads survive restarts.

---

### Q2. What is the difference between `emptyDir` and `hostPath`?
**Answer:**
- **`emptyDir`:** A temporary empty folder created when a Pod starts. Shared between containers in the **same Pod**. Deleted when the Pod is deleted. (Good for cache/scratch space.)
- **`hostPath`:** Mounts a folder directly from the **Worker Node's hard disk** into the Pod. Survives Pod restart on that Node, **but** fails if the Pod moves to a different Node. (Avoid for apps; used mostly by system agents.)

---

### Q3. What is a PV (PersistentVolume) and a PVC (PersistentVolumeClaim)?
**Answer:**
- **PV (PersistentVolume):** The **actual storage** piece in the cluster (like a 10 GB disk from AWS EBS, GCP Disk, or NFS). Usually created by an admin or automatically by a StorageClass.
- **PVC (PersistentVolumeClaim):** A **request for storage** made by a developer/Pod (e.g., *"I need 5 GB of fast ReadWriteOnce storage"*).

**Easy analogy:** PV is a **pizza slice available in the shop**; PVC is **your order** for a slice.

---

### Q4. Are PV and PVC namespaced?
**Answer:**
- **PV:** **Cluster-scoped** (no namespace).
- **PVC:** **Namespaced** (lives inside the same namespace as the Pod using it).

---

### Q5. What is a StorageClass?
**Answer:**  
A **StorageClass** is a **storage template** that lets Kubernetes create PVs **automatically** whenever a user creates a PVC (**dynamic provisioning**).  
It defines which storage driver (**provisioner**) to use (e.g., AWS `ebs.csi.aws.com`), disk type (`gp3`), and reclaim policy.

---

### Q6. Static Provisioning vs Dynamic Provisioning — what's the difference?
**Answer:**
- **Static:** Admin manually creates disks and PVs in advance. Then PVCs bind to them.
- **Dynamic:** Admin creates a **StorageClass**. When a user creates a PVC, Kubernetes automatically creates the real cloud disk and PV on the fly. (Used in almost all modern clusters.)

---

### Q7. Explain the Volume Access Modes (`RWO`, `ROX`, `RWX`).
**Answer:**
- **`ReadWriteOnce` (`RWO`):** Can be mounted read-write by a **single Node** (e.g., AWS EBS — best for single databases).
- **`ReadOnlyMany` (`ROX`):** Can be mounted read-only by **many Nodes**.
- **`ReadWriteMany` (`RWX`):** Can be mounted read-write by **many Nodes at the same time** (e.g., NFS, AWS EFS — best for shared files/uploads).

---

### Q8. What are PV Reclaim Policies?
**Answer:**  
It tells Kubernetes what to do with the underlying disk when a **PVC is deleted**:
- **`Retain`:** Keeps the disk and data safe. Admin must clean up or reuse it manually. (**Safest for production databases.**)
- **`Delete`:** Automatically deletes the PV and the actual cloud disk/data. (Default for most StorageClasses.)
- **`Recycle`:** Deprecated (used to wipe the disk for reuse).

---

### Q9. What is `volumeBindingMode: WaitForFirstConsumer`?
**Answer:**  
It delays creating/binding the disk until a **Pod using that PVC is actually scheduled** to a Node.  
**Why it matters:** On cloud platforms (like AWS/GCP), disks live in a specific **Availability Zone (AZ)**. This ensures the disk is created in the **exact same AZ** as the Pod!

---

### Q10. What is a CSI (Container Storage Interface)?
**Answer:**  
**CSI** is the standard plugin interface that lets storage vendors (AWS EBS/EFS, GCP PD, Ceph, Longhorn, NetApp) plug into Kubernetes without changing Kubernetes core code.

---

### Q11. What is a ConfigMap?
**Answer:**  
A **ConfigMap** stores **non-sensitive configuration data** as key-value pairs (like URLs, feature flags, ports, or config files like `nginx.conf`).  
It separates **config from code**, so you don't need to rebuild your Docker image every time a setting changes.

---

### Q12. What is a Secret?
**Answer:**  
A **Secret** is like a ConfigMap, but meant for **sensitive data** such as:
- Passwords and API keys
- Database credentials
- TLS/SSL certificates
- Private Docker registry logins (`imagePullSecret`).

---

### Q13. Are Kubernetes Secrets encrypted by default?
**Answer:**  
**No!** By default, Secrets are only **Base64-encoded** — anyone who can read the Secret YAML can easily decode it.  
To truly secure Secrets in production:
1. Enable **Encryption at Rest** in `etcd`.
2. Restrict access using **RBAC**.
3. Use an external tool like **HashiCorp Vault**, **AWS Secrets Manager**, or **External Secrets Operator / Sealed Secrets**.

---

### Q14. ConfigMap vs Secret — quick difference?
**Answer:**
| ConfigMap | Secret |
|-----------|--------|
| Non-sensitive settings | Sensitive data (passwords, keys, TLS) |
| Stored as plain text | Stored as Base64 (encrypt at rest in prod) |
| Example: `APP_MODE=prod` | Example: `DB_PASSWORD=***` |

---

### Q15. How can you pass a ConfigMap or Secret into a Pod?
**Answer:**
1. As **environment variables** (`env` / `envFrom`).
2. As **files mounted inside a volume** (`volumeMounts`).
3. As **command-line arguments** referencing env vars.

---

### Q16. If you update a ConfigMap or Secret, does a running Pod see the change automatically?
**Answer:**
- **Mounted as a Volume:** **Yes**, Kubernetes updates the file automatically after a short delay (usually ~1 minute). *(Note: it does NOT auto-update if you used `subPath`.)*
- **Used as Environment Variables (`env`):** **No**, the Pod keeps old values until you **restart** it (`kubectl rollout restart deployment/<name>`).

---

### Q17. What happens if a Pod references a ConfigMap or Secret that doesn't exist?
**Answer:**  
The Pod stays stuck in **`CreateContainerConfigError`** (unless you mark it `optional: true`).

---

### Q18. What is `immutable: true` on a ConfigMap or Secret?
**Answer:**  
Setting `immutable: true` prevents anyone from accidentally editing it later and improves cluster performance (kubelet doesn't need to keep watching it for changes). To change values, you create a new ConfigMap/Secret with a new name.

---

*[← 03. Services, Networking & Ingress](./03-services-networking-ingress.md) | [Next: 05. Scheduling, Resources & Scaling →](./05-scheduling-resources-scaling.md)*
