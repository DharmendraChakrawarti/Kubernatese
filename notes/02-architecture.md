# Module 02: Kubernetes Architecture Deep Dive

## 1. What is Kubernetes Architecture?

Kubernetes architecture describes how different components work together to manage containerized applications.

A Kubernetes cluster has two major parts:

1. Control Plane
2. Worker Nodes

### 1.1 Control Plane

The Control Plane is the brain of Kubernetes.

It manages the entire cluster.

Its responsibilities include:
- Managing the cluster.
- Accepting user requests.
- Scheduling Pods on Worker Nodes.
- Monitoring the desired state.
- Maintaining cluster configuration.

### 1.2 Worker Nodes

Worker Nodes are machines where our applications actually run.

Their responsibilities include:
- Running Pods.
- Running containers.
- Managing application networking.
- Reporting node and Pod status to the Control Plane.

**Easy way to remember:**

- Control Plane = Brain of Kubernetes.
- Worker Node = Runs your applications.

---

## 2. Kubernetes Architecture Diagram

```text
                 KUBERNETES CLUSTER
+------------------------------------------------------+
|                                                      |
|                 CONTROL PLANE                        |
|                                                      |
|  +-------------+  +----------+  +----------------+   |
|  | API Server  |  |  etcd    |  |   Scheduler    |   |
|  +-------------+  +----------+  +----------------+   |
|                                                      |
|          +---------------------------+               |
|          | Controller Manager        |               |
|          +---------------------------+               |
|                                                      |
|          +---------------------------+               |
|          | Cloud Controller Manager  |               |
|          +---------------------------+               |
|                                                      |
+------------------------------------------------------+
                  |
          Kubernetes API
                  |
       +----------+----------+
       |                     |
       v                     v
+------------------+  +------------------+
|   WORKER NODE 1  |  |   WORKER NODE 2  |
|                  |  |                  |
|  +------------+  |  |  +------------+  |
|  |   Pod 1    |  |  |  |   Pod 3    |  |
|  +------------+  |  |  +------------+  |
|                  |  |                  |
|  +------------+  |  |  +------------+  |
|  |   Pod 2    |  |  |  |   Pod 4    |  |
|  +------------+  |  |  +------------+  |
|                  |  |                  |
|  Kubelet         |  |  Kubelet         |
|  Kube-proxy      |  |  Kube-proxy      |
|  Container       |  |  Container       |
|  Runtime         |  |  Runtime         |
+------------------+  +------------------+
```

The Control Plane manages the cluster, while Worker Nodes run application workloads.

---

# 3. Control Plane Components

There are five important Control Plane components:

1. kube-apiserver
2. etcd
3. kube-scheduler
4. kube-controller-manager
5. cloud-controller-manager

Let's understand each one.

## 3.1 kube-apiserver

**What is API Server?**

The API Server is the central communication point of Kubernetes.

Whenever you execute a Kubernetes command using kubectl, your request goes to the API Server.

Example:

```bash
kubectl get pods
```

What happens?

1. kubectl sends a request to the API Server.
2. API Server authenticates the request.
3. It checks whether the user has permission.
4. It processes the request.
5. It returns the result.

### Main responsibilities

- Accepts requests from kubectl and other clients.
- Provides the Kubernetes REST API.
- Performs authentication.
- Performs authorization.
- Runs admission control.
- Validates API requests.
- Communicates with etcd to store and retrieve cluster data.

**Important points:**

- Default secure API Server port: `6443`.
- It is the front end of the Kubernetes Control Plane.
- It is the only Control Plane component that directly communicates with etcd.

### Request flow

```text
        User
         |
         v
       kubectl
         |
         v
     API Server
         |
         v
   Authentication
         |
         v
   Authorization
         |
         v
  Admission Control
         |
         v
   Store in etcd
```

### Interview Question

**Q: What happens when you execute kubectl get pods?**

Answer:

When we execute `kubectl get pods`, kubectl sends an API request to the Kubernetes API Server. The API Server processes the request, retrieves the required Pod information from the cluster state, and returns the result to kubectl.

---

## 3.2 etcd

**What is etcd?**

etcd is a distributed key-value database used by Kubernetes to store cluster data.

In simple words, etcd is the database of Kubernetes.

It stores information such as:

- Pod configurations.
- Deployment configurations.
- Service configurations.
- Secrets.
- ConfigMaps.
- Cluster configuration and state.

