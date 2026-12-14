# Module 01: Introduction to Kubernetes & Container Orchestration

## 1. What is Kubernetes?

**Kubernetes (K8s)** is an open-source container orchestration platform.

In simple words, Kubernetes helps us manage multiple containers automatically.

It can:
- Deploy applications.
- Start and stop containers.
- Restart failed containers.
- Increase or decrease application replicas.
- Distribute traffic between application instances.
- Manage application configuration.
- Manage persistent storage.

### What is Container Orchestration?

First, understand two things:

**Container:** A container packages an application along with its dependencies so that it can run consistently in different environments.

Example: Docker containers.

**Orchestration:** Managing multiple containers automatically.

Imagine you have 100 containers running on 10 servers. Managing all of them manually would be difficult.

Kubernetes automates this management.

### History of Kubernetes

- Originally developed by Google.
- Inspired by Google's internal system called Borg.
- Donated to the Cloud Native Computing Foundation (CNCF) in 2014.
- Written in Go (Golang).
- Commonly abbreviated as K8s.

Why K8s?

K + 8 letters + s = Kubernetes.

Official website: https://kubernetes.io

---

## 2. Why Do We Need Kubernetes?

Let's understand how application deployment evolved.

### 2.1 Traditional Deployment (Physical Servers)

Earlier, applications were deployed directly on physical servers.

Example:

You have one physical server running three applications:
- Application A
- Application B
- Application C

**Problems:**
- Applications could have dependency conflicts.
- Server resources were not used efficiently.
- Scaling required additional physical hardware.
- Application isolation was difficult.

### 2.2 Virtual Machine Deployment

To solve some of these problems, virtualization was introduced.

A hypervisor allows multiple Virtual Machines (VMs) to run on one physical server.

Example:

One physical server:
- VM 1 → Application A
- VM 2 → Application B
- VM 3 → Application C

Each VM has its own operating system.

**Problems:**
- VMs consume more resources.
- They require more storage and memory.
- Startup takes longer compared with containers.

### 2.3 Container Deployment

Docker introduced a popular way to package applications into lightweight containers.

Example:

One physical server:
- Container 1 → Application A
- Container 2 → Application B
- Container 3 → Application C

Containers share the host operating system kernel but keep applications isolated.

**Advantages:**
- Lightweight.
- Faster startup.
- Portable.
- Better resource utilization.
- Easy to deploy.

However, a new problem appeared.

**How do we manage hundreds or thousands of containers?**

This is where Kubernetes comes in.

---

## 3. Problems Kubernetes Solves

Imagine your company has an application running inside 100 containers.

You need to manage the following situations:

| Problem | Kubernetes Solution |
|---|---|
| Container crashes | Self-healing |
| Application needs more instances | Scaling |
| Traffic increases | Load balancing |
| Containers need to communicate | Service Discovery |
| Application needs an update | Rolling Updates |
| Application configuration changes | ConfigMaps |
| Passwords and tokens need management | Secrets |
| Application needs persistent data | Persistent Volumes |
| Containers need to run on different servers | Scheduling |

### 3.1 Self-Healing

Suppose your application has three running Pods.

If one Pod crashes, Kubernetes detects the problem and attempts to create a replacement to maintain the desired replica count.

### 3.2 Scaling

Suppose your application normally needs three replicas.

During high traffic, you may need ten replicas.

Kubernetes supports scaling manually or automatically using mechanisms such as Horizontal Pod Autoscaler (HPA).

### 3.3 Load Balancing

Suppose you have three application Pods.

Kubernetes Service provides a stable network endpoint and distributes traffic among eligible Pods.

### 3.4 Rolling Updates

Suppose your application is running version 1.

You want to deploy version 2.

Kubernetes can gradually replace old application Pods with new ones instead of replacing everything simultaneously.

### 3.5 Rollback

Suppose version 2 has a problem.

Kubernetes Deployment supports rolling back to an earlier revision.

---

## 4. Kubernetes vs Other Container Orchestrators

Container orchestration tools help manage containerized applications.

Some examples are:

- Kubernetes
- Docker Swarm
- HashiCorp Nomad
- Apache Mesos

| Feature | Kubernetes | Docker Swarm |
|---|---|---|
| Complexity | High | Low |
| Learning curve | Steeper | Easier |
| Scaling | Manual and automatic options | Primarily manual |
| Self-healing | Yes | Yes |
| Service discovery | Built-in DNS | Built-in |
| Community | Large ecosystem | Smaller ecosystem |
| Enterprise adoption | Very widely used | More limited |

**Important:** Kubernetes is widely adopted for managing containerized applications in production environments.

---

## 5. Important Kubernetes Terminology

Before learning Kubernetes architecture, understand these terms.

