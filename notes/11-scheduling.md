
# Module 11: Scheduling & Node Management

**Level:** Advanced  
**Objective:** Understand how Kubernetes decides where to run Pods and how to control Pod placement on specific Nodes.

---

# 11.1 What is Pod Scheduling?

Scheduling means deciding which Node should run a particular Pod.

Imagine you have a Kubernetes cluster with three worker Nodes.

```text
             Kubernetes Cluster
                     |
          -----------------------
          |          |          |
        Node-1     Node-2     Node-3
          |          |          |
        4 CPU      8 CPU      4 CPU
        8 GB       16 GB      8 GB
```

Now you create a Pod.

Kubernetes needs to decide:

- Which Node has enough CPU?
- Which Node has enough memory?
- Which Node is allowed to run this Pod?
- Does the Node have the required labels?
- Does the Pod have any special scheduling requirements?

Kubernetes uses a component called **kube-scheduler** to make this decision.

### What is kube-scheduler?

kube-scheduler is a Kubernetes control plane component responsible for selecting a suitable Node for an unscheduled Pod.

Its basic process:

1. Detects Pods that do not have a Node assigned.
2. Filters Nodes that cannot run the Pod.
3. Scores the remaining Nodes.
4. Selects the best Node.
5. Binds the Pod to that Node.

Remember:

**Scheduler = Decides where a Pod should run.**

**Kubelet = Runs and manages Pods on a Node.**

---

# 11.2 nodeSelector

nodeSelector is the simplest way to control Pod placement.

It allows you to run a Pod only on Nodes having specific labels.

### First, understand Node Labels

Labels are key-value pairs attached to Kubernetes resources.

For example:

```text
worker-1: disktype=ssd
worker-2: disktype=hdd
worker-3: disktype=ssd
```

Suppose your application needs SSD storage.

You can assign labels to Nodes.

### Step 1: Label the Nodes

```bash
kubectl label nodes worker-1 disktype=ssd

kubectl label nodes worker-2 disktype=hdd

kubectl label nodes worker-3 disktype=ssd
```

Check Node labels:

```bash
kubectl get nodes --show-labels
```

### Step 2: Create a Pod using nodeSelector

File: `node-selector.yaml`

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: nginx-ssd

spec:
  nodeSelector:
    disktype: ssd

  containers:
    - name: nginx
      image: nginx
```

Apply:

```bash
kubectl apply -f node-selector.yaml
```

### What happens?

Kubernetes checks the Node labels.

```text
             New Pod Created
                    |
                    v
          nodeSelector: ssd
                    |
          -------------------
          |        |        |
        Node-1   Node-2   Node-3
          |        |        |
         SSD      HDD      SSD
          |        X        |
          |                 |
          ------   ----------
               |
               v
        Pod can run on
        Node-1 or Node-3
```

Node-2 is rejected because it has `disktype=hdd`.

**Important:** nodeSelector only supports exact label matching. For more advanced conditions, use Node Affinity.

---

# 11.3 Node Affinity

Node Affinity is an advanced version of nodeSelector.

It controls Pod placement using Node labels.

The main difference is that Node Affinity supports:

- Hard requirements.
- Soft preferences.
- More advanced matching conditions.

There are two important types.

## 11.3.1 Required Node Affinity

Required means the Node MUST match the given condition.

If no Node matches, the Pod remains Pending.

Example:

Your application must run only on SSD Nodes.

File: `required-affinity.yaml`

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: nginx-required

spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
          - matchExpressions:
              - key: disktype
                operator: In
                values:
                  - ssd

  containers:
    - name: nginx
      image: nginx
```

Explanation:

- `nodeAffinity`: Defines Node placement rules.
- `requiredDuringSchedulingIgnoredDuringExecution`: A hard requirement during scheduling.
- `matchExpressions`: Defines label matching conditions.
- `key: disktype`: Label key.
- `operator: In`: Value must exist in the provided list.
- `values: ssd`: Only Nodes with `disktype=ssd` match.

### What does IgnoredDuringExecution mean?

