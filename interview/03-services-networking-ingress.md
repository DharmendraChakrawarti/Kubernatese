# 03. Services, Networking & Ingress — Interview Q&A

[← Back to Interview Index](./README.md)

---

### Q1. Why do we need a Service in Kubernetes?
**Answer:**  
Pods are temporary — when a Pod crashes or restarts, it gets a **new IP address**.  
A **Service** gives a **permanent IP address and DNS name** in front of a group of Pods (found using labels), and automatically load-balances traffic between them.

---

### Q2. What are the types of Services in Kubernetes?
**Answer:**
1. **ClusterIP (default):** Internal IP only — reachable **inside** the cluster.
2. **NodePort:** Opens a fixed port (`30000–32767`) on every Node so you can access the app from outside using `<NodeIP>:<NodePort>`.
3. **LoadBalancer:** Creates a cloud load balancer (AWS ELB/NLB, GCP LB, etc.) with a public IP for production external access.
4. **ExternalName:** Maps a Kubernetes Service name to an external DNS name (like `db.example.com`) using a CNAME record.

---

### Q3. What is a Headless Service? When is it used?
**Answer:**  
A **Headless Service** has `clusterIP: None`.  
It does **not** create a single shared IP or load balance traffic. Instead, DNS directly returns the **individual IP addresses of all matching Pods**.  
**Main use:** **StatefulSets** (databases like MySQL, Kafka, Cassandra) where apps need to connect directly to a specific Pod like `db-0.db-svc`.

---

### Q4. Explain `port`, `targetPort`, and `nodePort`.
**Answer:**
- **`port`:** The port exposed by the **Service** itself (used by other Pods inside the cluster).
- **`targetPort`:** The port where your **container/app** is actually listening inside the Pod.
- **`nodePort`:** The port (`30000–32767`) opened on every **Worker Node** for external traffic.

**Flow:** `User → NodeIP:nodePort → Service:port → Pod:targetPort`

---

### Q5. How does a Service know which Pods to send traffic to?
**Answer:**  
Using **label selectors**!  
The Service matches `spec.selector` against Pod labels (`metadata.labels`). All matching **Ready** Pods are automatically added to an **Endpoints** (or **EndpointSlice**) object.

---

### Q6. What is the difference between `Endpoints` and `EndpointSlice`?
**Answer:**  
- **Endpoints:** Stores all Pod IPs for a Service in one single object. Can get slow in huge clusters.
- **EndpointSlice:** Modern replacement that splits Pod IPs into smaller chunks (up to 100 endpoints per slice), making networking faster and more scalable.

---

### Q7. What is `kube-proxy` and what modes does it support?
**Answer:**  
`kube-proxy` runs on every Node and sets up OS network rules so traffic sent to a Service IP reaches a healthy backend Pod.  
Main modes:
- **`iptables` (traditional default):** Simple, reliable, slower when you have thousands of Services.
- **`IPVS`:** Faster and better load-balancing algorithms for very large clusters.
- **`nftables`:** Newer Linux replacement offering better performance than `iptables`.

---

### Q8. How does DNS work in Kubernetes?
**Answer:**  
Kubernetes runs **CoreDNS** inside the `kube-system` namespace.  
Every Service automatically gets a DNS record:
```
<service-name>.<namespace>.svc.cluster.local
```
- Same namespace: just call `http://my-service`
- Different namespace: call `http://my-service.other-ns`

---

### Q9. What is an Ingress?
**Answer:**  
An **Ingress** is an **HTTP/HTTPS traffic router** (Layer 7) that sits in front of your Services.  
Instead of creating one expensive LoadBalancer for every app, one Ingress can route traffic based on:
- **Host/domain:** `api.example.com` → `api-svc`, `shop.example.com` → `shop-svc`
- **Path:** `example.com/api` → `api-svc`, `example.com/web` → `web-svc`
- **TLS/HTTPS:** Terminates SSL certificates in one place.

---

