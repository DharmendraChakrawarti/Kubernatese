
# Module 07: Kubernetes Services and Networking

> **Level:** Intermediate  
> **Objective:** Understand how Pods communicate with each other, how Services expose applications, how Kubernetes DNS works, and how NetworkPolicies control traffic.

---

## 7.1 Understanding Kubernetes Networking

Networking is one of the most important concepts in Kubernetes.

Imagine you have a Kubernetes cluster running multiple applications:

- Frontend application
- Backend application
- Database
- Monitoring tools

All these applications run inside different Pods.

They need to communicate with each other.

For example:

```text
User
 |
 v
Frontend Pod
 |
 v
Backend Pod
 |
 v
Database Pod
```

Kubernetes networking makes this communication possible.

### Four Important Networking Requirements

**1. Pod-to-Pod Communication**

Every Pod should be able to communicate with other Pods using their IP addresses, without requiring NAT for Pod-to-Pod communication.

Example:

```text
Pod A (10.244.1.5)
       |
       v
Pod B (10.244.2.8)
```

**2. Pod-to-Service Communication**

Pod IP addresses can change when Pods are recreated.

Therefore, Kubernetes provides Services with stable virtual IP addresses and DNS names.

Example:

```text
Backend Pod
     |
     v
database-service
     |
     v
Database Pod
```

**3. External-to-Service Communication**

Users outside the Kubernetes cluster need a way to access applications.

Kubernetes provides:

- NodePort
- LoadBalancer
- Ingress (using an Ingress controller)

**4. Pod-to-External Communication**

Pods may need to communicate with external services such as:

- AWS services
- External APIs
- Docker registries
- Internet websites

This communication depends on the cluster's networking configuration, routing, and firewall rules.

---

### Kubernetes Network Components

Before understanding Services, learn these three IP address types.

| Network | Purpose | Example |
|---|---|---|
| Node Network | IP addresses assigned to cluster nodes | 192.168.1.10 |
| Pod Network | IP addresses assigned to Pods | 10.244.1.5 |
| Service Network | Virtual IP addresses assigned to Services | 10.96.0.10 |

These are example IP addresses. Actual ranges depend on your Kubernetes cluster configuration.

### Important Networking Component: CNI

CNI stands for **Container Network Interface**.

It provides networking connectivity for Pods.

Examples:

- Calico
- Cilium
- Amazon VPC CNI
- Flannel

CNI is responsible for implementing Pod networking.

For example, when Kubernetes creates a Pod, the container runtime works with the configured networking plugin to provide network connectivity.

---

## 7.2 What is a Kubernetes Service?

### Why Do We Need Services?

Suppose you have a Deployment with 3 backend Pods.

```text
Backend Deployment

    Pod 1: 10.244.1.5
    Pod 2: 10.244.1.6
    Pod 3: 10.244.2.8
```

What happens if Pod 1 crashes?

Kubernetes creates a replacement Pod.

But the replacement Pod may receive a different IP address.

This creates a problem if other applications directly depend on the old Pod IP.

### Solution: Kubernetes Service

A Service provides a stable network endpoint for accessing a group of Pods.

```text
             Backend Service
              10.96.0.10
                   |
          ---------------------
          |         |         |
        Pod 1     Pod 2     Pod 3
```

The Service uses labels and selectors to identify the Pods that should receive traffic.

Even if Pods are recreated, the Service name and ClusterIP normally remain the same.

**Remember:** A Service does not create Pods. It provides a stable way to access Pods.

---

## 7.3 Types of Kubernetes Services

Kubernetes provides four main Service types:

1. ClusterIP
2. NodePort
3. LoadBalancer
4. ExternalName

Headless Service is another Service configuration that uses `clusterIP: None`.

---

### 7.3.1 ClusterIP Service

<badge color="success">Default Service Type</badge>

ClusterIP is used for internal communication inside the Kubernetes cluster.

It is not directly accessible from outside the cluster.

### Example

Suppose your frontend application needs to communicate with your backend application.

You can create a ClusterIP Service for the backend.

### YAML Example

Create `clusterip.yaml`.

```yaml
apiVersion: v1
kind: Service

metadata:
  name: backend-service

spec:
  type: ClusterIP

  selector:
    app: backend

  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: 8080
```