| Term | Simple Explanation |
|---|---|
| Cluster | A group of machines running Kubernetes |
| Node | A machine inside a Kubernetes cluster |
| Pod | The smallest deployable unit in Kubernetes |
| Container | Runs the application |
| Deployment | Manages application Pods and updates |
| ReplicaSet | Maintains the required number of Pod replicas |
| Service | Provides a stable network endpoint to access Pods |
| Namespace | Provides logical separation inside a cluster |
| ConfigMap | Stores non-sensitive configuration |
| Secret | Stores sensitive configuration data |
| Volume | Provides storage to containers |
| Ingress | Manages external HTTP/HTTPS access to Services |

We will understand each concept in detail in upcoming modules.

---

## 6. How Kubernetes Works: Declarative Approach

Kubernetes follows a **declarative model**.

What does declarative mean?

You tell Kubernetes what you want, and Kubernetes works to achieve that state.

For example:

You want three replicas of an Nginx application.

Instead of manually starting three containers, you create a YAML file describing your desired configuration.

### Example: Kubernetes Deployment YAML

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

### Understanding This YAML

| Field | Meaning |
|---|---|
| apiVersion | Kubernetes API version |
| kind | Type of Kubernetes resource |
| metadata | Resource information |
| name | Deployment name |
| replicas | Number of desired Pods |
| selector | Identifies which Pods belong to the Deployment |
| template | Defines how new Pods should be created |
| containers | Container configuration |
| image | Container image |
| containerPort | Port exposed by the container |

### What Happens After Applying This YAML?

Step 1: You create the YAML file.

Step 2: You submit it to the Kubernetes API Server.

Step 3: Kubernetes controllers observe the desired state.

Step 4: The Deployment controller creates a ReplicaSet.

Step 5: The ReplicaSet ensures that three Pods are created.

Step 6: The Scheduler selects suitable Nodes for the Pods.

Step 7: The Kubelet on each selected Node works with the container runtime to start the containers.

### Simple Flow

```text
User creates YAML
       |
       v
kubectl apply -f deployment.yaml
       |
       v
Kubernetes API Server
       |
       v
Deployment Controller
       |
       v
ReplicaSet
       |
       v
Scheduler selects Nodes
       |
       v
Kubelet
       |
       v
Container Runtime
       |
       v
3 Nginx Pods Running
```

### What Is Desired State and Current State?

**Desired State:** What you want Kubernetes to maintain.

Example: Three application Pods.

**Current State:** What is actually running in the cluster.

Example: Only two application Pods are running.

Kubernetes continuously works to reconcile the current state with the desired state.

If one Pod fails, Kubernetes attempts to create another Pod to maintain the desired count.

This process is called the **Reconciliation Loop**.

---

## 7. Kubernetes Distributions and Managed Services

Kubernetes can run on cloud platforms, physical servers, and local development environments.

### 7.1 Managed Kubernetes Services

Cloud providers manage important parts of Kubernetes infrastructure for you.

| Cloud Provider | Kubernetes Service |
|---|---|
| AWS | EKS (Elastic Kubernetes Service) |
| Azure | AKS (Azure Kubernetes Service) |
| Google Cloud | GKE (Google Kubernetes Engine) |
| DigitalOcean | DOKS |
| Oracle Cloud | OKE |

**Example: AWS EKS**

AWS provides a managed Kubernetes control plane.

You can run your application workloads on EC2 worker nodes or AWS Fargate.

### 7.2 Self-Managed Kubernetes

In self-managed Kubernetes, you take responsibility for setting up and maintaining the cluster components.

Popular tools:

| Tool | Purpose |
|---|---|
| kubeadm | Bootstraps Kubernetes clusters |
| K3s | Lightweight Kubernetes distribution |
| MicroK8s | Lightweight Kubernetes distribution |
| RKE2 | Kubernetes distribution from SUSE |

### 7.3 Local Kubernetes Environments

These tools help you practice Kubernetes on your laptop.

| Tool | Purpose |
|---|---|
| Minikube | Runs a local Kubernetes cluster |
| Kind | Runs Kubernetes nodes as Docker containers |
| Docker Desktop | Provides local Kubernetes support |
| K3d | Runs K3s inside Docker |

**For beginners:** Minikube and Kind are useful options for learning.

---

## 8. Kubernetes API and Resources

Kubernetes exposes an API through which users and tools communicate with the cluster.

Almost everything you create in Kubernetes is represented as an API resource.

Examples:
- Pod
- Deployment
- Service
- ConfigMap
- Secret
- Namespace

### Common API Groups

| API Group | Resources |
|---|---|
| core/v1 | Pod, Service, ConfigMap, Secret, Namespace |
| apps/v1 | Deployment, ReplicaSet, StatefulSet, DaemonSet |
| batch/v1 | Job, CronJob |
| networking.k8s.io/v1 | Ingress, NetworkPolicy |
| rbac.authorization.k8s.io/v1 | Role, ClusterRole, RoleBinding |
| storage.k8s.io/v1 | StorageClass, CSIDriver |
| autoscaling/v2 | HorizontalPodAutoscaler |
| policy/v1 | PodDisruptionBudget |

### Common Kubernetes YAML Structure

Most Kubernetes resource definitions contain these fields:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: my-pod
  namespace: default

  labels:
    app: my-app

