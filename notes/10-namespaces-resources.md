
# Module 10: Namespaces & Resource Management

**Level:** Intermediate  
**Objective:** Learn how to organize Kubernetes resources using Namespaces and control CPU, Memory and storage usage.

---

# 10.1 What are Namespaces?

A Namespace is a way to organize and separate resources inside a Kubernetes cluster.

Imagine you have one Kubernetes cluster used by three different teams:

- Development team
- Testing team
- Production team

You can create separate Namespaces for each environment.

```text
             Kubernetes Cluster
                     |
          -----------------------
          |          |          |
         DEV       STAGING    PRODUCTION
          |          |          |
        Pods       Pods       Pods
        Services   Services   Services
        Deploy     Deploy     Deploy
```

Each team can manage its resources inside its own Namespace.

### Why do we use Namespaces?

1. **Organization:** Separate resources based on teams or environments.
2. **Isolation:** Resources can be logically separated.
3. **Resource Management:** Apply CPU, memory and storage quotas.
4. **Access Control:** Give different permissions to different teams using RBAC.
5. **Security:** Apply policies to control communication and access.

**Important:** Namespaces provide logical isolation, not complete security isolation. For example, Pods in different Namespaces can communicate unless NetworkPolicies or other controls restrict them.

### Real-world example

Suppose your company has one EKS cluster.

You can organize it like this:

| Namespace | Purpose |
|---|---|
| dev | Development applications |
| staging | Testing applications |
| production | Live applications |
| monitoring | Prometheus and Grafana |
| logging | Loki and logging components |

This makes managing a large Kubernetes cluster easier.

---

## 10.1.1 Default Namespaces

When you create a Kubernetes cluster, Kubernetes provides some default Namespaces.

| Namespace | Purpose |
|---|---|
| default | Used when no Namespace is specified |
| kube-system | Contains Kubernetes system components |
| kube-public | Intended for publicly readable cluster information |
| kube-node-lease | Stores node heartbeat lease objects |

### Understanding each Namespace

**1. default**

If you create a Pod without specifying a Namespace, Kubernetes creates it in the `default` Namespace.

Example:

```bash
kubectl run nginx --image=nginx
```

This creates the Pod in the default Namespace.

**2. kube-system**

Contains Kubernetes system components such as:

- CoreDNS
- kube-proxy
- Other cluster system components

You should not randomly delete resources from this Namespace.

**3. kube-public**

A Namespace that is publicly readable by default.

It can contain information that should be accessible to all users.

**4. kube-node-lease**

Kubernetes uses Lease objects to track node heartbeats.

These help Kubernetes determine whether nodes are healthy and responding.

---

# 10.2 Managing Namespaces

## 10.2.1 Create Namespaces

You can create Namespaces using kubectl.

```bash
kubectl create namespace dev

kubectl create namespace staging

kubectl create namespace production
```

Check all Namespaces:

```bash
kubectl get namespaces
```

Short command:

```bash
kubectl get ns
```

## 10.2.2 Create Namespace using YAML

File: `namespace.yaml`

```yaml
apiVersion: v1
kind: Namespace

metadata:
  name: production

  labels:
    env: production
    team: backend
```

Explanation:

- `apiVersion: v1`: Kubernetes API version.
- `kind: Namespace`: Creates a Namespace.
- `metadata.name`: Namespace name.
- `labels`: Adds information to identify the Namespace.

Create it:

```bash
kubectl apply -f namespace.yaml
```

## 10.2.3 Deploy Applications inside a Namespace

Suppose you want to create an Nginx Pod inside the production Namespace.

```bash
kubectl run nginx \
  --image=nginx \
  --namespace=production
```

Check Pods in production:

```bash
kubectl get pods -n production
```

You can also use:

```bash
kubectl get pods --namespace=production
```

Both commands do the same thing.

## 10.2.4 Working with Different Namespaces