Suppose a Pod is running on an SSD Node.

Later, someone removes the SSD label from that Node.

The Pod will continue running.

Kubernetes does not automatically evict it just because the label changed.

That is why it is called:

`IgnoredDuringExecution`

## 11.3.2 Preferred Node Affinity

Preferred means Kubernetes SHOULD try to select a Node matching the condition.

But it is not mandatory.

If no suitable Node matches the preference, Kubernetes can still schedule the Pod elsewhere if other scheduling requirements are satisfied.

Example:

You prefer SSD Nodes, but HDD Nodes are also acceptable.

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: nginx-preferred

spec:
  affinity:
    nodeAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
        - weight: 80
          preference:
            matchExpressions:
              - key: disktype
                operator: In
                values:
                  - ssd

  containers:
    - name: nginx
      image: nginx
```

Explanation:

- `preferredDuringSchedulingIgnoredDuringExecution`: Soft requirement.
- `weight: 80`: Preference weight between 1 and 100.
- `preference`: Defines the condition Kubernetes prefers.

### Node Affinity Operators

| Operator | Meaning |
|---|---|
| In | Label value must be in the given list |
| NotIn | Label value must not be in the list |
| Exists | Label key must exist |
| DoesNotExist | Label key must not exist |
| Gt | Numeric label value must be greater than the given value |
| Lt | Numeric label value must be less than the given value |

### NodeSelector vs Node Affinity

| nodeSelector | Node Affinity |
|---|---|
| Simple scheduling | Advanced scheduling |
| Exact label matching | Multiple matching operators |
| Hard requirement | Supports hard and soft requirements |
| Less flexible | More flexible |

Remember:

- Required = Must match.
- Preferred = Try to match.

---

# 11.4 Pod Affinity and Pod Anti-Affinity

So far, we have discussed selecting Nodes using Node labels.

But sometimes we want to schedule a Pod based on the location of OTHER Pods.

For this, Kubernetes provides:

1. Pod Affinity.
2. Pod Anti-Affinity.

## 11.4.1 Pod Affinity

Pod Affinity means scheduling a Pod near other matching Pods.

Example:

Suppose your application has:

- Backend application.
- Redis cache.

You want the backend Pod to run in the same Node or zone as the Redis Pod.

You can use Pod Affinity.

First, Redis Pod should have this label:

```yaml
metadata:
  labels:
    app: redis
```

Now create a backend Pod.

File: `pod-affinity.yaml`

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: backend

spec:
  affinity:
    podAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        - labelSelector:
            matchLabels:
              app: redis

          topologyKey: kubernetes.io/hostname

  containers:
    - name: backend
      image: nginx
```

Explanation:

- `podAffinity`: Enables Pod Affinity.
- `labelSelector`: Finds Pods having the label `app=redis`.
- `topologyKey`: Defines how Kubernetes determines the location of matching Pods.
- `kubernetes.io/hostname`: Requires the matching Pods to be on the same Node for this rule.

In simple words:

**Schedule the backend Pod on a Node where a Redis Pod is already running.**

Important: If no Node satisfies this required rule, the backend Pod remains Pending.

## 11.4.2 Pod Anti-Affinity

Pod Anti-Affinity means scheduling Pods away from other matching Pods.

Example:

Suppose you have three replicas of a web application.

You don't want all replicas running on the same Node.

Why?

If that Node fails, all replicas may become unavailable.

You can use Pod Anti-Affinity to spread them across different Nodes.

File: `pod-anti-affinity.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: web

spec:
  replicas: 3

  selector:
    matchLabels:
      app: web

  template:
    metadata:
      labels:
        app: web

    spec:
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            - labelSelector:
                matchLabels:
                  app: web

              topologyKey: kubernetes.io/hostname

      containers:
        - name: nginx
          image: nginx
```

Explanation:

- Deployment creates three Pods.
- `podAntiAffinity` prevents matching Pods from sharing the same hostname topology domain.
- `kubernetes.io/hostname` means different Nodes.

Expected result:

```text
           Kubernetes Cluster
                   |
        -----------------------
        |          |          |
      Node-1     Node-2     Node-3
        |          |          |
      Web-1      Web-2      Web-3
```

This improves availability.

**Important:** Required Pod Anti-Affinity can prevent Pods from scheduling if there are not enough suitable Nodes.

### Pod Affinity vs Pod Anti-Affinity

| Pod Affinity | Pod Anti-Affinity |
|---|---|
| Runs near matching Pods | Runs away from matching Pods |
| Co-location | Separation |
| Useful for related workloads | Useful for high availability |

---

# 11.5 Taints and Tolerations

This is one of the most important Kubernetes scheduling concepts.

First understand the problem.

Suppose you have a Kubernetes cluster with three Nodes:

- Node-1: General applications.
- Node-2: GPU applications.
- Node-3: Database applications.

You want only GPU applications to run on Node-2.

How can you prevent normal applications from running there?

Kubernetes provides Taints and Tolerations.

### What is a Taint?

A Taint is applied to a Node.

It tells Kubernetes:

**Do not schedule Pods on this Node unless they have a matching Toleration.**

### What is a Toleration?

A Toleration is added to a Pod.

It tells Kubernetes:

**This Pod is allowed to run on a Node having a matching Taint.**

Remember:

- Taint = Applied to Node.
- Toleration = Applied to Pod.

## 11.5.1 Add Taint to a Node

Example:

```bash
kubectl taint nodes worker-1 dedicated=gpu:NoSchedule
```

Explanation:

- `worker-1`: Node name.
- `dedicated=gpu`: Taint key and value.
- `NoSchedule`: Taint effect.

Now Kubernetes will not schedule new Pods on worker-1 unless they tolerate this taint.

Check Node taints:

```bash
kubectl describe node worker-1
```

## 11.5.2 Add Toleration to a Pod

File: `gpu-pod.yaml`

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: gpu-app

spec:
  tolerations:
    - key: dedicated
      operator: Equal
      value: gpu
      effect: NoSchedule

  containers:
    - name: app
      image: nginx
```

Apply:

```bash
kubectl apply -f gpu-pod.yaml
```

Now this Pod tolerates the Node taint.

However, a toleration only allows the Pod onto that Node. It does not guarantee that Kubernetes will select it.

If you want to ensure the Pod runs on the GPU Node, combine the toleration with Node Affinity or nodeSelector.

## 11.5.3 Three Taint Effects

Kubernetes supports three main taint effects.

### 1. NoSchedule

New Pods cannot be scheduled on the Node unless they have a matching Toleration.

Existing Pods continue running.

```bash
kubectl taint nodes worker-1 dedicated=gpu:NoSchedule
```

### 2. PreferNoSchedule

Kubernetes tries to avoid scheduling Pods on this Node.

But if necessary, it can still schedule them.

```bash
kubectl taint nodes worker-1 dedicated=gpu:PreferNoSchedule
```

### 3. NoExecute

This effect:

- Prevents new Pods from scheduling unless they tolerate the taint.
- Can evict existing Pods that do not tolerate the taint.

```bash
kubectl taint nodes worker-1 maintenance=true:NoExecute
```

### Comparison

| Effect | New Pods | Existing Pods |
|---|---|---|
| NoSchedule | Blocked unless tolerated | Continue running |
| PreferNoSchedule | Avoid if possible | Continue running |
| NoExecute | Blocked unless tolerated | Non-tolerating Pods are evicted |

## 11.5.4 TolerationSeconds

You can allow a Pod to remain on a NoExecute-tainted Node for a limited time.

Example:

```yaml
tolerations:
  - key: maintenance
    operator: Equal
    value: true
    effect: NoExecute
    tolerationSeconds: 3600