### Why do we need etcd?

Imagine you create a Deployment with three replicas.

Kubernetes needs to remember:

- Deployment name.
- Container image.
- Required number of replicas.
- Labels and selectors.
- Other configuration details.

This information is stored in etcd through the API Server.

### Important points

- etcd is a distributed key-value store.
- It uses the Raft consensus algorithm.
- It helps maintain consistent cluster data.
- It is critical for disaster recovery.
- Regular backups are important.

### etcd Ports

| Port | Purpose |
|---|---|
| 2379 | Client communication |
| 2380 | Communication between etcd members |

### What is the Raft Algorithm?

Raft is a consensus algorithm used by etcd to keep data consistent across multiple members.

In simple words, multiple etcd members coordinate so they agree on the cluster's stored data.

For example, in a three-member etcd cluster, a majority of members must be available to maintain quorum.

### What happens if etcd fails?

If etcd becomes unavailable:

- Kubernetes cannot reliably read or write cluster state.
- New changes to cluster configuration may fail.
- Existing workloads may continue running on Worker Nodes.
- Cluster management and recovery operations can be affected.

### etcd Backup

In a self-managed Kubernetes cluster, you can take an etcd snapshot using `etcdctl`.

Example:

```bash
ETCDCTL_API=3 etcdctl snapshot save /backup/snapshot.db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key
```

This command creates an etcd snapshot.

Note: The paths and certificates depend on your cluster setup. Run this from an environment that has the appropriate etcd access and permissions.

### Interview Question

**Q: What is etcd in Kubernetes?**

Answer:

etcd is a distributed key-value store that stores Kubernetes cluster configuration and state. It is a critical component because the Kubernetes API Server uses it to persist cluster data.

---

## 3.3 kube-scheduler

**What is kube-scheduler?**

The Scheduler decides which Worker Node should run a newly created Pod.

Important: Scheduler does not actually run the Pod or start its container.

It only selects a suitable Node.

### Example

Imagine your cluster has three Worker Nodes.

```text
Worker Node 1:
CPU Available: 2 cores
Memory Available: 4 GB

Worker Node 2:
CPU Available: 4 cores
Memory Available: 8 GB

Worker Node 3:
CPU Available: 1 core
Memory Available: 2 GB
```

You create a Pod that requests:

- CPU: 2 cores
- Memory: 3 GB

The Scheduler evaluates which Nodes can accommodate the Pod and selects a suitable Node.

### How does the Scheduler work?

It mainly uses two phases:

**1. Filtering**

The Scheduler removes Nodes that cannot run the Pod.

It checks things such as:
- Available resources.
- Node selectors.
- Taints and tolerations.
- Affinity and anti-affinity rules.
- Other scheduling constraints.

**2. Scoring**

The Scheduler scores the remaining suitable Nodes.

It selects a Node based on scheduling policies and scores.

### Flow

```text
       New Pod Created
              |
              v
          Scheduler
              |
              v
          Filtering
              |
              v
        Suitable Nodes
              |
              v
           Scoring
              |
              v
       Select Best Node
              |
              v
        Pod Assigned
```

### Interview Question

**Q: What is the role of kube-scheduler?**

Answer:

kube-scheduler is responsible for selecting a suitable Worker Node for newly created Pods based on resource availability, scheduling constraints, affinity rules, and other policies.

---

## 3.4 kube-controller-manager

**What is Controller Manager?**

Controller Manager runs different controllers that continuously monitor the cluster and work to maintain the desired state.

Remember our previous module:

Kubernetes follows a declarative approach.

You define what you want, and Kubernetes tries to maintain that state.

Controller Manager plays an important role in this process.

### Example

You create a Deployment with three replicas.

```yaml
spec:
  replicas: 3
```

Suppose only two Pods are running.

The relevant controllers detect that the actual state does not match the desired state.

The ReplicaSet controller attempts to create another Pod.

Now the cluster works towards the required three replicas.

### Important Controllers

| Controller | Responsibility |
|---|---|
| Node Controller | Monitors Node health |
| ReplicaSet Controller | Maintains the desired Pod replica count |
| Deployment Controller | Manages Deployment updates and rollouts |
| Job Controller | Manages Job execution |
| ServiceAccount Controller | Manages ServiceAccounts |
| Endpoints Controller | Updates Service endpoint information |

### How does it work?