### Understand the Fields

| Field | Meaning |
|---|---|
| `type` | Service type |
| `selector` | Identifies the Pods receiving traffic |
| `port` | Port exposed by the Service |
| `targetPort` | Port on the selected Pod |
| `protocol` | Network protocol, usually TCP |

### Difference Between port and targetPort

Suppose:

```yaml
ports:
  - port: 80
    targetPort: 8080
```

It means:

- `port: 80` is the Service port.
- `targetPort: 8080` is the destination port on the Pod.

Traffic flow:

```text
Frontend Pod
     |
     v
backend-service:80
     |
     v
Backend Pod:8080
```

### Create Service

```bash
kubectl apply -f clusterip.yaml
```

Check Services:

```bash
kubectl get services
```

Check Service details:

```bash
kubectl describe service backend-service
```

Get Service IP:

```bash
kubectl get svc backend-service
```

---

### 7.3.2 NodePort Service

NodePort exposes an application through a port on each node's IP address.

The default NodePort range is:

```text
30000 - 32767
```

### Example

Suppose your Kubernetes node IP is:

```text
192.168.1.10
```

Your NodePort is:

```text
30080
```

You can access the application using:

```text
http://192.168.1.10:30080
```

Provided that routing and firewall rules allow the traffic.

### YAML Example

Create `nodeport.yaml`.

```yaml
apiVersion: v1
kind: Service

metadata:
  name: backend-nodeport

spec:
  type: NodePort

  selector:
    app: backend

  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: 8080
      nodePort: 30080
```

### Traffic Flow

```text
External User
      |
      v
Node IP:30080
      |
      v
Kubernetes Service
      |
      v
Backend Pod:8080
```

### Create NodePort

```bash
kubectl apply -f nodeport.yaml
```

Check:

```bash
kubectl get svc
```

### When Should You Use NodePort?

- Local Kubernetes testing.
- Development environments.
- Some on-premises environments.
- When an external load balancer forwards traffic to node ports.

For production cloud applications, LoadBalancer or an Ingress/Gateway-based setup is often preferred.

---

### 7.3.3 LoadBalancer Service

A LoadBalancer Service exposes an application through an external load balancer.

It is commonly used in cloud environments such as:

- AWS
- Azure
- Google Cloud

### Example: AWS EKS

Suppose you have an application running inside an EKS cluster.

You create a Service of type LoadBalancer.

The cloud integration provisions a load balancer and connects it to your Kubernetes Service.

### YAML Example

Create `loadbalancer.yaml`.

```yaml
apiVersion: v1
kind: Service

metadata:
  name: backend-lb

spec:
  type: LoadBalancer

  selector:
    app: backend

  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: 8080
```

### Traffic Flow

```text
Internet User
      |
      v
Cloud Load Balancer
      |
      v
Kubernetes Service
      |
      v
Backend Pods
```

### Create LoadBalancer

```bash
kubectl apply -f loadbalancer.yaml
```

Check:

```bash
kubectl get svc
```

You may see an external IP or hostname under `EXTERNAL-IP`.

In AWS, this may be a DNS hostname rather than a simple IP address.

**Important AWS Note:**

A Kubernetes Service of type LoadBalancer commonly provisions a Layer 4 load balancer, such as an AWS Network Load Balancer, when using the appropriate AWS integration.

An AWS Application Load Balancer is commonly used with the AWS Load Balancer Controller and Kubernetes Ingress or Gateway resources.

The exact behavior depends on your cloud provider and controller configuration.

### When Should You Use LoadBalancer?

Use it when you want to expose an application through a cloud-managed load balancer.

---

### 7.3.4 ExternalName Service

ExternalName allows you to create a Kubernetes Service that acts as a DNS alias for an external hostname.

It does not create a proxy or forward traffic through a ClusterIP.

### Example

Suppose your application needs to connect to an external database:

```text
db.example.com
```

Instead of using that hostname directly in your application configuration, you can create an ExternalName Service.

### YAML Example

Create `externalname.yaml`.

```yaml
apiVersion: v1
kind: Service

metadata:
  name: external-db

spec:
  type: ExternalName
  externalName: db.example.com
```