```

This means the Pod tolerates the matching taint for 3600 seconds (1 hour) before eviction, if the taint remains.

## 11.5.5 Remove a Taint

To remove the taint:

```bash
kubectl taint nodes worker-1 dedicated=gpu:NoSchedule-
```

The `-` at the end removes the taint.

### Common Built-in Node Taints

Kubernetes can apply taints automatically when Nodes experience certain conditions.

| Taint | Meaning |
|---|---|
| node.kubernetes.io/not-ready | Node is not ready |
| node.kubernetes.io/unreachable | Node is unreachable |
| node.kubernetes.io/memory-pressure | Node has memory pressure |
| node.kubernetes.io/disk-pressure | Node has disk pressure |
| node.kubernetes.io/pid-pressure | Node has PID pressure |
| node-role.kubernetes.io/control-plane | Used to protect control-plane Nodes in common cluster configurations |

---

# 11.6 Topology Spread Constraints

Topology Spread Constraints help distribute Pods evenly across different locations.

Why is this important?

Imagine your application has six replicas.

You have three Nodes.

Without distribution rules, Kubernetes might schedule too many Pods on one Node or in one availability zone.

If that Node or zone fails, your application may become unavailable.

Topology Spread Constraints help reduce this risk.

### What is Topology?

Topology means the physical or logical location of Nodes.

Examples:

- Node
- Availability Zone
- Region

Kubernetes identifies these locations using Node labels.

Common topology labels:

```text
kubernetes.io/hostname
topology.kubernetes.io/zone
topology.kubernetes.io/region
```

### Example

Suppose your AWS EKS cluster has three Availability Zones.

```text
             AWS EKS Cluster
                    |
       ----------------------------
       |            |             |
      AZ-A         AZ-B          AZ-C
       |            |             |
     Node-1       Node-2        Node-3
       |            |             |
     Web-1        Web-2         Web-3
```

You want to distribute three Web Pods across the three zones.

File: `topology-spread.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: web

spec:
  replicas: 3

  selector:
    matchLabels:
      app: web

  template:
    metadata:
      labels:
        app: web

    spec:
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: topology.kubernetes.io/zone
          whenUnsatisfiable: DoNotSchedule

          labelSelector:
            matchLabels:
              app: web

      containers:
        - name: nginx
          image: nginx
```

### Explanation

**maxSkew: 1**

The maximum difference in matching Pod counts between eligible topology domains should be 1.

**topologyKey: topology.kubernetes.io/zone**

Distributes Pods across Availability Zones.

**whenUnsatisfiable: DoNotSchedule**

If Kubernetes cannot maintain the required distribution, it will not schedule the Pod.

You can also use:

```yaml
whenUnsatisfiable: ScheduleAnyway
```

This means Kubernetes will prefer better distribution but can schedule the Pod even if the constraint cannot be satisfied.

**Important:** Actual distribution depends on eligible Nodes, existing matching Pods, and other scheduling constraints. A topology spread rule does not automatically guarantee one Pod per zone in every cluster configuration.

---

# 11.7 nodeName

nodeName allows you to directly assign a Pod to a specific Node.

Example:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: nginx

spec:
  nodeName: worker-1

  containers:
    - name: nginx
      image: nginx
```

Here, the Pod is assigned directly to worker-1.

### How is it different from nodeSelector?

Normally:

```text
Pod Created
    |
    v
kube-scheduler
    |
    v
Selects a suitable Node
    |
    v
Pod assigned to Node
```

With nodeName:

```text
Pod Created
    |
    v
nodeName: worker-1
    |
    v
Direct assignment
```

The normal scheduler is bypassed.

**Why is nodeName not recommended?**

Because it bypasses normal scheduler filtering and scoring.

It can assign a Pod to a Node even if normal scheduling requirements would have rejected that Node.

Use nodeSelector or Node Affinity in normal application deployments.

---

# 11.8 Node Management

As a DevOps engineer, you also need to maintain Kubernetes Nodes.

For example, suppose worker-1 needs operating system updates.

You should safely stop new Pods from being scheduled there and move existing workloads where possible.

Kubernetes provides three important commands:

1. Cordon
2. Drain
3. Uncordon

## 11.8.1 Cordon

Cordon prevents new Pods from being scheduled on a Node.

Existing Pods continue running.

Command:

```bash
kubectl cordon worker-1
```

Check:

```bash
kubectl get nodes
```

The Node will show:

```text
SchedulingDisabled
```

## 11.8.2 Drain

Drain prepares a Node for maintenance by marking it unschedulable and evicting eligible Pods.

Command:

```bash
kubectl drain worker-1 \
  --ignore-daemonsets \
  --delete-emptydir-data
```

Explanation:

- `kubectl drain`: Evicts eligible Pods from a Node.
- `--ignore-daemonsets`: Allows DaemonSet-managed Pods to remain.
- `--delete-emptydir-data`: Allows deletion of Pods using emptyDir data, which will be lost.

Important points:

- PodDisruptionBudgets may prevent or delay eviction.
- DaemonSet Pods are not removed by drain.
- Some unmanaged Pods may require additional options.
- Persistent storage and application availability must be checked before maintenance.

## 11.8.3 Uncordon

After maintenance, allow Pods to schedule on the Node again.

```bash
kubectl uncordon worker-1
```

### Complete Maintenance Workflow

```text
       Node needs maintenance
                  |
                  v
          kubectl cordon
                  |
                  v
       Stop new Pod scheduling
                  |
                  v
           kubectl drain
                  |
                  v
       Evict eligible Pods
                  |
                  v
       Perform maintenance
                  |
                  v
          kubectl uncordon
                  |
                  v
        Allow scheduling again
```

### Other Node Management Commands

```bash
# List Nodes
kubectl get nodes

# Get Node details
kubectl describe node worker-1

# Check Node CPU and memory usage
kubectl top node worker-1

# Check Node labels
kubectl get nodes --show-labels

# Check Node taints
kubectl describe node worker-1
```

Note: `kubectl top` requires Metrics Server or a compatible resource metrics provider.

---

# 11.9 Custom Schedulers

By default, Kubernetes uses the scheduler named:

```text
default-scheduler
```

But sometimes organizations need special scheduling logic.

For example:

- Schedule GPU workloads on specific Nodes.
- Schedule high-performance applications on specific hardware.
- Use custom placement policies.

You can create a custom scheduler and assign it to a Pod.

Example:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: custom-scheduler-pod

spec:
  schedulerName: my-custom-scheduler

  containers:
    - name: nginx
      image: nginx
```

Explanation:

`schedulerName` tells Kubernetes which scheduler should handle the Pod.

**Important:** Setting this field does not create a scheduler.

You must deploy and configure the custom scheduler separately.

If the scheduler is not running, the Pod can remain Pending.

---

# 11.10 How Kubernetes Scheduling Works Internally

This is an important DevOps interview topic.

When you create a Pod, kube-scheduler follows a scheduling process.

### Step 1: Pod Creation

You create a Pod using:

```bash
kubectl apply -f pod.yaml
```

The API Server stores the Pod information.

### Step 2: Scheduler Detects the Pod

kube-scheduler detects that the Pod does not have a Node assigned.

### Step 3: Filtering

Scheduler checks which Nodes can run the Pod.

It checks conditions such as:

- Available CPU and memory based on requests.
- nodeSelector.
- Node Affinity.
- Taints and Tolerations.
- Pod Affinity and Anti-Affinity.
- Topology constraints.
- Storage requirements.

Nodes that do not satisfy mandatory requirements are rejected.

### Step 4: Scoring

Kubernetes scores the remaining suitable Nodes.

It considers scheduling preferences and scoring plugins.

The highest-scoring Node is selected.

### Step 5: Binding

The scheduler assigns the Pod to the selected Node.

The kubelet on that Node then takes responsibility for running it.

### Complete Scheduling Flow

```text
           Pod Created
                |
                v
            API Server
                |
                v
          kube-scheduler
                |
                v
             FILTER
                |
       ---------------------
       |         |         |
     CPU/RAM   Affinity   Taints
       |         |         |
       ---------------------
                |
                v
       Suitable Nodes Found
                |
                v
              SCORE
                |
                v
       Select Best Node
                |
                v
              BIND
                |
                v
       Node Assigned to Pod
                |
                v
             kubelet
                |
                v
          Container Runtime
                |
                v
           Pod Running