```text
Desired State: 3 Pods
        |
        v
Current State: 2 Pods
        |
        v
Controller Detects Difference
        |
        v
Attempts to Create 1 Pod
        |
        v
Current State: 3 Pods
```

This continuous process is called the **Reconciliation Loop**.

### Interview Question

**Q: What is the difference between kube-scheduler and kube-controller-manager?**

Answer:

The Scheduler selects a suitable Node for a Pod.

The Controller Manager runs controllers that continuously monitor resources and work to maintain the desired state.

---

## 3.5 cloud-controller-manager

**What is Cloud Controller Manager?**

Cloud Controller Manager integrates Kubernetes with cloud providers such as AWS, Azure, and Google Cloud.

It allows Kubernetes to communicate with cloud infrastructure.

### Responsibilities

- Integrates Kubernetes with cloud providers.
- Helps manage cloud load balancers.
- Manages cloud routes where supported.
- Helps identify and manage cloud-backed Nodes.

### Example: AWS EKS

Suppose you create a Kubernetes Service of type LoadBalancer.

The AWS cloud integration can provision an AWS load balancer for that Service, depending on the configured controller and infrastructure.

### Supported Cloud Platforms

- AWS
- Azure
- Google Cloud

**Important:** Cloud Controller Manager is not required in every Kubernetes installation. Its use depends on the infrastructure and cloud integration.

---

# 4. Worker Node Components

Worker Nodes run our application workloads.

There are three major components:

1. kubelet
2. kube-proxy
3. Container Runtime

Let's understand them.

## 4.1 kubelet

**What is kubelet?**

kubelet is an agent that runs on every Worker Node.

Its responsibility is to make sure the Pods assigned to that Node are running as expected.

### Main responsibilities

- Communicates with the API Server.
- Receives Pod specifications.
- Ensures required containers are running.
- Works with the Container Runtime.
- Performs health checks.
- Reports Node and Pod status.

### Example

Suppose the Scheduler assigns a Pod to Worker Node 1.

The kubelet on Worker Node 1 receives the Pod specification and works with the Container Runtime to start the required containers.

### kubelet Port

Default secure port: `10250`.

### Important: Kubernetes Health Probes

kubelet executes health probes configured for containers.

There are three important probes:

| Probe | Purpose |
|---|---|
| Liveness Probe | Checks whether the application is alive |
| Readiness Probe | Checks whether the application can receive traffic |
| Startup Probe | Checks whether the application has completed startup |

We will understand these probes in detail in the Pods module.

### Interview Question

**Q: What is kubelet?**

Answer:

kubelet is an agent running on every Worker Node. It communicates with the API Server and ensures that the containers inside assigned Pods are running according to their specifications.

---

## 4.2 kube-proxy

**What is kube-proxy?**

kube-proxy is a network component that helps implement Kubernetes Service networking on Nodes.

It maintains network rules that allow traffic to reach the correct backend Pods.

### Example

Suppose you have three Nginx Pods:

```text
       Kubernetes Service
               |
       +-------+-------+
       |       |       |
       v       v       v
     Pod 1   Pod 2   Pod 3
```

Instead of directly accessing individual Pod IPs, users can access the Service.

kube-proxy helps implement the traffic-routing rules for this Service.

### Main responsibilities

- Maintains Service networking rules.
- Helps route Service traffic to backend Pods.
- Supports Service networking on Nodes.

### kube-proxy Modes

| Mode | Explanation |
|---|---|
| iptables | Uses Linux iptables rules |
| IPVS | Uses Linux IP Virtual Server |
| userspace | Legacy mode |

Modern Kubernetes installations commonly use iptables or IPVS where supported.

**Important:** Some networking implementations replace kube-proxy functionality, so kube-proxy is not mandatory in every cluster.

### Interview Question

**Q: What is the role of kube-proxy?**

Answer:

kube-proxy helps implement Kubernetes Service networking by maintaining network rules that route Service traffic to backend Pods.

---

## 4.3 Container Runtime

**What is a Container Runtime?**

A Container Runtime is the software responsible for running containers.

Kubernetes uses a Container Runtime to start and manage containers inside Pods.

### Common Container Runtimes

| Runtime | Description |
|---|---|
| containerd | Common container runtime used with Kubernetes |
| CRI-O | Lightweight runtime designed for Kubernetes |
| Docker Engine | Docker's container engine; Kubernetes no longer directly supports it as a built-in runtime since Kubernetes 1.24 |