```bash
# Get Pods from default Namespace
kubectl get pods

# Get Pods from production Namespace
kubectl get pods -n production

# Get Pods from dev Namespace
kubectl get pods -n dev

# Get Pods from all Namespaces
kubectl get pods -A

# Get Services from all Namespaces
kubectl get services -A

# Get Deployments from all Namespaces
kubectl get deployments -A
```

**Important:**

`-n` means a specific Namespace.

`-A` means all Namespaces.

## 10.2.5 Set Default Namespace

Normally, you need to specify `-n dev` every time you execute a command.

You can change the default Namespace for your current kubectl context.

```bash
kubectl config set-context --current --namespace=dev
```

Now:

```bash
kubectl get pods
```

This command will show Pods from the dev Namespace.

To check your current context:

```bash
kubectl config get-contexts
```

To switch back to default:

```bash
kubectl config set-context --current --namespace=default
```

**Remember:** This changes your local kubectl context, not the Namespace of your Kubernetes cluster.

## 10.2.6 Delete a Namespace

```bash
kubectl delete namespace dev
```

**Warning:** Deleting a Namespace also deletes the namespaced resources inside it, such as Pods, Services, Deployments, ConfigMaps and Secrets.

Always check before deleting a production Namespace.

---

# 10.3 Namespace-scoped vs Cluster-scoped Resources

Kubernetes resources are divided into two categories.

### 1. Namespace-scoped resources

These resources belong to a particular Namespace.

Examples:

- Pods
- Deployments
- Services
- ConfigMaps
- Secrets
- PersistentVolumeClaims
- Roles
- RoleBindings
- NetworkPolicies

For example:

```bash
kubectl get pods -n production
```

This shows Pods belonging to production.

### 2. Cluster-scoped resources

These resources belong to the entire Kubernetes cluster, not an individual Namespace.

Examples:

- Nodes
- PersistentVolumes
- Namespaces
- StorageClasses
- ClusterRoles
- ClusterRoleBindings
- CustomResourceDefinitions (CRDs)

### Difference

| Namespace-scoped | Cluster-scoped |
|---|---|
| Pod | Node |
| Deployment | PersistentVolume |
| Service | StorageClass |
| ConfigMap | Namespace |
| Secret | ClusterRole |
| PVC | ClusterRoleBinding |

### How to check resource scope?

```bash
# Namespace-scoped resources
kubectl api-resources --namespaced=true

# Cluster-scoped resources
kubectl api-resources --namespaced=false
```

This is useful when troubleshooting Kubernetes resources.

---

# 10.4 What are Resource Requests and Limits?

Kubernetes runs multiple applications inside a cluster.

Every application consumes resources such as:

- CPU
- Memory

Suppose you deploy five applications on one Kubernetes cluster.

One application might consume too much CPU or memory and affect other applications.

To prevent this, Kubernetes provides Resource Requests and Limits.

Let's understand them.

## 10.4.1 Resource Requests

A Request specifies the amount of CPU or memory that Kubernetes uses when scheduling a container's Pod.

In simple words:

**Request = Resource amount Kubernetes considers when deciding where to place a Pod.**

Example:

```yaml
resources:
  requests:
    cpu: 100m
    memory: 128Mi
```

This means:

- CPU request: 100 millicores.
- Memory request: 128 MiB.

Kubernetes uses these values to find a suitable Node.

If a Node does not have enough available requested resources, Kubernetes may not schedule the Pod there.

## 10.4.2 Resource Limits

A Limit specifies the maximum CPU or memory a container can use.

Example:

```yaml
resources:
  limits:
    cpu: 500m
    memory: 256Mi
```

This means:

- Maximum CPU: 500 millicores.
- Maximum memory: 256 MiB.

If the application tries to use more resources:

**CPU:**
- The container is throttled.
- It is not normally killed just because it exceeds its CPU limit.

**Memory:**
- The container can be terminated with an OOMKilled status if it exceeds its memory limit and the kernel kills it.