Now applications can use:

```text
external-db.default.svc.cluster.local
```

Kubernetes DNS returns a CNAME pointing to:

```text
db.example.com
```

### Important Point

ExternalName is a DNS alias.

It does not:

- Create Pods.
- Create a load balancer.
- Proxy network traffic.
- Provide a ClusterIP.

---

### 7.3.5 Headless Service

A Headless Service does not receive a ClusterIP.

It is created using:

```yaml
clusterIP: None
```

### Why Do We Need It?

Normally, a Service gives clients one stable virtual IP.

But sometimes applications need to discover individual Pods directly.

This is especially useful for StatefulSets.

### YAML Example

```yaml
apiVersion: v1
kind: Service

metadata:
  name: my-headless-service

spec:
  clusterIP: None

  selector:
    app: my-app

  ports:
    - port: 80
      targetPort: 8080
```

### Traffic and DNS

A headless Service can return the IP addresses of its selected Pods through DNS.

For a StatefulSet, individual Pods can have stable DNS names.

Example:

```text
pod-0.my-headless-service.default.svc.cluster.local

pod-1.my-headless-service.default.svc.cluster.local

pod-2.my-headless-service.default.svc.cluster.local
```

### When Should You Use It?

- StatefulSets.
- Database clusters.
- Distributed applications.
- Applications that need direct Pod discovery.

---

## 7.4 Service Type Comparison

| Service Type | Internal Access | External Access | Main Use |
|---|---|---|---|
| ClusterIP | Yes | No, not directly | Internal communication |
| NodePort | Yes | Through node IP and port | Testing and on-premises access |
| LoadBalancer | Yes | Through cloud load balancer | Cloud application exposure |
| ExternalName | DNS alias | Depends on external DNS target | External hostname alias |
| Headless | Yes | No, not directly | Direct Pod discovery |

### Easy Way to Remember

```text
ClusterIP    = Internal access.

NodePort     = Access through Node IP and port.

LoadBalancer = Access through cloud load balancer.

ExternalName = DNS alias to an external hostname.

Headless     = DNS discovery of individual Pods.
```

---

## 7.5 Kubernetes DNS

### What is DNS?

DNS stands for Domain Name System.

It converts names into IP addresses or other DNS records.

For example:

Instead of remembering:

```text
10.96.0.10
```

You can access a Service using:

```text
backend-service
```

Kubernetes provides internal DNS through a DNS service, commonly CoreDNS.

### Service DNS Format

The full DNS format is:

```text
<service-name>.<namespace>.svc.cluster.local
```

Example:

```text
backend-service.default.svc.cluster.local
```

Here:

- `backend-service` = Service name.
- `default` = Namespace.
- `svc` = Service DNS section.
- `cluster.local` = Common cluster DNS domain.

The cluster DNS domain can be different depending on cluster configuration.

### Short DNS Names

If two Pods are in the same namespace, you can generally access a Service using only its name.

Example:

```bash
curl http://backend-service
```

From another namespace, use the namespace-qualified name:

```bash
curl http://backend-service.production
```

Or use the complete DNS name:

```bash
curl http://backend-service.production.svc.cluster.local
```

### DNS Examples

| Resource | DNS Format |
|---|---|
| Service | `<service>.<namespace>.svc.cluster.local` |
| StatefulSet Pod | `<pod>.<headless-service>.<namespace>.svc.cluster.local` |

Example:

```text
postgres-0.postgres-headless.default.svc.cluster.local
```

Pod DNS records depend on the Service configuration and DNS settings. Do not assume every ordinary Pod automatically has a DNS record in the same format.

---

### 7.5.1 Test DNS Inside Kubernetes

You can create a temporary DNS testing Pod.

```bash
kubectl run dnsutils \
  --image=busybox:1.36 \
  --restart=Never \
  --command -- sleep 3600
```

Check the Pod:

```bash
kubectl get pods
```

Execute a DNS lookup:

```bash
kubectl exec dnsutils -- nslookup kubernetes.default
```

Test your application Service:

```bash
kubectl exec dnsutils -- nslookup backend-service
```

You can also test the full DNS name:

```bash
kubectl exec dnsutils -- nslookup backend-service.default.svc.cluster.local
```