### How does it work?

kubelet communicates with the Container Runtime through the Container Runtime Interface (CRI).

Example:

```text
kubelet
   |
   v
CRI
   |
   v
containerd
   |
   v
runc
   |
   v
Container
```

### What is CRI?

CRI stands for Container Runtime Interface.

It is an interface that allows kubelet to communicate with different container runtimes.

### What is runc?

runc is a low-level container runtime commonly used by containerd to create and run containers.

### Interview Question

**Q: What is the difference between Docker and containerd?**

Answer:

Docker is a platform and toolset for building and managing containers.

containerd is a container runtime that manages container lifecycle operations, including starting and stopping containers.

Kubernetes commonly uses containerd directly through CRI.

---

# 5. Kubernetes Add-on Components

Apart from Control Plane and Worker Node components, Kubernetes uses additional components to provide networking, DNS, and resource metrics.

## 5.1 CoreDNS

**What is CoreDNS?**

CoreDNS provides DNS services inside the Kubernetes cluster.

It allows applications to communicate using Service names instead of remembering IP addresses.

### Example

Suppose you have a backend Service:

```text
backend-service
```

A frontend Pod can communicate with it using its DNS name.

```text
backend-service.default.svc.cluster.local
```

Here:

- backend-service = Service name.
- default = Namespace.
- svc = Kubernetes Service DNS domain.
- cluster.local = Common default cluster domain.

### Why do we need CoreDNS?

Pod IP addresses can change when Pods are recreated.

Instead of depending on individual Pod IP addresses, applications can communicate using stable Service DNS names.

CoreDNS resolves those names.

---

## 5.2 CNI Plugin

**What is CNI?**

CNI stands for Container Network Interface.

It defines how container networking is configured.

A CNI plugin provides networking functionality for Kubernetes Pods.

### Popular CNI Plugins

| CNI Plugin | Purpose |
|---|---|
| Calico | Pod networking and network policies |
| Cilium | eBPF-based networking and security |
| Flannel | Pod networking |
| Amazon VPC CNI | Integrates Kubernetes Pods with AWS VPC networking |

### Why do we need CNI?

Imagine two Pods are running on different Worker Nodes.

They need to communicate with each other.

CNI provides the networking infrastructure that enables Pod communication.

---

## 5.3 Metrics Server

**What is Metrics Server?**

Metrics Server collects resource usage information from Kubernetes Nodes and Pods.

It provides CPU and memory metrics to Kubernetes components and commands.

### Example

You can use:

```bash
kubectl top nodes
```

To check Node resource usage.

```bash
kubectl top pods
```

To check Pod resource usage.

### Why do we need Metrics Server?

It is commonly used by Horizontal Pod Autoscaler (HPA) to make scaling decisions based on resource metrics such as CPU and memory utilization.

**Important:** Metrics Server is not a complete monitoring solution. For advanced monitoring, tools such as Prometheus and Grafana are commonly used.

---

# 6. Complete Pod Creation Flow

Now let's understand how all these components work together.

Suppose you want to deploy an Nginx application with three replicas.

You create a Deployment YAML file.

### Step 1: Create YAML

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: nginx-deployment

spec:
  replicas: 3

  selector:
    matchLabels:
      app: nginx

  template:
    metadata:
      labels:
        app: nginx

    spec:
      containers:
        - name: nginx
          image: nginx:1.25
          ports:
            - containerPort: 80
```

### Step 2: Apply YAML

```bash
kubectl apply -f deployment.yaml
```

kubectl sends the request to the API Server.

### Step 3: API Server

The API Server:
- Authenticates the request.
- Authorizes the request.
- Validates the resource.
- Processes admission control.
- Stores the desired configuration in etcd.

### Step 4: Deployment Controller

The Deployment Controller observes the new Deployment and creates a ReplicaSet.

### Step 5: ReplicaSet Controller

The ReplicaSet Controller creates three Pod objects because the desired replica count is three.

### Step 6: Scheduler

The Scheduler selects suitable Worker Nodes for the unscheduled Pods.

### Step 7: kubelet

The kubelet on each selected Node observes the assigned Pod and works to make it run.

### Step 8: Container Runtime

The Container Runtime pulls the Nginx image if necessary and starts the containers.

### Step 9: Status Update

kubelet reports the Pod and Node status to the API Server.

### Complete Flow Diagram

```text
        User
         |
         v
      kubectl
         |
         v
     API Server
         |
         v
  Authentication
         |
         v
  Authorization
         |
         v
  Admission Control
         |
         v
       etcd
         |
         v
 Deployment Controller
         |
         v
     ReplicaSet
         |
         v
  Create 3 Pod Objects
         |
         v
     Scheduler
         |
         v
 Select Worker Nodes
         |
         v
       kubelet
         |
         v
  Container Runtime
         |
         v
   Pull Container Image
         |
         v
   Start Containers
         |
         v
    Running Pods
         |
         v
   Status to API Server