### CPU and Memory Units

| Unit | Meaning |
|---|---|
| 1 CPU | One CPU core |
| 1000m | 1 CPU core |
| 500m | 0.5 CPU core |
| 100m | 0.1 CPU core |
| 1Gi | 1024 MiB |
| 1Mi | 1024 KiB |

Remember:

`m` means millicore for CPU.

`Mi` and `Gi` are memory units.

---

## 10.4.3 Complete Pod Example with Requests and Limits

File: `resource-pod.yaml`

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: resource-pod

spec:
  containers:
    - name: nginx
      image: nginx

      resources:
        requests:
          cpu: 100m
          memory: 128Mi

        limits:
          cpu: 500m
          memory: 256Mi
```

Create the Pod:

```bash
kubectl apply -f resource-pod.yaml
```

Check the Pod:

```bash
kubectl get pods
```

Check resource details:

```bash
kubectl describe pod resource-pod
```

If metrics-server is installed and working:

```bash
kubectl top pod resource-pod
```

This shows the current CPU and memory usage.

---

# 10.5 What is ResourceQuota?

A ResourceQuota controls the total amount of resources that can be consumed inside a Namespace.

Imagine you have a Kubernetes cluster with three environments.

| Namespace | Purpose |
|---|---|
| dev | Development |
| staging | Testing |
| production | Live application |

Suppose the development team starts deploying too many applications.

They might consume all available cluster resources.

To prevent this, you can set a ResourceQuota.

**ResourceQuota = Maximum total resource consumption allowed inside a Namespace.**

### Example

You want to allow the dev Namespace to use:

- Maximum CPU requests: 4 cores
- Maximum memory requests: 8 GiB
- Maximum CPU limits: 8 cores
- Maximum memory limits: 16 GiB
- Maximum Pods: 20

Create this YAML file.

File: `resource-quota.yaml`

```yaml
apiVersion: v1
kind: ResourceQuota

metadata:
  name: compute-quota
  namespace: dev

spec:
  hard:
    requests.cpu: "4"
    requests.memory: 8Gi

    limits.cpu: "8"
    limits.memory: 16Gi

    pods: "20"
    services: "10"
    persistentvolumeclaims: "5"

    configmaps: "20"
    secrets: "20"

    requests.storage: 100Gi
```

Create the ResourceQuota:

```bash
kubectl apply -f resource-quota.yaml
```

Check ResourceQuota:

```bash
kubectl get resourcequota -n dev
```

Get detailed information:

```bash
kubectl describe resourcequota compute-quota -n dev
```

### Understanding the Example

Suppose your dev Namespace has already consumed:

```text
CPU requests: 2 cores
Memory requests: 4 GiB
Pods: 10
```

Your quota allows:

```text
CPU requests: 4 cores
Memory requests: 8 GiB
Pods: 20
```

Therefore, the remaining quota is:

```text
CPU requests: 2 cores
Memory requests: 4 GiB
Pods: 10
```

If you try to create more resources than the available quota allows, Kubernetes rejects the request.

**Important:** When a ResourceQuota limits CPU or memory requests/limits, new containers generally need to specify the corresponding requests or limits, or receive defaults from a LimitRange. Otherwise, Kubernetes can reject the Pod creation.

---

# 10.6 What is LimitRange?

A LimitRange controls resource requests and limits for individual Pods or containers inside a Namespace.

Let's understand the difference.

Suppose your development team creates Pods without defining CPU and memory.

This can cause problems because applications may consume too many resources.

You can use LimitRange to define default values and enforce minimum and maximum resource requirements.

**LimitRange = Controls resource usage for individual containers, Pods or PVCs.**

### Example

You want every container in the dev Namespace to have:

Default CPU request: 100m

Default memory request: 128Mi

Default CPU limit: 500m

Default memory limit: 256Mi

You also want to restrict the maximum CPU and memory.

File: `limit-range.yaml`

```yaml
apiVersion: v1
kind: LimitRange