Delete the testing Pod:

```bash
kubectl delete pod dnsutils
```

### Useful DNS Troubleshooting Commands

Check CoreDNS Pods:

```bash
kubectl get pods -n kube-system
```

Check CoreDNS Service:

```bash
kubectl get svc -n kube-system
```

Check DNS-related logs:

```bash
kubectl logs -n kube-system -l k8s-app=kube-dns
```

The exact labels and DNS deployment configuration can vary by cluster.

---

## 7.6 Endpoints and EndpointSlices

### What are Endpoints?

A Service needs to know which Pods should receive traffic.

Kubernetes maintains information about the network endpoints associated with Services.

For example:

```text
backend-service
       |
       |---- 10.244.1.5:8080
       |
       |---- 10.244.1.6:8080
       |
       |---- 10.244.2.8:8080
```

These are the backend Pod IP addresses and ports.

### Check Endpoints

```bash
kubectl get endpoints backend-service
```

Example output:

```text
NAME              ENDPOINTS
backend-service   10.244.1.5:8080,10.244.1.6:8080
```

The traditional Endpoints API is deprecated in newer Kubernetes versions. EndpointSlices are the recommended API for tracking Service endpoints.

### What are EndpointSlices?

EndpointSlices store information about the endpoints behind a Service.

They improve scalability when a Service has many backend Pods.

Check EndpointSlices:

```bash
kubectl get endpointslices
```

Filter by Service name:

```bash
kubectl get endpointslices \
  -l kubernetes.io/service-name=backend-service
```

### Why Are Endpoints Important?

Suppose your Service exists, but no Pods receive traffic.

One possible reason is that the Service selector does not match the Pod labels.

Check:

```bash
kubectl get pods --show-labels
```

Check Service selector:

```bash
kubectl describe service backend-service
```

Check EndpointSlices:

```bash
kubectl get endpointslices \
  -l kubernetes.io/service-name=backend-service
```

If there are no ready endpoints, investigate:

- Incorrect Service selector.
- Incorrect Pod labels.
- Pods not ready.
- Incorrect target port.
- Readiness probe failures.

---

### 7.6.1 Service Without a Selector

Normally, Kubernetes automatically finds Pods using the Service selector.

But sometimes you want a Service to point to an external server.

For example:

```text
Kubernetes Application
        |
        v
External Database
   203.0.113.50
```

You can create a Service without a selector and manually manage its EndpointSlice.

### Service YAML

```yaml
apiVersion: v1
kind: Service

metadata:
  name: external-service

spec:
  ports:
    - name: http
      port: 80
      protocol: TCP
```

### EndpointSlice YAML

```yaml
apiVersion: discovery.k8s.io/v1
kind: EndpointSlice

metadata:
  name: external-service-1

  labels:
    kubernetes.io/service-name: external-service

addressType: IPv4

ports:
  - name: http
    protocol: TCP
    port: 80

endpoints:
  - addresses:
      - "203.0.113.50"

    conditions:
      ready: true
```

The IP address above is an example documentation address. Replace it with a reachable server IP in a real environment.

**Important:** The EndpointSlice name and Service name do not have to match. The `kubernetes.io/service-name` label connects the EndpointSlice to the Service.

---

## 7.7 Network Policies

### What is a NetworkPolicy?

A NetworkPolicy controls which network connections are allowed between Pods and other network endpoints.

Think of it like a firewall for Kubernetes Pods.

### Example

Suppose your application has three components:

```text
Frontend
   |
   v
Backend
   |
   v
Database
```

You want:

- Frontend to communicate with Backend.
- Backend to communicate with Database.
- Frontend should not communicate directly with Database.

NetworkPolicies can help implement these rules.

### Important Requirement

Your Kubernetes networking plugin (CNI) must support NetworkPolicies.

Examples of supporting implementations include:

- Calico
- Cilium
- Antrea

The standard Flannel plugin does not enforce Kubernetes NetworkPolicies by itself.

Installing a NetworkPolicy resource does not guarantee traffic filtering if the networking implementation does not enforce it.

---

### 7.7.1 Default Deny All Traffic