```

Remember:

**Filter = Which Nodes CAN run the Pod?**

**Score = Which Node is the BEST choice?**

**Bind = Assign the Pod to the selected Node.**

---

# 11.11 Important Differences for Interviews

## 1. nodeSelector vs Node Affinity

| nodeSelector | Node Affinity |
|---|---|
| Simple matching | Advanced matching |
| Exact key-value matching | Supports operators |
| Hard requirement | Hard and soft requirements |

## 2. Node Affinity vs Pod Affinity

| Node Affinity | Pod Affinity |
|---|---|
| Uses Node labels | Uses labels of other Pods |
| Selects Nodes based on their properties | Selects Nodes based on locations of matching Pods |
| Example: SSD Node | Example: Same Node as Redis |

## 3. Pod Affinity vs Pod Anti-Affinity

| Pod Affinity | Pod Anti-Affinity |
|---|---|
| Schedule near matching Pods | Schedule away from matching Pods |
| Co-location | Separation |
| Useful for related workloads | Useful for high availability |

## 4. Taints vs Tolerations

| Taints | Tolerations |
|---|---|
| Applied to Nodes | Applied to Pods |
| Repel Pods | Allow Pods to tolerate matching taints |
| Control which Pods can run on Nodes | Do not guarantee Pod placement |

## 5. Cordon vs Drain vs Uncordon

| Command | Purpose |
|---|---|
| cordon | Stop new Pod scheduling |
| drain | Evict eligible Pods for maintenance |
| uncordon | Allow scheduling again |

---

# 11.12 Best Practices

1. Use Node Affinity when you need advanced Node selection.
2. Use Taints and Tolerations for dedicated Nodes such as GPU Nodes.
3. Use Pod Anti-Affinity to improve application availability.
4. Use Topology Spread Constraints to distribute workloads across Availability Zones.
5. Avoid using nodeName for normal application deployments.
6. Use Cordon and Drain before Node maintenance.
7. Set appropriate CPU and memory requests.
8. Use PodDisruptionBudgets to protect application availability during voluntary disruptions.
9. Check Node labels and taints before troubleshooting Pending Pods.
10. Use multiple Availability Zones for production EKS clusters.

---

# 11.13 Common Scheduling Problems

### Problem 1: Pod is stuck in Pending

Check:

```bash
kubectl describe pod <pod-name>
```

Look at the Events section.

Possible reasons:

- Insufficient CPU or memory.
- NodeSelector does not match any Node.
- Node Affinity requirements are not satisfied.
- Untolerated taints.
- Storage volume cannot be attached or provisioned.
- Topology spread constraints cannot be satisfied.

### Problem 2: Pod is not scheduling on the expected Node

Check Node labels:

```bash
kubectl get nodes --show-labels
```

Check Pod configuration:

```bash
kubectl get pod <pod-name> -o yaml
```

Look for:

- nodeSelector
- nodeAffinity
- tolerations
- topologySpreadConstraints

### Problem 3: Pod is not running on a tainted Node

Check taints:

```bash
kubectl describe node worker-1
```

Check Pod tolerations:

```bash
kubectl get pod <pod-name> -o yaml
```

Make sure the toleration matches the Node taint.

---

# 11.14 Practical Hands-on Lab

Try these exercises on your Kubernetes cluster.

### Exercise 1: NodeSelector

1. Add the label `disktype=ssd` to a Node.
2. Create a Pod using nodeSelector.
3. Verify which Node runs the Pod.

Commands:

```bash
kubectl label nodes worker-1 disktype=ssd

kubectl get nodes --show-labels

kubectl apply -f node-selector.yaml

kubectl get pods -o wide
```

### Exercise 2: Taints and Tolerations

1. Add a taint to a Node.
2. Create a normal Pod.
3. Observe whether it can schedule there.
4. Create a Pod with a matching toleration.
5. Verify scheduling.

Commands:

```bash
kubectl taint nodes worker-1 dedicated=gpu:NoSchedule

kubectl describe node worker-1

kubectl apply -f gpu-pod.yaml