metadata:
  name: resource-limits
  namespace: dev

spec:
  limits:
    - type: Container

      default:
        cpu: 500m
        memory: 256Mi

      defaultRequest:
        cpu: 100m
        memory: 128Mi

      min:
        cpu: 50m
        memory: 64Mi

      max:
        cpu: "2"
        memory: 2Gi
```

Create it:

```bash
kubectl apply -f limit-range.yaml
```

Check it:

```bash
kubectl get limitrange -n dev
```

Describe it:

```bash
kubectl describe limitrange resource-limits -n dev
```

### Understanding LimitRange

| Setting | Meaning |
|---|---|
| default | Default container limits |
| defaultRequest | Default container requests |
| min | Minimum allowed resources |
| max | Maximum allowed resources |

Suppose a developer creates a container without defining CPU and memory.

Kubernetes can automatically apply:

```yaml
resources:
  requests:
    cpu: 100m
    memory: 128Mi

  limits:
    cpu: 500m
    memory: 256Mi
```

This happens because of the LimitRange defaults.

### ResourceQuota vs LimitRange

This is a very important interview question.

| ResourceQuota | LimitRange |
|---|---|
| Controls total resources in a Namespace | Controls individual resource requirements |
| Applies to the Namespace as a whole | Applies to Pods, containers or PVCs |
| Limits total CPU and memory | Sets default, minimum and maximum values |
| Can limit total Pod count | Can limit individual Pod/container resources |

Easy way to remember:

**ResourceQuota = Total budget for a Namespace.**

**LimitRange = Individual budget for each container or Pod.**

---

# 10.7 Quality of Service (QoS) Classes

Kubernetes assigns a QoS (Quality of Service) class to every Pod based on its CPU and memory requests and limits.

There are three QoS classes.

## 1. Guaranteed

A Pod receives Guaranteed QoS when every container has:

- CPU request equal to CPU limit.
- Memory request equal to memory limit.

Example:

```yaml
resources:
  requests:
    cpu: "500m"
    memory: "512Mi"

  limits:
    cpu: "500m"
    memory: "512Mi"
```

This Pod receives:

```text
QoS Class: Guaranteed
```

## 2. Burstable

A Pod receives Burstable QoS when it does not qualify as Guaranteed, but at least one container has a CPU or memory request or limit specified.

Example:

```yaml
resources:
  requests:
    cpu: 100m
    memory: 128Mi

  limits:
    cpu: 500m
    memory: 256Mi
```

This Pod receives:

```text
QoS Class: Burstable
```

## 3. BestEffort

A Pod receives BestEffort QoS when no container specifies CPU or memory requests or limits.

Example:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: besteffort-pod

spec:
  containers:
    - name: nginx
      image: nginx
```

This Pod receives:

```text
QoS Class: BestEffort
```

### QoS Comparison

| QoS Class | Resource Configuration |
|---|---|
| Guaranteed | Every container has matching CPU and memory requests and limits |
| Burstable | At least one CPU or memory request/limit is specified, but not Guaranteed |
| BestEffort | No CPU or memory requests or limits |

### How to check QoS?

```bash
kubectl describe pod resource-pod
```

Look for:

```text
QoS Class: Burstable
```

**Important:** QoS affects eviction behavior during resource pressure. BestEffort Pods are generally considered for eviction before Burstable and Guaranteed Pods, but actual eviction decisions also depend on usage relative to requests, priority and other factors.

---

# 10.8 Pod Priority and Preemption

Kubernetes uses Pod Priority to decide which Pods are more important.

Imagine your cluster is running multiple applications:

- Payment application
- Shopping application
- Background processing application

Now suppose the cluster does not have enough resources to schedule a new Payment application Pod.

You may want the Payment application to have higher priority.

Kubernetes provides:

- PriorityClass
- Preemption