Suppose you want to block all incoming and outgoing traffic for every Pod in the `production` namespace.

Create `deny-all.yaml`.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy

metadata:
  name: deny-all
  namespace: production

spec:
  podSelector: {}

  policyTypes:
    - Ingress
    - Egress
```

### Understand This YAML

```yaml
podSelector: {}
```

This selects all Pods in the NetworkPolicy's namespace.

```yaml
policyTypes:
  - Ingress
  - Egress
```

This tells Kubernetes that the policy applies to both incoming and outgoing traffic.

### Create Policy

```bash
kubectl apply -f deny-all.yaml
```

Check:

```bash
kubectl get networkpolicies -n production
```

**Important:** Default deny does not mean that every network packet in the cluster is blocked. It applies to traffic involving selected Pods, and some cluster traffic may be handled separately by the networking implementation.

---

### 7.7.2 Allow Frontend to Backend

Now suppose you want only frontend Pods to access backend Pods on port 8080.

First, understand the labels.

Frontend Pods:

```yaml
labels:
  role: frontend
```

Backend Pods:

```yaml
labels:
  role: backend
```

Create `allow-frontend-to-backend.yaml`.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy

metadata:
  name: allow-frontend-to-backend
  namespace: production

spec:
  podSelector:
    matchLabels:
      role: backend

  policyTypes:
    - Ingress

  ingress:
    - from:
        - podSelector:
            matchLabels:
              role: frontend

      ports:
        - protocol: TCP
          port: 8080
```

### Understand the YAML

```yaml
podSelector:
  matchLabels:
    role: backend
```

This policy applies to backend Pods.

```yaml
ingress:
  - from:
      - podSelector:
          matchLabels:
            role: frontend
```

Only Pods with the label `role: frontend` are allowed to initiate the matching incoming connections.

```yaml
ports:
  - protocol: TCP
    port: 8080
```

The allowed incoming traffic must use TCP port 8080.

### Traffic Flow

```text
Frontend Pod
     |
     | Allowed
     v
Backend Pod:8080


Other Pod
     |
     | Not allowed by this rule
     X
Backend Pod:8080
```

Remember that NetworkPolicy rules are additive. Other policies selecting the backend Pods may also allow traffic.

---

### 7.7.3 Allow Backend to Database

Suppose your database Pods have this label:

```yaml
labels:
  role: database
```

You want backend Pods to access the database on TCP port 5432.

Create `allow-backend-to-database.yaml`.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy

metadata:
  name: allow-backend-to-database
  namespace: production

spec:
  podSelector:
    matchLabels:
      role: database

  policyTypes:
    - Ingress

  ingress:
    - from:
        - podSelector:
            matchLabels:
              role: backend

      ports:
        - protocol: TCP
          port: 5432
```

### Complete Application Flow

```text
Frontend
    |
    | TCP 8080
    v
Backend
    |
    | TCP 5432
    v
Database
```

The frontend cannot directly connect to the database unless another policy allows that traffic.

---

### 7.7.4 Allow DNS Traffic

One important problem with default-deny egress policies is that they can block DNS queries.

If Pods cannot communicate with DNS, they may fail to resolve Service names.

You may need to allow DNS traffic explicitly.

Example for CoreDNS Pods labelled `k8s-app: kube-dns` in the `kube-system` namespace:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy

metadata:
  name: allow-dns
  namespace: production

spec:
  podSelector: {}

  policyTypes:
    - Egress

  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system

          podSelector:
            matchLabels:
              k8s-app: kube-dns

      ports:
        - protocol: UDP
          port: 53

        - protocol: TCP
          port: 53
```

**Important:** Check your cluster's actual DNS Pod labels and network configuration before using this example.

---

### 7.7.5 NetworkPolicy Important Rules

| Field | Meaning |
|---|---|
| `podSelector` | Selects Pods in the policy namespace |
| `namespaceSelector` | Selects namespaces using labels |
| `ipBlock` | Selects an IP range |
| `ingress` | Controls incoming traffic |
| `egress` | Controls outgoing traffic |
| `policyTypes` | Defines whether the policy controls Ingress, Egress, or both |

### AND vs OR in NetworkPolicy

This is an important interview topic.

**Separate entries inside `from` mean OR.**