```

**Important:** These steps describe the logical workflow. Kubernetes controllers and components work asynchronously rather than as one strictly sequential process.

---

# 7. Important Kubernetes Ports

These ports are useful for Kubernetes administration and troubleshooting.

| Component | Port | Purpose |
|---|---:|---|
| API Server | 6443 | Kubernetes API |
| etcd Client | 2379 | Client communication |
| etcd Peer | 2380 | etcd member communication |
| kubelet | 10250 | kubelet API |
| kube-scheduler | 10259 | Secure health and metrics endpoint |
| kube-controller-manager | 10257 | Secure health and metrics endpoint |
| NodePort | 30000-32767 | Default NodePort range |

**Note:** These are common default ports. Actual configurations may differ.

---

# 8. High Availability (HA) Architecture

## What is High Availability?

High Availability means designing a system so that it continues operating even if some components fail.

In Kubernetes, High Availability helps reduce the risk of cluster downtime.

### Why do we need HA?

Imagine your production application runs on a Kubernetes cluster.

If the only Control Plane machine fails, cluster management can be affected.

To reduce this risk, we can configure multiple Control Plane instances.

### Common HA Architecture

```text
              Users / kubectl
                     |
                     v
              Load Balancer
                     |
          +----------+----------+
          |          |          |
          v          v          v
       Master 1   Master 2   Master 3
          |          |          |
          +----------+----------+
                     |
                 Worker Nodes
                     |
          +----------+----------+
          |          |          |
          v          v          v
        Node 1     Node 2     Node 3
