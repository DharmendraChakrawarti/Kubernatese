# 07. Troubleshooting & Scenario-Based — Interview Q&A

[← Back to Interview Index](./README.md)

---

### Q1. A Pod is in `CrashLoopBackOff`. How do you debug it?
**Answer:**  
`CrashLoopBackOff` means the container keeps **starting, crashing, and restarting**.
1. Check **logs** of the crashed run:
   ```bash
   kubectl logs <pod> --previous
   ```
2. Check **events and exit code**:
   ```bash
   kubectl describe pod <pod>
   ```
3. **Common causes:** App code crash, missing env var/ConfigMap/Secret, wrong DB password, bad command/entrypoint, failing **liveness probe**, or **OOMKilled** (exit code `137`).

---

### Q2. A Pod is stuck in `ImagePullBackOff` or `ErrImagePull`. What do you check?
**Answer:**  
Kubernetes cannot download the container image.
1. Run `kubectl describe pod <pod>` and read the Events section.
2. **Common causes:**
   - Typo in image name or tag (e.g., tag doesn't exist)
   - Private registry missing **`imagePullSecrets`**
   - Docker Hub rate limit or Node has no internet access.

---

### Q3. A Pod is stuck in `Pending`. How do you fix it?
**Answer:**  
The Scheduler cannot find a suitable Node. Run `kubectl describe pod <pod>` and check the Events message:
- **`Insufficient cpu/memory`:** Lower requests, scale Nodes, or free up resources.
- **`didn't match node selector / affinity`:** Fix Pod labels or label a Node.
- **`untolerated taint`:** Add a toleration or remove the Node taint.
- **`unbound immediate PersistentVolumeClaims`:** Check why the PVC is Pending.

---

### Q4. A Pod keeps getting `OOMKilled` (Exit Code `137`). Why?
**Answer:**  
The container used **more memory than its `limits.memory`** (or the Node ran out of memory), so Linux killed it.  
**Fix:**
1. Check actual usage: `kubectl top pod <pod>`
2. Check for memory leaks in the app.
3. Increase `resources.limits.memory` (and set sensible `requests`).

---

### Q5. What does Exit Code `137`, `143`, and `1` mean?
**Answer:**
- **`0`:** Finished normally (no error).
- **`1`:** General application error (bug, missing config, exception).
- **`137`:** Killed forcefully (`SIGKILL`) — usually **`OOMKilled`**.
- **`143`:** Stopped gracefully (`SIGTERM`) — normal Pod shutdown/restart.

---

### Q6. A Pod is stuck in `Terminating` for a long time. How do you handle it?
**Answer:**  
Usually caused by a **finalizer**, a stuck volume unmount, or a `Node NotReady`.
1. First check why: `kubectl describe pod <pod>` and check `metadata.finalizers`.
2. Safe force delete:
   ```bash
   kubectl delete pod <pod> --grace-period=0 --force
   ```
   *(If still stuck, inspect/remove the blocking finalizer carefully — e.g., when a PVC/controller is gone.)*

---

### Q7. Your Pod is `Running`, but users can't reach it through the Service. How do you debug?
**Answer:**  
Follow the traffic path step by step:
1. Check **Endpoints**: `kubectl get endpoints <svc>`
   - **Empty?** Service `spec.selector` doesn't match Pod labels, **OR** the Pod's **Readiness Probe** is failing!
2. Check **ports**: Does Service `targetPort` match the container's listening port?
3. Check **Pod directly**: Test with `kubectl port-forward pod/<pod> 8080:<port>` or `curl` from a debug Pod.
4. Check **NetworkPolicy** or **DNS** issues.

---

### Q8. DNS is not resolving inside a Pod. What do you check?
**Answer:**
1. Test DNS from a temporary Pod:
   ```bash
   kubectl run dns-test --rm -it --image=busybox:1.36 -- nslookup kubernetes.default
   ```
2. Check if **CoreDNS Pods** are running:
   ```bash
   kubectl get pods -n kube-system -l k8s-app=kube-dns
   ```
3. Check CoreDNS logs: `kubectl logs -n kube-system -l k8s-app=kube-dns`
4. Check if a **NetworkPolicy** is blocking UDP/TCP port **`53`** egress.

---

### Q9. A Worker Node shows `NotReady`. How do you troubleshoot?
**Answer:**
1. Check Node conditions and events: `kubectl describe node <node>` (look for `MemoryPressure`, `DiskPressure`, `PIDPressure`).
2. SSH into the Node and check services:
   ```bash
   systemctl status kubelet
   journalctl -u kubelet -n 50
   systemctl status containerd
   ```
3. Check disk space (`df -h`), RAM (`free -h`), and network access to the API Server.

---

### Q10. An Ingress returns `404`, `502`, or `503`. What does each mean?
**Answer:**
- **`404 Not Found`:** No Ingress rule matches the host/path, or wrong `ingressClassName`.
- **`502 Bad Gateway`:** Ingress reached the Service, but the backend Pod crashed, refused connection, or listened on the wrong port.
- **`503 Service Unavailable`:** Service has **no healthy/Ready Pods** (empty Endpoints).

---

### Q11. A PVC is stuck in `Pending`. Why?
**Answer:**  
Run `kubectl describe pvc <pvc>` and check Events:
- Missing or misspelled **StorageClass**.
- `accessMode` (like `RWX`) not supported by the storage driver.
- Using `WaitForFirstConsumer` (normal until a Pod mounts it!).
- No available PV (in static provisioning) or cloud disk quota reached.

---

### Q12. A Pod gets `Multi-Attach error for volume`. What does that mean?
**Answer:**  
An **`RWO` (`ReadWriteOnce`)** volume (like AWS EBS) is still attached to **Node A**, while a new Pod tries to mount it on **Node B**.  
**Fix:** Usually happens with a Deployment using `RollingUpdate` + `RWO` volume. Switch strategy to **`Recreate`**, or use **`RWX`** storage (like EFS/NFS), or use a **StatefulSet**.

---

### Q13. A Deployment rollout is stuck and not finishing. How do you check?
**Answer:**
```bash
kubectl rollout status deployment/<name>
kubectl describe deployment/<name>
kubectl get rs
kubectl get pods -l app=<label>
```
Check if new Pods are failing to pull images, crashing, failing readiness probes, or blocked by `ResourceQuota`. If urgent, run **`kubectl rollout undo deployment/<name>`**.

---

### Q14. A Pod or user gets `Forbidden (403)`. How do you fix it?
**Answer:**  
That is an **RBAC** permission issue.
1. Read the error message — it tells you the exact **user/ServiceAccount**, **verb** (`get`/`list`/`create`), and **resource**.
2. Verify with: `kubectl auth can-i <verb> <resource> -n <ns> --as=<user>`
3. Update the `Role`/`ClusterRole` and binding with the **minimum required** permission.

---

### Q15. You get `connection refused` when running `kubectl` commands. What do you check?
**Answer:**
1. Is your `kubeconfig` pointing to the right cluster/context (`kubectl config current-context`)?
2. Is the **API Server** running? (On `kubeadm` master: check `crictl ps` / `/etc/kubernetes/manifests/kube-apiserver.yaml` and `journalctl -u kubelet`.)
3. Is `etcd` healthy? Are control plane certificates expired (`kubeadm certs check-expiration`)?

---

### Q16. How do you debug a distroless/minimal container that has no `bash`, `curl`, or `sh`?
**Answer:**  
Use an **ephemeral debug container** with `kubectl debug`:
```bash
kubectl debug -it <pod-name> --image=busybox --target=<container-name>
```
It attaches a temporary toolbox container to the live Pod without restarting it!

---

### Q17. How do you take a backup and restore `etcd`?
**Answer:**
```bash
# Backup
ETCDCTL_API=3 etcdctl snapshot save /backup/etcd.db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key

# Verify backup
ETCDCTL_API=3 etcdctl snapshot status /backup/etcd.db

# Restore (into a new data directory)
ETCDCTL_API=3 etcdctl snapshot restore /backup/etcd.db --data-dir=/var/lib/etcd-restored
```
Then point `etcd`'s static Pod manifest volume path to the restored directory and wait for it to restart.

---

### Q18. How do you safely upgrade a Kubernetes cluster?
**Answer:**
1. **Back up `etcd`** and read release notes (check deprecated APIs).
2. Upgrade **one minor version at a time** (e.g., `1.29 → 1.30`, never skip).
3. Upgrade the **Control Plane** first (`kubeadm upgrade plan` → `kubeadm upgrade apply`, then `kubelet`/`kubectl`).
4. Upgrade **Worker Nodes one by one**: `cordon` → `drain` → upgrade `kubeadm`/`kubelet` → `uncordon`.
5. Verify nodes, system Pods, and apps after each step.

---

### Q19. A production app suddenly went down right after a deployment. What do you do first?
**Answer:**
1. **Stop the bleeding first!** Roll back immediately:
   ```bash
   kubectl rollout undo deployment/<name> -n prod
   ```
2. Confirm users are back online (check health endpoints, error rate, logs).
3. **Investigate root cause** afterwards using `describe`, `logs --previous`, events, and recent Git changes.
4. Add a fix + check (better probe, smoke test, canary) so it doesn't happen again.

---

### Q20. What is the difference between `kubectl exec` and `kubectl logs`?
**Answer:**
- **`kubectl logs <pod>`:** Reads what the app printed to `stdout`/`stderr`. Safe, read-only.
- **`kubectl exec -it <pod> -- /bin/sh`:** Opens a shell **inside** the running container so you can inspect files, env vars, or network directly.

---

### Q21. How do you see all recent error/warning events across the whole cluster?
**Answer:**
```bash
kubectl get events -A --field-selector type=Warning --sort-by='.lastTimestamp'
```

---

### Q22. Top 5 debugging commands you use every day?
**Answer:**
```bash
kubectl get pods -A                                  # Quick status of all Pods
kubectl describe pod <pod> -n <ns>                   # Events, state, errors
kubectl logs <pod> -n <ns> --previous                # Logs before crash
kubectl get events -n <ns> --sort-by=.lastTimestamp  # Recent cluster events
kubectl top pods -n <ns>                             # Live CPU/RAM usage
```

---

*[← 06. Security, RBAC, Helm & CI/CD](./06-security-rbac-helm-cicd.md) | [Back to Interview Index](./README.md)*