Example:

```yaml
from:
  - podSelector:
      matchLabels:
        role: frontend

  - namespaceSelector:
      matchLabels:
        env: production
```

Meaning:

Allow traffic from:

- Matching frontend Pods in the same namespace, OR
- Pods in namespaces labelled `env: production`.

**Selectors inside the same entry mean AND.**

Example:

```yaml
from:
  - namespaceSelector:
      matchLabels:
        env: production

    podSelector:
      matchLabels:
        role: frontend
```

Meaning:

Allow traffic only from frontend Pods inside namespaces labelled `env: production`.

### Important Note

A NetworkPolicy that selects Pods in one namespace cannot automatically control every possible external network path. Actual enforcement also depends on the CNI implementation and cluster networking.

---

## 7.8 Multi-Port Services

Sometimes one application exposes multiple ports.

For example:

- HTTP: 8080
- HTTPS: 8443
- Metrics: 9090

You can expose all these ports using one Service.

### YAML Example

```yaml
apiVersion: v1
kind: Service

metadata:
  name: multi-port-service

spec:
  selector:
    app: my-app

  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: 8080

    - name: https
      protocol: TCP
      port: 443
      targetPort: 8443

    - name: metrics
      protocol: TCP
      port: 9090
      targetPort: 9090
```

### Understand

| Service Port | Pod Port | Purpose |
|---|---|---|
| 80 | 8080 | HTTP |
| 443 | 8443 | HTTPS |
| 9090 | 9090 | Metrics |

Each Service port must have a unique name when a Service exposes multiple ports.

---

## 7.9 Session Affinity

### What is Session Affinity?

Session affinity controls whether requests from the same client are directed to the same backend Pod.

By default, Kubernetes Services generally distribute connections across available endpoints.

Suppose you have 3 Pods:

```text
           Service
              |
       ----------------
       |      |       |
      Pod1   Pod2    Pod3
```

Without session affinity, different connections from the same client may reach different Pods.

With ClientIP session affinity, connections from the same client IP are directed to the same Pod while the affinity remains valid and that endpoint is available.

### YAML Example

```yaml
apiVersion: v1
kind: Service

metadata:
  name: sticky-service

spec:
  selector:
    app: my-app

  sessionAffinity: ClientIP

  sessionAffinityConfig:
    clientIP:
      timeoutSeconds: 10800

  ports:
    - port: 80
      targetPort: 8080
```

### Important Fields

| Field | Meaning |
|---|---|
| `sessionAffinity: ClientIP` | Uses the client IP to maintain affinity |
| `timeoutSeconds` | Affinity timeout in seconds |
| `10800` | 3 hours |

**Important:** Session affinity is not a replacement for proper session storage. For scalable applications, storing sessions in a shared database or cache is often a better approach.

---

## 7.10 Ingress: An Important Networking Concept

Ingress is an API object that defines rules for HTTP and HTTPS traffic entering a Kubernetes cluster.

It is commonly used when multiple applications need to be exposed through one external entry point.

### Example

Suppose you have two applications:

```text
https://example.com/frontend
https://example.com/api
```

Both can be routed through an Ingress controller.

### Architecture

```text
             Internet
                 |
                 v
          Load Balancer
                 |
                 v
          Ingress Controller
                 |
          -----------------
          |               |
          v               v
      Frontend         Backend
       Service          Service
          |               |
          v               v
      Frontend Pods    Backend Pods
```

### Important Difference

Ingress is not a Service type.

It is a Kubernetes API resource.

An Ingress controller, such as NGINX Ingress Controller or AWS Load Balancer Controller, is needed to implement the routing rules.

Creating an Ingress resource alone does not automatically make it work.

Ingress primarily handles HTTP and HTTPS routing.

For newer Kubernetes networking capabilities, Gateway API is also worth learning.

---

## 7.11 Service vs Ingress

| Feature | Service | Ingress |
|---|---|---|
| Purpose | Provides access to Pods | Defines HTTP/HTTPS routing rules |
| Layer | Usually Layer 4 | Layer 7 |
| Main use | Internal communication and exposure | Host/path-based routing |
| Example | ClusterIP, NodePort, LoadBalancer | `/api` to backend |