kubectl get pods -o wide
```

Remove the taint after the exercise:

```bash
kubectl taint nodes worker-1 dedicated=gpu:NoSchedule-
```

### Exercise 3: Cordon and Uncordon

```bash
kubectl cordon worker-1

kubectl get nodes

kubectl uncordon worker-1
```

Observe how the scheduling status changes.

**Lab note:** Replace `worker-1` with an actual Node name from your cluster. On a single-node cluster, some exercises may leave Pods Pending because there are no alternative Nodes.

---

# 11.15 Interview Questions

**Q1. What is Kubernetes Scheduling?**

Scheduling is the process of selecting a suitable Node for a Pod.

**Q2. What is kube-scheduler?**

It is a Kubernetes control plane component responsible for assigning Pods to suitable Nodes.

**Q3. What is nodeSelector?**

nodeSelector is used to schedule Pods on Nodes with specific labels.

**Q4. What is Node Affinity?**

Node Affinity provides advanced scheduling rules based on Node labels.

**Q5. Difference between Required and Preferred Node Affinity?**

Required is mandatory. Preferred is optional and used as a scheduling preference.

**Q6. What is Pod Affinity?**

It schedules a Pod near other Pods that match specific labels.

**Q7. What is Pod Anti-Affinity?**

It schedules Pods away from other matching Pods to improve workload distribution and availability.

**Q8. What are Taints and Tolerations?**

Taints are applied to Nodes to repel Pods. Tolerations allow Pods to run on Nodes with matching taints.

**Q9. What are the three taint effects?**

- NoSchedule
- PreferNoSchedule
- NoExecute

**Q10. Difference between NoSchedule and NoExecute?**

NoSchedule prevents new non-tolerating Pods from scheduling. NoExecute also evicts existing non-tolerating Pods.

**Q11. Does a Toleration guarantee that a Pod runs on a particular Node?**

No. It only allows the Pod to tolerate the taint. Use Node Affinity or nodeSelector for placement.

**Q12. What is Topology Spread Constraint?**

It distributes matching Pods across topology domains such as Nodes and Availability Zones.

**Q13. What is nodeName?**

It directly assigns a Pod to a specific Node and bypasses the normal scheduler.

**Q14. What is Cordon?**

It marks a Node unschedulable for new Pods while existing Pods continue running.

**Q15. What is Drain?**

It evicts eligible Pods from a Node to prepare it for maintenance.

**Q16. What is Uncordon?**

It makes a Node schedulable again.

**Q17. What is Preemption in scheduling?**

Preemption allows higher-priority Pods to displace eligible lower-priority Pods when necessary to make scheduling possible.

**Q18. What is the difference between Filter and Score?**

Filter finds Nodes that can run the Pod. Score ranks the suitable Nodes to select the best one.

---

# 11.16 Quick Revision

| Concept | Meaning |
|---|---|
| kube-scheduler | Selects a Node for a Pod |
| nodeSelector | Selects Nodes using exact labels |
| Node Affinity | Advanced Node selection |
| Required Affinity | Mandatory scheduling condition |
| Preferred Affinity | Optional scheduling preference |
| Pod Affinity | Schedule near matching Pods |
| Pod Anti-Affinity | Schedule away from matching Pods |
| Taint | Repels Pods from a Node |
| Toleration | Allows a Pod to tolerate a matching taint |
| NoSchedule | Blocks new non-tolerating Pods |
| PreferNoSchedule | Avoid Node if possible |
| NoExecute | Evicts non-tolerating existing Pods |
| Topology Spread | Distributes Pods across topology domains |
| nodeName | Direct Node assignment |
| Cordon | Stops new scheduling |
| Drain | Evicts eligible Pods |
| Uncordon | Allows scheduling again |
| Custom Scheduler | Uses a separately configured scheduler |
| Filter | Finds eligible Nodes |
| Score | Selects the best eligible Node |
| Bind | Assigns the Pod to a Node |

---

**Previous:** Module 10 - Namespaces & Resource Management

**Next:** Module 12 - RBAC & Security