```

### Important HA Concepts

**1. Multiple Control Plane Nodes**

Multiple API Server instances provide redundancy.

**2. Load Balancer**

A load balancer distributes API requests across available API Server instances.

**3. etcd Quorum**

etcd requires a majority of its members to be available to maintain quorum.

Examples:

| etcd Members | Majority Required |
|---:|---:|
| 1 | 1 |
| 3 | 2 |
| 5 | 3 |

This is why three or five etcd members are commonly used in HA designs.

**4. Leader Election**

Some Kubernetes Control Plane components use leader election so that one active instance performs particular controller or scheduling responsibilities at a time.

### etcd Deployment Models

**Stacked etcd:**

etcd members run on the same machines as the Control Plane components.

**External etcd:**

etcd runs on separate machines from the Control Plane components.

---

# 9. Quick Revision Table

| Component | Simple Meaning |
|---|---|
| API Server | Entry point for Kubernetes requests |
| etcd | Kubernetes database |
| Scheduler | Selects a Node for a Pod |
| Controller Manager | Maintains desired state |
| Cloud Controller Manager | Integrates with cloud infrastructure |
| kubelet | Manages Pods on a Node |
| kube-proxy | Implements Service networking rules |
| Container Runtime | Runs containers |
| CoreDNS | Provides cluster DNS |
| CNI | Provides Pod networking |
| Metrics Server | Provides CPU and memory metrics |

### Easy Way to Remember

**Control Plane:**

- API Server = Communication
- etcd = Storage
- Scheduler = Placement
- Controller Manager = Desired state
- Cloud Controller Manager = Cloud integration

**Worker Node:**

- kubelet = Pod management
- kube-proxy = Service networking
- Container Runtime = Container execution

---

# 10. Real-World DevOps Example

Imagine your company deploys a Java Spring Boot application on AWS EKS.

Here is how the components work:

1. Developer pushes Java code to GitHub.
2. Jenkins builds the application.
3. Docker creates the container image.
4. Jenkins pushes the image to Amazon ECR.
5. Argo CD synchronizes Kubernetes manifests from Git.
6. API Server processes the Deployment configuration.
7. etcd stores the cluster configuration.
8. Deployment Controller creates a ReplicaSet.
9. Scheduler selects Worker Nodes.
10. kubelet starts containers through containerd.
11. CoreDNS provides Service discovery.
12. CNI provides Pod networking.
13. Prometheus collects application and cluster metrics.
14. Grafana displays monitoring dashboards.

This is how Kubernetes works with other DevOps tools in a real-world environment.

---

# 11. Interview Questions and Answers

### Q1. What are the main components of Kubernetes architecture?

Kubernetes architecture consists of a Control Plane and Worker Nodes.

Control Plane components include API Server, etcd, Scheduler, Controller Manager, and Cloud Controller Manager.

Worker Node components include kubelet, kube-proxy, and Container Runtime.

### Q2. What is the role of API Server?

API Server is the central communication point of Kubernetes. It processes requests from kubectl and other clients and communicates with etcd to persist cluster data.

### Q3. What is etcd?

etcd is a distributed key-value database that stores Kubernetes cluster configuration and state.

### Q4. What happens if etcd goes down?

Kubernetes may be unable to reliably read or write cluster state. Existing workloads may continue running, but cluster management and new changes can be affected.

### Q5. What is the difference between Scheduler and kubelet?

Scheduler selects the Worker Node where a Pod should run.

kubelet runs on the selected Node and works to ensure that the Pod's containers are running.

### Q6. What is the role of kube-proxy?

kube-proxy maintains network rules that allow traffic to reach backend Pods through Kubernetes Services.

### Q7. What is CRI?

CRI stands for Container Runtime Interface. It allows kubelet to communicate with supported container runtimes.

### Q8. What is CoreDNS?

CoreDNS provides DNS-based service discovery inside the Kubernetes cluster.

### Q9. What is CNI?

CNI stands for Container Network Interface. It provides the networking infrastructure required for Pod communication.

### Q10. What is Metrics Server?

Metrics Server collects CPU and memory usage metrics from Nodes and Pods and makes them available to Kubernetes components such as HPA.

### Q11. What is the difference between API Server and etcd?

API Server handles Kubernetes API requests.

etcd stores the persistent Kubernetes cluster data.

### Q12. What happens when a Pod is created?

The API Server processes the request, the Deployment and ReplicaSet controllers create the required Pod objects, the Scheduler selects Nodes, and kubelet works with the Container Runtime to start containers.

### Q13. What is High Availability in Kubernetes?

High Availability means running multiple redundant Control Plane components and designing the cluster to reduce downtime when individual components fail.

### Q14. Why is an odd number of etcd members recommended?

An odd number makes it easier to achieve a majority quorum while avoiding unnecessary members. Three and five members are common configurations.

### Q15. Does Scheduler start containers?

No. Scheduler only assigns Pods to Nodes. kubelet and the Container Runtime handle starting the containers.

---

# 12. Practical Knowledge Check

Try answering these questions without looking at the notes.

1. Explain Kubernetes architecture.
2. What is the difference between Control Plane and Worker Node?
3. Explain API Server with a real-world example.
4. Why is etcd important?
5. What happens if etcd becomes unavailable?
6. What is the role of kube-scheduler?
7. What is the difference between kubelet and kube-proxy?
8. What is CRI?
9. What is the purpose of CoreDNS?
10. What is the purpose of CNI?
11. How does Kubernetes create a Pod?
12. Explain the complete Pod creation workflow.
13. What is etcd quorum?
14. What is High Availability?
15. What is the difference between Stacked etcd and External etcd?

---

# 13. Important Commands for Revision

```bash
# Check cluster information
kubectl cluster-info

# List all nodes
kubectl get nodes

# List all Pods across namespaces
kubectl get pods -A

# Check system components
kubectl get pods -n kube-system

# Check detailed information about a Node
kubectl describe node <node-name>

# Check Kubernetes API resources
kubectl api-resources

# Check current Kubernetes configuration
kubectl config view
```

**Note:** These commands are useful for inspecting the cluster. Some Control Plane components may run as static Pods, while managed Kubernetes services may hide the underlying Control Plane infrastructure.

---

## Final Revision

Remember these five things:

1. API Server receives and processes Kubernetes requests.
2. etcd stores cluster data.
3. Scheduler selects Nodes for Pods.
4. Controller Manager maintains the desired state.
5. kubelet works with the Container Runtime to run application containers.

**Previous:** Module 01 – Introduction to Kubernetes

**Next:** Module 03 – Kubernetes Setup and Installation