### Example

Service:

```text
backend-service:80
```

Ingress:

```text
example.com/api
       |
       v
backend-service
```

---

## 7.12 Real-World DevOps Architecture

Imagine you are deploying a Java application on AWS EKS.

Your architecture could look like this:

```text
                    Internet
                        |
                        v
                 AWS Load Balancer
                        |
                        v
                Ingress Controller
                        |
              ---------------------
              |                   |
              v                   v
        Frontend Service     Backend Service
              |                   |
              v                   v
        Frontend Pods        Java API Pods
                                  |
                                  v
                            Database Service
                                  |
                                  v
                             Database Pods
```

You can use:

| Component | Kubernetes Resource |
|---|---|
| Java API | Deployment |
| Frontend | Deployment |
| Backend access | ClusterIP Service |
| External HTTP/HTTPS access | Ingress or Gateway |
| Cloud load balancer | LoadBalancer Service or controller-managed integration |
| Database with stable identity | StatefulSet, when appropriate |
| Traffic restrictions | NetworkPolicy |
| Internal name resolution | CoreDNS |

---

## 7.13 Troubleshooting Kubernetes Networking

When an application cannot communicate with another application, follow a systematic approach.

### Step 1: Check Pods

```bash
kubectl get pods -o wide
```

Check:

- Are Pods running?
- Are Pods ready?
- What are their IP addresses?
- Which nodes are running them?

### Step 2: Check Services

```bash
kubectl get svc
```

Check:

- Does the Service exist?
- Is the ClusterIP assigned?
- Is the Service port correct?

### Step 3: Check Service Selector

```bash
kubectl describe svc backend-service
```

Check whether the selector matches the Pod labels.

### Step 4: Check Pod Labels

```bash
kubectl get pods --show-labels
```

If the Service selector does not match the Pod labels, it may not discover the Pods.

### Step 5: Check EndpointSlices

```bash
kubectl get endpointslices \
  -l kubernetes.io/service-name=backend-service
```

If no ready endpoints exist, check Pod readiness and label matching.

### Step 6: Check DNS

From a testing Pod:

```bash
nslookup backend-service
```

Or:

```bash
nslookup backend-service.default.svc.cluster.local
```

### Step 7: Check Application Port

Test the Service:

```bash
curl http://backend-service:80
```

If curl is unavailable in your testing container, use an appropriate debugging image.

### Step 8: Check NetworkPolicies

```bash
kubectl get networkpolicies -A
```

A NetworkPolicy may be blocking the traffic.

### Step 9: Check Application Logs

```bash
kubectl logs <pod-name>
```

### Common Networking Problems

| Problem | Possible Reason |
|---|---|
| Service not accessible | Incorrect Service configuration |
| No endpoints | Selector does not match Pod labels or Pods are not ready |
| DNS not working | CoreDNS issue or blocked DNS traffic |
| Connection refused | Application not listening on the expected port |
| Connection timeout | NetworkPolicy, routing, firewall, or network issue |
| LoadBalancer pending | Cloud integration, permissions, subnet, or provisioning issue |
| External access fails | Security group, firewall, routing, or load balancer configuration |

---

## 7.14 Practical Hands-On Lab

Let's create a simple Nginx application and expose it using a ClusterIP Service.

### Step 1: Create a Deployment

```bash
kubectl create deployment nginx-app --image=nginx
```

### Step 2: Scale It

```bash
kubectl scale deployment nginx-app --replicas=3
```

### Step 3: Check Pods

```bash
kubectl get pods -o wide
```

### Step 4: Expose the Deployment

```bash
kubectl expose deployment nginx-app \
  --name=nginx-service \
  --port=80 \
  --target-port=80 \
  --type=ClusterIP
```

### Step 5: Check Service

```bash
kubectl get svc
```

### Step 6: Create a Testing Pod

```bash
kubectl run test-client \
  --image=busybox:1.36 \
  --restart=Never \
  --command -- sleep 3600
```

### Step 7: Access Nginx Through Service DNS

```bash
kubectl exec test-client -- wget -qO- http://nginx-service
```

You should receive the Nginx welcome page HTML.

### Step 8: Test DNS

```bash
kubectl exec test-client -- nslookup nginx-service
```