spec:
  containers:
    - name: nginx
      image: nginx

status: {}
```

Understanding the fields:

- **apiVersion:** Specifies which Kubernetes API version to use.
- **kind:** Specifies the resource type.
- **metadata:** Contains resource information such as name, labels, and namespace.
- **spec:** Describes the desired configuration.
- **status:** Represents the actual state maintained by Kubernetes.

Note: You generally define `spec` in your YAML. Kubernetes populates and updates `status` automatically.

---

## 9. Kubernetes Ecosystem

Kubernetes works with many additional tools to support production DevOps environments.

| Category | Tools | Purpose |
|---|---|---|
| Container Runtime | containerd, CRI-O | Runs containers |
| Container Networking | Calico, Cilium, Flannel | Provides Pod networking |
| Container Storage | Rook, Longhorn | Provides storage solutions |
| Monitoring | Prometheus, Grafana | Monitors cluster and applications |
| Logging | Loki, Fluent Bit, ELK | Collects and manages logs |
| CI/CD | Jenkins, Tekton | Automates application delivery |
| GitOps | Argo CD, Flux | Synchronizes applications from Git |
| Package Management | Helm | Installs and manages Kubernetes applications |
| Security | Trivy, Falco, OPA | Helps secure container and Kubernetes environments |

### Example: DevOps Workflow

Imagine you have a Java Spring Boot application.

1. Developer pushes code to GitHub.
2. Jenkins starts the CI/CD pipeline.
3. Jenkins builds the application.
4. Docker creates a container image.
5. The image is pushed to Amazon ECR.
6. Kubernetes runs the application.
7. Helm manages Kubernetes application configuration.
8. Argo CD synchronizes deployment configuration from Git.
9. Prometheus collects metrics.
10. Grafana displays monitoring dashboards.
11. Loki can collect and store application logs.

This is an example of how Kubernetes fits into a modern DevOps ecosystem.

---

## 10. Important Key Takeaways

1. Kubernetes is an open-source container orchestration platform.
2. K8s is the short form of Kubernetes.
3. Kubernetes automates deployment, scaling, and management of containers.
4. A Pod is the smallest deployable unit in Kubernetes.
5. A Node is a machine inside a Kubernetes cluster.
6. A Cluster is a group of Kubernetes nodes.
7. Deployment manages application updates and ReplicaSets.
8. Service provides stable network access to Pods.
9. Kubernetes follows a declarative approach.
10. Kubernetes continuously reconciles actual state with desired state.
11. EKS, AKS, and GKE are managed Kubernetes services.
12. Prometheus, Grafana, Helm, Jenkins, and Argo CD are commonly used with Kubernetes.

---

## 11. Interview Questions and Answers

### Q1. What is Kubernetes?

Kubernetes is an open-source container orchestration platform used to automate the deployment, scaling, and management of containerized applications.

### Q2. Why do we need Kubernetes?

We need Kubernetes to manage containers at scale. It provides features such as self-healing, scaling, service discovery, load balancing, and rolling updates.

### Q3. What is container orchestration?

Container orchestration is the automated management of containerized applications, including deployment, scaling, networking, and recovery.

### Q4. What is the difference between Docker and Kubernetes?

Docker is commonly used to build and run containers.

Kubernetes is used to orchestrate and manage containerized applications across a cluster of machines.

### Q5. What is a Kubernetes cluster?

A Kubernetes cluster is a collection of machines called Nodes that work together to run containerized applications.

### Q6. What is a Pod?

A Pod is the smallest deployable unit in Kubernetes. It contains one or more closely related containers that share networking and storage resources.

### Q7. What is self-healing in Kubernetes?

Self-healing means Kubernetes detects certain failures and attempts to restore the desired state by restarting containers or replacing failed Pods.

### Q8. What is declarative configuration?

Declarative configuration means specifying the desired state of a resource instead of manually describing every action required to achieve it.

### Q9. What is the difference between EKS and self-managed Kubernetes?

EKS is AWS's managed Kubernetes service, where AWS manages the control plane. In a self-managed cluster, the team is responsible for managing the control plane and other cluster components.

### Q10. What happens if one of three Deployment Pods crashes?

The ReplicaSet controller detects that the actual number of Pods is lower than the desired number and attempts to create a replacement Pod.

---

## 12. Practical Knowledge Check

Try answering these questions yourself:

1. What is Kubernetes, and why do we need it?
2. What is the difference between a container and a virtual machine?
3. What is container orchestration?
4. What is the difference between Docker and Kubernetes?
5. What happens when a Pod crashes?
6. What is the difference between desired state and current state?
7. What is the purpose of a Deployment?
8. What is the difference between EKS, AKS, and GKE?
9. What is the role of Prometheus and Grafana?
10. Explain the Kubernetes deployment workflow using a simple diagram.

---

**Next Module:** Module 02 – Kubernetes Architecture Deep Dive

In the next module, we will understand the Control Plane, Worker Nodes, API Server, Scheduler, Controller Manager, etcd, Kubelet, Kube-proxy, and Container Runtime.