### Q10. What is the difference between an Ingress and an Ingress Controller?
**Answer:**
- **Ingress (resource):** Just the **YAML rules** (which URL goes to which Service).
- **Ingress Controller:** The **actual software** (like **NGINX**, **Traefik**, **HAProxy**, or **AWS ALB Controller**) that reads those rules and routes the traffic.

Without an Ingress Controller running in the cluster, an Ingress YAML does nothing.

---

### Q11. Service (LoadBalancer) vs Ingress — when do you use which?
**Answer:**
- **LoadBalancer Service:** Best for non-HTTP traffic (TCP/UDP, like databases or custom protocols), or when you only have 1 simple app.
- **Ingress:** Best for HTTP/HTTPS web apps and APIs — lets you share **one** LoadBalancer for many apps, plus path routing and SSL/TLS.

---

### Q12. What is Gateway API?
**Answer:**  
**Gateway API** is the modern, next-generation replacement for Ingress. It gives better role separation (infra team manages the `Gateway`, app teams manage `HTTPRoute`) and richer routing features out of the box.

---

### Q13. What is a NetworkPolicy?
**Answer:**  
A **NetworkPolicy** is a **firewall rule for Pods**.  
- By default, **all Pods can talk to all other Pods** across all namespaces.
- Once you apply a NetworkPolicy selecting a Pod, **only the allowed traffic** (Ingress = incoming, Egress = outgoing) is permitted.

**Important:** Your CNI plugin must support NetworkPolicies (e.g., **Calico, Cilium**). Basic Flannel alone does not enforce them.

---

### Q14. What is CNI in Kubernetes? Name a few plugins.
**Answer:**  
**CNI (Container Network Interface)** is the plugin system that gives every Pod its own IP address and allows Pods on different Nodes to talk to each other.  
Popular CNI plugins: **Calico**, **Cilium** (eBPF-based), **Flannel**, **Weave Net**.

---

### Q15. What are the basic rules of Kubernetes Pod networking?
**Answer:**
1. Every **Pod gets its own unique IP address**.
2. Any Pod can talk to any other Pod **without NAT** (no IP translation).
3. Agents on a Node (like `kubelet`) can talk to all Pods on that Node.

---

### Q16. How does Pod-to-Pod communication work across different Nodes?
**Answer:**  
The **CNI plugin** handles it using either an **overlay network** (wraps packets inside VXLAN/Geneve tunnels) or **direct routing** (BGP / cloud VPC routing). So Pod A simply sends a packet to Pod B's IP, and the CNI delivers it to the right Node.

---

### Q17. What is `ndots:5` in `/etc/resolv.conf` inside a Pod?
**Answer:**  
It tells DNS: *"If a domain name has fewer than 5 dots, try adding the cluster search domains first (like `.svc.cluster.local`) before querying the real internet."*  
That's why external names like `google.com` cause extra DNS lookups unless you tune `ndots` or add a trailing dot (`google.com.`).

---

### Q18. What is `kubectl port-forward` used for?
**Answer:**  
It creates a temporary secure tunnel from your **laptop** directly to a **Pod or Service** inside the cluster — great for quick debugging without exposing the app publicly.
```bash
kubectl port-forward svc/my-app 8080:80
```

---

### Q19. Why should you avoid `NodePort` in production?
**Answer:**
- Only allows high ports (`30000–32767`), not standard `80`/`443`.
- Exposes your Node IPs directly.
- No built-in SSL/TLS, path routing, or smart failover if a Node goes down.

---

### Q20. What is the difference between `externalTrafficPolicy: Cluster` and `Local`?
**Answer:**
- **`Cluster` (default):** Traffic can enter any Node and get forwarded to a Pod on another Node (one extra hop, hides client's real IP via SNAT).
- **`Local`:** Only sends traffic to Pods running on the **same Node** where it entered — preserves the **client's real IP**, but Nodes without a Pod drop traffic.

---

*[← 02. Pods & Workloads](./02-pods-and-workloads.md) | [Next: 04. Storage, ConfigMaps & Secrets →](./04-storage-config-secrets.md)*