### What is PriorityClass?

PriorityClass defines the priority value for Pods.

Higher value = Higher priority.

Create a PriorityClass.

File: `priority-class.yaml`

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass

metadata:
  name: high-priority

value: 1000000

globalDefault: false

preemptionPolicy: PreemptLowerPriority

description: "Critical application workloads"
```

Apply it:

```bash
kubectl apply -f priority-class.yaml
```

### Use PriorityClass inside a Pod

File: `priority-pod.yaml`

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: payment-pod

spec:
  priorityClassName: high-priority

  containers:
    - name: nginx
      image: nginx
```

Apply:

```bash
kubectl apply -f priority-pod.yaml
```

### What is Preemption?

Preemption means Kubernetes can remove lower-priority Pods to make room for higher-priority Pods.

Example:

```text
Cluster has insufficient resources
             |
             v
High-priority Pod needs scheduling
             |
             v
Scheduler checks available resources
             |
             v
Can lower-priority Pods be removed?
             |
        ------------
        |          |
       Yes         No
        |          |
        v          v
 Evict eligible   Pod remains
 lower-priority   Pending
 Pods
        |
        v
Schedule higher-priority Pod
```

**Important:**

- Preemption does not happen every time a high-priority Pod is created.
- It is considered when the scheduler cannot find a suitable Node.
- Kubernetes considers whether removing lower-priority Pods can make scheduling possible.
- Preemption can be disabled using `preemptionPolicy: Never`.

---

# 10.9 Best Practices

Follow these practices in real-world Kubernetes projects.

### 1. Use Separate Namespaces

Separate environments such as:

```text
dev
staging
production
monitoring
logging
```

### 2. Always Define Resource Requests and Limits

Avoid allowing applications to consume unlimited CPU and memory.

### 3. Use ResourceQuota

Prevent one team's workloads from consuming all resources in a Namespace.

### 4. Use LimitRange

Set sensible default, minimum and maximum resource values.

### 5. Use RBAC

Give developers access only to the Namespaces and resources they need.

### 6. Use NetworkPolicies

Namespaces alone do not block communication between Pods.

Use NetworkPolicies when you need to restrict network communication.

### 7. Avoid Using the Default Namespace for Production

Use dedicated Namespaces for production workloads.

### 8. Monitor Resource Usage

Use tools such as:

- Prometheus
- Grafana
- Metrics Server

Monitor CPU, memory, Pod restarts and resource consumption.

---

# 10.10 Important Kubernetes Commands

### Namespace Commands

```bash
# List Namespaces
kubectl get ns

# Create Namespace
kubectl create namespace dev

# Delete Namespace
kubectl delete namespace dev

# Get Pods from a specific Namespace
kubectl get pods -n dev

# Get Pods from all Namespaces
kubectl get pods -A

# Set default Namespace
kubectl config set-context --current --namespace=dev

# Check current contexts
kubectl config get-contexts
```

### ResourceQuota Commands

```bash
# List ResourceQuotas
kubectl get resourcequota -n dev

# Describe ResourceQuota
kubectl describe resourcequota -n dev

# Delete ResourceQuota
kubectl delete resourcequota compute-quota -n dev
```

### LimitRange Commands

```bash
# List LimitRanges
kubectl get limitrange -n dev

# Describe LimitRange
kubectl describe limitrange -n dev

# Delete LimitRange
kubectl delete limitrange resource-limits -n dev
```

### Resource Monitoring Commands

```bash
# Check node resource usage
kubectl top nodes

# Check Pod resource usage
kubectl top pods -A

# Check a specific Pod
kubectl top pod resource-pod -n dev

# Describe a Pod
kubectl describe pod resource-pod -n dev
```

Note: `kubectl top` requires Metrics Server or another supported resource metrics provider.

---

# 10.11 Real-World DevOps Scenario

Imagine your company is running applications on AWS EKS.

You have three development environments:

- Development
- Staging
- Production

You can organize your cluster like this:

```text
                  AWS EKS Cluster
                         |
          --------------------------------
          |              |               |
         DEV           STAGING        PRODUCTION
          |              |               |
       Frontend        Frontend        Frontend
       Backend         Backend         Backend
       Database        Database        Database
          |              |               |
       Quota          Quota           Quota
       Limits         Limits          Limits
```

Now apply resource management.

**Development Namespace:**

- CPU request quota: 4 cores.
- Memory request quota: 8 GiB.
- Maximum Pods: 20.

**Production Namespace:**

- CPU request quota: 16 cores.
- Memory request quota: 32 GiB.
- Maximum Pods: 50.

This helps prevent development workloads from consuming all the resources allocated to the cluster.

You can also use LimitRange to define default resources for individual containers.

---

# 10.12 Interview Questions

**Q1. What is a Namespace in Kubernetes?**

A Namespace is a logical way to organize and separate resources inside a Kubernetes cluster.

**Q2. What are the default Namespaces?**

- default
- kube-system
- kube-public
- kube-node-lease

**Q3. What happens when you delete a Namespace?**

Its namespaced resources are also deleted.

**Q4. What is the difference between Namespace-scoped and Cluster-scoped resources?**

Namespace-scoped resources belong to a particular Namespace. Cluster-scoped resources belong to the entire cluster.

**Q5. What is ResourceQuota?**

ResourceQuota limits the total resource consumption or number of objects allowed inside a Namespace.

**Q6. What is LimitRange?**

LimitRange defines default, minimum and maximum resource values for individual containers, Pods or PVCs.

**Q7. Difference between ResourceQuota and LimitRange?**

ResourceQuota controls total resource consumption in a Namespace, whereas LimitRange controls individual resource requirements.

**Q8. What are Resource Requests?**

Requests define the CPU and memory resources Kubernetes considers when scheduling a Pod.

**Q9. What are Resource Limits?**

Limits define the maximum CPU and memory a container can use.

**Q10. What happens when a container exceeds its CPU limit?**

The container is CPU-throttled.

**Q11. What happens when a container exceeds its memory limit?**

It can be terminated by the kernel due to an out-of-memory condition, resulting in OOMKilled.

**Q12. What are QoS classes?**

Kubernetes provides three QoS classes:

- Guaranteed
- Burstable
- BestEffort

**Q13. What is PriorityClass?**

PriorityClass defines the scheduling priority of Pods.

**Q14. What is Preemption?**

Preemption allows the Kubernetes scheduler to remove eligible lower-priority Pods to make room for a higher-priority Pod.

**Q15. Do Namespaces provide complete network isolation?**

No. Namespaces provide logical organization and isolation, but NetworkPolicies are needed to restrict network communication.

---

# 10.13 Quick Revision

| Concept | Meaning |
|---|---|
| Namespace | Organizes resources inside a cluster |
| default | Default Namespace |
| kube-system | Kubernetes system components |
| kube-public | Publicly readable cluster information |
| kube-node-lease | Node heartbeat information |
| Namespace-scoped | Resources belonging to a Namespace |
| Cluster-scoped | Resources belonging to the entire cluster |
| ResourceQuota | Limits total Namespace resource consumption |
| LimitRange | Controls individual resource requirements |
| Requests | Resources considered during scheduling |
| Limits | Maximum resources allowed |
| Guaranteed | Requests equal limits for CPU and memory in every container |
| Burstable | Some CPU or memory requests/limits are configured |
| BestEffort | No CPU or memory requests/limits |
| PriorityClass | Defines Pod priority |
| Preemption | Removes eligible lower-priority Pods to schedule higher-priority Pods |
| RBAC | Controls who can access resources |
| NetworkPolicy | Controls Pod network communication |

---

**Previous:** Module 09 - ConfigMaps & Secrets

**Next:** Module 11 - Scheduling