### Step 9: Delete Resources

```bash
kubectl delete pod test-client
kubectl delete service nginx-service
kubectl delete deployment nginx-app
```

---

## 7.15 Interview Questions and Answers

### Q1. What is a Kubernetes Service?

A Service provides a stable network endpoint to access a group of Pods.

### Q2. Why do we need Services?

Pod IP addresses can change when Pods are recreated. Services provide a stable way to communicate with applications.

### Q3. What are the different types of Services?

ClusterIP, NodePort, LoadBalancer, and ExternalName.

A Headless Service is created using `clusterIP: None`.

### Q4. What is ClusterIP?

ClusterIP is the default Service type. It provides internal access within the cluster.

### Q5. What is NodePort?

NodePort exposes an application through a port on each node's IP address.

### Q6. What is LoadBalancer?

LoadBalancer exposes a Service through a cloud-managed external load balancer, when supported by the cluster integration.

### Q7. What is ExternalName?

ExternalName creates a DNS alias to an external hostname.

### Q8. What is a Headless Service?

A Headless Service has no ClusterIP and can return individual Pod IP addresses through DNS.

### Q9. What is CoreDNS?

CoreDNS is commonly used as the DNS server inside Kubernetes. It helps Pods resolve Service names.

### Q10. What is the difference between port and targetPort?

`port` is the port exposed by the Service.

`targetPort` is the destination port on the Pod.

### Q11. What are EndpointSlices?

EndpointSlices store information about the network endpoints behind a Service.

They are the recommended replacement for the older Endpoints API.

### Q12. What is a NetworkPolicy?

A NetworkPolicy controls allowed incoming and outgoing network traffic for selected Pods.

### Q13. Does every CNI support NetworkPolicy?

No. The networking implementation must support NetworkPolicy enforcement.

### Q14. What is Ingress?

Ingress defines rules for routing external HTTP and HTTPS traffic to Services inside the cluster.

An Ingress controller is required to implement those rules.

### Q15. What is Session Affinity?

Session Affinity helps direct connections from the same client IP to the same backend Pod.

### Q16. Why is a Service showing no endpoints?

Possible reasons:

- Incorrect Service selector.
- Pod labels do not match.
- Pods are not ready.
- Pods have failed readiness probes.

### Q17. How do you troubleshoot Service connectivity?

I check the Pods, Service configuration, selectors, EndpointSlices, DNS, application ports, NetworkPolicies, and application logs.

### Q18. What is the difference between Service and Ingress?

A Service provides network access to Pods. Ingress defines HTTP/HTTPS routing rules to Services.

---

## 7.16 Quick Revision

```text
Kubernetes Networking:
Allows communication between Pods, Services, Nodes, and external systems.

CNI:
Provides Pod networking.

Service:
Provides a stable endpoint to access Pods.

ClusterIP:
Internal Service access.

NodePort:
Access through node IP and port.

LoadBalancer:
Access through cloud load balancer.

ExternalName:
DNS alias to an external hostname.

Headless Service:
Allows direct Pod discovery through DNS.

CoreDNS:
Provides DNS resolution inside Kubernetes.

EndpointSlice:
Stores Service backend endpoint information.

NetworkPolicy:
Controls allowed Pod network traffic.

Ingress:
Defines HTTP/HTTPS routing rules.
```

### Important Commands

```bash
# Pods
kubectl get pods -o wide
kubectl get pods --show-labels
kubectl describe pod <pod-name>

# Services
kubectl get svc
kubectl describe svc <service-name>

# Endpoints and EndpointSlices
kubectl get endpoints
kubectl get endpointslices

# Network Policies
kubectl get networkpolicies
kubectl describe networkpolicy <policy-name>

# DNS testing
kubectl exec <pod-name> -- nslookup kubernetes.default

# Logs
kubectl logs <pod-name>

# Events
kubectl get events --sort-by=.metadata.creationTimestamp

# Port forwarding for local testing
kubectl port-forward svc/<service-name> 8080:80
```

---

**Previous:** [← Module 06: Workload Controllers](./06-workload-controllers.md)

**Next:** [Module 08: Storage and Volumes →](./08-storage-volumes.md)

