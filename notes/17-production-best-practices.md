
# Module 17: Kubernetes Production Best Practices & Troubleshooting

> **Level:** Advanced
> **Objective:** Learn how to run Kubernetes applications safely in production, troubleshoot common problems, upgrade clusters, recover from failures, and optimize costs.

---

# 17.1 What Does Production-Ready Kubernetes Mean?

Running an application in production means making sure that it:

- Does not go down easily.
- Can handle increasing traffic.
- Recovers automatically from failures.
- Uses CPU and memory efficiently.
- Is secure.
- Can be monitored and debugged.
- Can recover if data or infrastructure is lost.

Let's understand the important production practices.

## A. Application-Level Best Practices

### 1. Set Resource Requests and Limits

Kubernetes needs to know how much CPU and memory your application requires.

**Requests:** Minimum resources Kubernetes should reserve for a container when scheduling its Pod.

**Limits:** Maximum resources a container is allowed to use.

Example:

```yaml
resources:
  requests:
    memory: "256Mi"
    cpu: "250m"
  limits:
    memory: "512Mi"
    cpu: "500m"
```

Explanation:

- `256Mi`: Kubernetes considers 256 MB of memory when scheduling the container.
- `250m`: Requests 0.25 CPU core.
- `512Mi`: Container memory limit.
- `500m`: Maximum CPU usage of 0.5 core.

**Why is this important?**

Without resource management, one application can consume too many resources and affect other applications running on the same node.

Important:
- If a container exceeds its memory limit, it can be terminated with `OOMKilled`.
- If a container reaches its CPU limit, Kubernetes throttles its CPU usage.

### 2. Configure Health Checks (Probes)

Kubernetes uses probes to check whether an application is healthy.

There are three important probes.

**A. Liveness Probe**

Checks whether the application is still running correctly.

If the liveness probe fails repeatedly, Kubernetes restarts the container.

**B. Readiness Probe**

Checks whether the application is ready to receive traffic.

If readiness fails, Kubernetes removes the Pod from Service endpoints. The container is not necessarily restarted.

**C. Startup Probe**

Checks whether an application has finished starting.

Useful for applications that take a long time to start.

Example:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: health-check-demo
spec:
  containers:
    - name: app
      image: nginx:1.29

      ports:
        - containerPort: 80

      startupProbe:
        httpGet:
          path: /
          port: 80
        failureThreshold: 30
        periodSeconds: 10

      livenessProbe:
        httpGet:
          path: /
          port: 80
        initialDelaySeconds: 10
        periodSeconds: 10

      readinessProbe:
        httpGet:
          path: /
          port: 80
        periodSeconds: 5
```

Explanation:

- Startup probe allows the application time to start.
- Liveness probe checks whether the application is alive.
- Readiness probe checks whether the application can receive traffic.

**Interview Question: What is the difference between liveness and readiness?**

Answer:
- Liveness: Should Kubernetes restart the container?
- Readiness: Should Kubernetes send traffic to the Pod?

### 3. Use PodDisruptionBudget (PDB)

A PodDisruptionBudget helps maintain application availability when Kubernetes performs voluntary disruptions.

Examples:
- Draining a node.
- Performing cluster maintenance.
- Upgrading worker nodes.

Example:

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: app-pdb
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: myapp
```

Explanation:

`minAvailable: 2` means Kubernetes should maintain at least two available matching Pods during supported voluntary disruptions.

Important:
PDB does not prevent every failure. It does not guarantee availability during unexpected node crashes or hardware failures.

### 4. Use Multiple Replicas

A ReplicaSet or Deployment can run multiple copies of your application.

Example:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
spec:
  replicas: 3

  selector:
    matchLabels:
      app: myapp

  template:
    metadata:
      labels:
        app: myapp

    spec:
      containers:
        - name: app
          image: nginx:1.29
          ports:
            - containerPort: 80
```

Why use three replicas?

If one Pod fails, the other Pods can continue serving traffic.

Remember:
Three replicas do not automatically guarantee high availability. You should also spread them across different nodes or availability zones.

### 5. Use Pod Anti-Affinity

Pod anti-affinity helps Kubernetes avoid placing matching Pods together on the same node.

Example:

```yaml
affinity:
  podAntiAffinity:
    preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 100
        podAffinityTerm:
          topologyKey: kubernetes.io/hostname
          labelSelector:
            matchLabels:
              app: myapp
```

Explanation:

Kubernetes prefers to place Pods with label `app: myapp` on different nodes.

`preferredDuringSchedulingIgnoredDuringExecution` means this is a preference, not a strict requirement.

### 6. Use Topology Spread Constraints

Topology spread constraints distribute Pods across different failure domains.

For example:
- Different nodes.
- Different availability zones.

Example:

```yaml
topologySpreadConstraints:
  - maxSkew: 1
    topologyKey: topology.kubernetes.io/zone
    whenUnsatisfiable: ScheduleAnyway
    labelSelector:
      matchLabels:
        app: myapp
```

Explanation:

Kubernetes tries to distribute application Pods evenly across availability zones.

This helps reduce the impact of losing one zone.

### 7. Use Specific Docker Image Tags

Avoid using:

```yaml
image: nginx:latest
```

Instead, use a specific version:

```yaml
image: nginx:1.29
```

Why?

The `latest` tag can point to different image versions over time.

Using specific versions makes deployments more predictable.

For stronger production control, use an immutable image digest:

```yaml
image: nginx@sha256:YOUR_IMAGE_DIGEST
```

Replace the placeholder with the real image digest.

### 8. Configure Graceful Shutdown

When Kubernetes stops a Pod, the application should get time to finish ongoing requests.

We will understand the complete shutdown process in Section 17.2.

---

## B. Cluster-Level Best Practices

These practices help protect and manage the entire Kubernetes cluster.

| Practice | Why is it important? |
|---|---|
| HA Control Plane | Avoid a single control-plane failure |
| etcd Backup | Recover Kubernetes cluster state |
| RBAC | Control who can access resources |
| Network Policies | Control communication between Pods |
| Pod Security Standards | Apply security restrictions |
| Resource Quotas | Limit namespace resource consumption |
| LimitRanges | Set default resource requests and limits |
| Prometheus | Collect metrics |
| Grafana | Display monitoring dashboards |
| Centralized Logging | Collect logs from different Pods and nodes |
| Cluster Autoscaler | Add or remove worker nodes |
| Audit Logging | Track API server activities |
| Secrets Encryption | Protect sensitive information stored in etcd |

### Important concepts

**HA Control Plane:**

HA means High Availability.

A production cluster can use multiple control-plane nodes so that the cluster control plane continues operating if one node fails.

For self-managed Kubernetes, an HA control plane commonly uses three or more control-plane nodes with a highly available API server endpoint.

Managed Kubernetes services such as EKS handle much of the control-plane management for you.

**RBAC:**

Role-Based Access Control.

It decides who can perform which actions in Kubernetes.

For example:
- Developer: Can view Pods.
- DevOps Engineer: Can manage Deployments.
- Administrator: Can manage cluster resources.

**Network Policies:**

Control which Pods can communicate with other Pods.

Example: A frontend Pod should communicate with the backend, but it should not directly access the database unless allowed.

**Resource Quotas:**

Set maximum resource consumption for a namespace.

**LimitRange:**

Set default or minimum/maximum resource requests and limits for containers.

---

# 17.2 Graceful Shutdown

## What is Graceful Shutdown?

Graceful shutdown means stopping an application without interrupting ongoing work unnecessarily.

Imagine:

Your application is processing 100 user requests.

Kubernetes decides to terminate the Pod.

If the application stops immediately, some requests may fail.

Graceful shutdown gives the application time to finish ongoing requests before stopping.

## Kubernetes Shutdown Process

When a Pod is deleted:

1. Kubernetes marks the Pod as terminating.
2. The Pod begins being removed from normal Service traffic.
3. The `preStop` lifecycle hook runs, if configured.
4. Kubernetes sends SIGTERM to the container's main process.
5. The application gets time to shut down gracefully.
6. If the process is still running after the grace period, Kubernetes sends SIGKILL.

Important:
Endpoint removal and the shutdown process can happen asynchronously. Do not assume that all traffic stops before the preStop hook starts.

## Example YAML

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: graceful-shutdown-demo

spec:
  terminationGracePeriodSeconds: 60

  containers:
    - name: app
      image: nginx:1.29

      ports:
        - containerPort: 80

      lifecycle:
        preStop:
          exec:
            command:
              - /bin/sh
              - -c
              - sleep 10
```

Explanation:

- `terminationGracePeriodSeconds: 60`: Kubernetes allows up to 60 seconds for shutdown.
- `preStop`: Runs before the container receives SIGTERM.
- `sleep 10`: Waits 10 seconds before Kubernetes sends SIGTERM.

Important:
Your application must handle SIGTERM correctly. A preStop hook alone does not guarantee graceful shutdown.

---

# 17.3 Kubernetes Troubleshooting

Troubleshooting means finding the reason an application or Kubernetes resource is not working and fixing it.

As a DevOps Engineer, troubleshooting is one of the most important skills.

## A. Pod Issues

### 1. Pod Stuck in Pending

Command:

```bash
kubectl get pods
```

If a Pod stays in Pending, it usually means Kubernetes cannot schedule it onto a suitable node.

Check:

```bash
kubectl describe pod <pod-name>
```

Possible reasons:

- Not enough CPU.
- Not enough memory.
- Node selector does not match.
- Node has taints.
- PersistentVolumeClaim is not bound.
- Pod affinity rules cannot be satisfied.

How to fix:

- Add more worker nodes.
- Reduce resource requests if appropriate.
- Correct node selectors.
- Check taints and tolerations.
- Fix PVC or storage configuration.

### 2. CrashLoopBackOff

Meaning:

The container starts, crashes, and Kubernetes repeatedly tries to restart it.

Check current logs:

```bash
kubectl logs <pod-name>
```

Check previous container logs:

```bash
kubectl logs <pod-name> --previous
```

Check Pod events:

```bash
kubectl describe pod <pod-name>
```

Possible reasons:

- Application error.
- Incorrect environment variables.
- Missing configuration.
- Database connection failure.
- Incorrect startup command.
- Application exits unexpectedly.

How to fix:

Read the logs and identify why the application is crashing.

### 3. ImagePullBackOff

Meaning:

Kubernetes cannot download the container image.

Check:

```bash
kubectl describe pod <pod-name>
```

Possible reasons:

- Incorrect image name.
- Incorrect image tag.
- Private registry authentication failure.
- Image does not exist.

Example of a private registry secret:

```bash
kubectl create secret docker-registry regcred \
  --docker-server=<registry-url> \
  --docker-username=<username> \
  --docker-password=<password>
```

Add it to the Pod:

```yaml
spec:
  imagePullSecrets:
    - name: regcred
```

### 4. OOMKilled

Meaning:

The container was terminated because it exceeded its available memory limit.

Check:

```bash
kubectl describe pod <pod-name>
```

Look for:

```text
Reason: OOMKilled
```

How to fix:

- Check application memory usage.
- Find memory leaks.
- Increase memory limits if required.
- Optimize the application.

Do not blindly increase memory limits without checking actual usage.

### 5. Init:Error

Meaning:

An init container failed.

Init containers run before the main application containers start.

Check logs:

```bash
kubectl logs <pod-name> -c <init-container-name>
```

Possible reasons:

- Database is unavailable.
- Required files are missing.
- Initialization script has an error.
- Required permissions are missing.

### 6. CreateContainerError

Meaning:

Kubernetes could not create the container.

Possible reasons:

- Incorrect volume configuration.
- Missing Secret or ConfigMap.
- Invalid container configuration.
- Mounting errors.

Check:

```bash
kubectl describe pod <pod-name>
```

## Common Pod States and Solutions

| State | Meaning | Possible Solution |
|---|---|---|
| Pending | Pod is not scheduled | Check resources and scheduling |
| Running | Pod is running | Check readiness separately |
| CrashLoopBackOff | Container keeps crashing | Check previous logs |
| ImagePullBackOff | Image download failed | Check image and registry access |
| OOMKilled | Memory limit exceeded | Investigate memory usage |
| Evicted | Pod removed due to node pressure | Check node resources |
| CreateContainerError | Container creation failed | Check configuration and volumes |
| Init:Error | Init container failed | Check init container logs |

Important:
`OOMKilled` is a termination reason, not a normal Pod phase. `CrashLoopBackOff` is a container waiting reason.

---

## B. Service Troubleshooting

Imagine:

You have three backend Pods, but your frontend cannot communicate with them.

You should check the Service.

### Step 1: Check Service

```bash
kubectl get services
```

### Step 2: Check Endpoints

```bash
kubectl get endpoints <service-name>
```

Or use:

```bash
kubectl get endpointslices
```

If no endpoints are available, the Service may not be selecting the correct Pods or the Pods may not be ready.

### Step 3: Check Pod Labels

```bash
kubectl get pods --show-labels
```

Example:

Your Pod has:

```yaml
labels:
  app: backend
```

Your Service should have:

```yaml
selector:
  app: backend
```

If labels and selectors do not match, the Service cannot select the intended Pods.

### Step 4: Test DNS

Execute inside a running Pod:

```bash
kubectl exec -it <pod-name> -- nslookup <service-name>
```

Full DNS name:

```bash
kubectl exec -it <pod-name> -- nslookup <service-name>.<namespace>.svc.cluster.local
```

Example:

```bash
nslookup backend.default.svc.cluster.local
```

### Step 5: Check kube-proxy

```bash
kubectl get pods -n kube-system
```

If kube-proxy is used by your cluster:

```bash
kubectl logs -n kube-system -l k8s-app=kube-proxy
```

Note: Some Kubernetes networking implementations do not use kube-proxy.

---

## C. Node Troubleshooting

Sometimes Pods fail because the worker node has a problem.

Check nodes:

```bash
kubectl get nodes
```

Check detailed node information:

```bash
kubectl describe node <node-name>
```

Check cluster events:

```bash
kubectl get events --sort-by=.lastTimestamp
```

Important node conditions:

| Condition | Meaning |
|---|---|
| Ready | Node is healthy and available |
| MemoryPressure | Node has low available memory |
| DiskPressure | Node has low available disk space |
| PIDPressure | Node has too many processes |
| NetworkUnavailable | Node networking is not configured correctly |

### Debug a Node

```bash
kubectl debug node/<node-name> -it --image=busybox
```

This creates a debugging environment for investigating node-level problems.

---

# 17.4 Kubernetes Debugging Tools

These tools help investigate application, network, and container problems.

## 1. Ephemeral Debug Container

Sometimes the application container does not have debugging tools such as curl, ping, or nslookup.

You can attach a temporary debugging container.

```bash
kubectl debug pod/<pod-name> -it \
  --image=nicolaka/netshoot \
  --target=<container-name>
```

Useful for:
- Network troubleshooting.
- DNS checking.
- Connectivity testing.
- Inspecting processes when supported.

Note: Container targeting depends on runtime support.

## 2. Temporary Debug Pod

Create a temporary Pod containing network tools:

```bash
kubectl run debug \
  --rm -it \
  --image=nicolaka/netshoot \
  --restart=Never \
  -- bash
```

Inside the Pod, you can use:

```bash
curl <service-name>
```

```bash
nslookup kubernetes.default
```

```bash
dig google.com
```

```bash
ip addr
```

```bash
ss -tulnp
```

```bash
tcpdump -i any
```

These commands help investigate network connectivity and DNS problems.

## 3. Copy Files Between Local Machine and Pod

Copy a file from Pod to your local machine:

```bash
kubectl cp <pod-name>:/path/to/file ./local-file
```

Copy a file from local machine to Pod:

```bash
kubectl cp ./local-file <pod-name>:/path/to/file
```

If the Pod has multiple containers, specify the container:

```bash
kubectl cp <pod-name>:/path/file ./file -c <container-name>
```

Note: The container may need tar installed for kubectl cp to work.

---

# 17.5 Kubernetes Cluster Upgrade Strategy

Kubernetes releases new versions to improve:

- Security.
- Performance.
- Stability.
- Features.
- Bug fixes.

Production clusters should be upgraded carefully.

## Important Upgrade Rules

1. Upgrade one minor version at a time.
2. Upgrade the control plane before worker nodes.
3. Drain worker nodes before upgrading them.
4. Check application compatibility.
5. Take backups before upgrading.
6. Test in a staging environment first.

Example:

Valid upgrade path:

```text
1.28 → 1.29 → 1.30
```

Do not skip unsupported intermediate minor versions.

## Step 1: Check Current Version

```bash
kubectl version
```

```bash
kubectl get nodes
```

## Step 2: Upgrade Control Plane

For a self-managed kubeadm cluster, first upgrade the kubeadm package to the target version.

Example package version:

```bash
sudo apt-mark unhold kubeadm

sudo apt-get update

sudo apt-get install -y kubeadm=1.30.0-1.1

sudo kubeadm upgrade plan
```

Apply the upgrade:

```bash
sudo kubeadm upgrade apply v1.30.0
```

The package version and repository must match your actual Kubernetes distribution and target release.

## Step 3: Upgrade Control Plane Kubelet

```bash
sudo apt-mark unhold kubelet kubectl

sudo apt-get install -y kubelet=1.30.0-1.1 kubectl=1.30.0-1.1

sudo systemctl daemon-reload

sudo systemctl restart kubelet
```

## Step 4: Upgrade Worker Nodes

First, drain the worker node:

```bash
kubectl drain <node-name> --ignore-daemonsets
```

Drain means moving eligible workloads away from the node before maintenance.

On the worker node:

```bash
sudo apt-mark unhold kubeadm

sudo apt-get install -y kubeadm=1.30.0-1.1

sudo kubeadm upgrade node

sudo apt-get install -y kubelet=1.30.0-1.1 kubectl=1.30.0-1.1

sudo systemctl daemon-reload

sudo systemctl restart kubelet
```

After upgrading, return to the control plane:

```bash
kubectl uncordon <node-name>
```

Uncordon allows Kubernetes to schedule new Pods on the node.

Repeat this process for each worker node.

Important:
- Check PDBs before draining.
- Drain nodes one at a time.
- Make sure enough capacity is available.
- Do not force-delete workloads without understanding the impact.

Managed Kubernetes services such as AWS EKS have their own control-plane and node-group upgrade procedures.

---

# 17.6 Disaster Recovery

## What is Disaster Recovery?

Disaster Recovery (DR) means recovering your infrastructure and applications after a major failure.

Examples:

- Accidental deletion of resources.
- Cluster failure.
- etcd data corruption.
- Data center failure.
- Cloud infrastructure failure.

A production environment should have a backup and recovery strategy.

Two important tools are:

1. etcd Backup.
2. Velero.

## A. etcd Backup and Restore

### What is etcd?

etcd is a distributed key-value database used by Kubernetes.

It stores important cluster information, including:

- Deployments.
- Pods' desired configuration.
- Services.
- Secrets.
- ConfigMaps.
- Cluster state.

If etcd data is lost, the Kubernetes control plane can lose its cluster state.

Therefore, regular etcd backups are important.

### Manual etcd Backup

For a self-managed kubeadm control plane, a typical backup command is:

```bash
sudo ETCDCTL_API=3 etcdctl snapshot save /backup/etcd-backup.db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key
```

The certificates and endpoint must match your actual etcd configuration.

Check backup status:

```bash
sudo ETCDCTL_API=3 etcdctl snapshot status /backup/etcd-backup.db -w table
```

### Automating Backups

You can automate etcd backups using:
- Cron.
- Systemd timers.
- Backup scripts.
- Scheduled backup tools.

Important:
Do not blindly run etcd backup from an ordinary Kubernetes CronJob.

etcd backup requires access to the etcd endpoint and its certificates. A normal application Pod does not automatically have these permissions.

Store backups securely outside the cluster, preferably in encrypted remote storage such as Amazon S3.

Also test restore procedures regularly.

## B. Velero

### What is Velero?

Velero is a backup and recovery tool for Kubernetes.

It can help back up and restore:

- Kubernetes resources.
- Namespaces.
- Deployments.
- Services.
- ConfigMaps.
- Persistent volume data when the storage integration supports it.

For example:

You have an application running in your EKS cluster.

You accidentally delete its namespace.

If you have a valid Velero backup, you can restore supported resources from that backup.

### Install Velero

Example for AWS:

```bash
velero install \
  --provider aws \
  --bucket my-backup-bucket \
  --secret-file ./credentials
```

This is an illustrative command. Actual AWS setup also requires compatible Velero plugins, IAM permissions, backup storage configuration, and any required volume snapshot configuration.

### Create a Backup

Backup a particular namespace:

```bash
velero backup create my-backup \
  --include-namespaces production
```

Backup all namespaces:

```bash
velero backup create full-backup
```

### Check Backups

```bash
velero backup get
```

### Restore a Backup

```bash
velero restore create \
  --from-backup my-backup
```

### Schedule Automatic Backups

```bash
velero schedule create daily-backup \
  --schedule="0 2 * * *"
```

This schedules a backup every day at 2 AM according to the schedule's timezone configuration.

Important:
Velero backups do not automatically replace etcd backups for self-managed clusters. They serve different recovery purposes.

---

# 17.7 Kubernetes Cost Optimization

Running Kubernetes in the cloud costs money.

As a DevOps Engineer, you should make sure that resources are used efficiently.

Important cost optimization practices:

## 1. Right-Size Resources

Do not assign unnecessary CPU and memory to applications.

Example:

If an application usually consumes 200Mi memory, assigning a 4Gi memory request may waste cluster capacity.

Use monitoring data and VPA recommendations to determine suitable resource requests.

## 2. Use Spot Instances

Cloud providers offer cheaper temporary compute capacity.

AWS example:

EC2 Spot Instances.

Benefits:
- Lower cost.
- Useful for non-critical workloads.
- Useful for batch processing.

Limitations:
- Instances can be interrupted.
- Not suitable for every production workload.

## 3. Use Cluster Autoscaler

Cluster Autoscaler automatically changes the number of worker nodes based on scheduling demand.

Example:

If Pods cannot be scheduled because the cluster has insufficient capacity, Cluster Autoscaler can add nodes.

If nodes are underutilized and workloads can move elsewhere, it can remove unnecessary nodes.

## 4. Use Horizontal Pod Autoscaler (HPA)

HPA automatically increases or decreases the number of application Pods based on metrics.

Example:

If CPU usage increases, HPA can increase the number of replicas.

Example:

```bash
kubectl autoscale deployment myapp \
  --cpu-percent=70 \
  --min=2 \
  --max=10
```

This creates an HPA targeting average CPU utilization of 70%.

## 5. Use Resource Quotas

Prevent teams or namespaces from consuming unlimited resources.

Example:

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: app-quota
  namespace: production

spec:
  hard:
    requests.cpu: "4"
    requests.memory: 8Gi
    limits.cpu: "8"
    limits.memory: 16Gi
    pods: "20"
```

## 6. Remove Unused Resources

Regularly check for:

- Unused PersistentVolumes.
- Old container images.
- Unused Load Balancers.
- Unused EC2 instances.
- Unused EBS volumes.
- Unused namespaces.
- Old Kubernetes resources.

## 7. Use Multi-Tenancy

Multi-tenancy means multiple teams or applications share the same Kubernetes cluster.

For example:

```text
Kubernetes Cluster
       |
       |--- Development Namespace
       |
       |--- Testing Namespace
       |
       |--- Production Namespace
```

This can reduce infrastructure costs.

However, proper RBAC, ResourceQuotas, NetworkPolicies, and security controls are required.

---

# 17.8 Additional Production Concepts

These are important concepts that you should also understand as a DevOps Engineer.

## 1. High Availability (HA)

High Availability means designing infrastructure so that failures do not cause the entire application to become unavailable.

Example:

```text
             Load Balancer
                   |
          -------------------
          |        |        |
        Pod 1    Pod 2    Pod 3
          |        |        |
        Node 1   Node 2   Node 3
```

If Node 1 fails, the other nodes can continue serving traffic.

## 2. Horizontal vs Vertical Scaling

**Horizontal Scaling:**

Increase or decrease the number of Pods.

Example:

```text
Before: 2 Pods
After:  5 Pods
```

Kubernetes component: HPA.

**Vertical Scaling:**

Increase or decrease CPU and memory assigned to a Pod.

Example:

```text
Before: 256Mi memory
After:  512Mi memory
```

Kubernetes component: VPA.

## 3. Monitoring and Logging

Monitoring tells you how your cluster and applications are performing.

Logging helps you understand what happened inside an application.

Common tools:

| Tool | Purpose |
|---|---|
| Prometheus | Collects metrics |
| Grafana | Displays dashboards |
| Node Exporter | Collects Linux node metrics |
| kube-state-metrics | Exposes Kubernetes object state metrics |
| Loki | Collects and stores logs |
| Promtail / Grafana Alloy | Collects and forwards logs |
| Alertmanager | Handles Prometheus alerts |

Example:

```text
Application / Kubernetes
          |
          v
      Prometheus
          |
          v
       Grafana
          |
          v
       Dashboard
```

For logs:

```text
Application Logs
       |
       v
 Log Collector
       |
       v
      Loki
       |
       v
    Grafana
```

## 4. Backup vs High Availability

These are different concepts.

**High Availability:** Helps your application continue working during failures.

**Backup:** Helps you recover data after it is lost.

Example:

Running three replicas provides redundancy, but it does not protect you if someone accidentally deletes the application configuration or database data.

You need both HA and backups.

---

# 17.9 Important Kubernetes Troubleshooting Commands

Keep these commands handy for real production troubleshooting.

```bash
# Check all Pods
kubectl get pods -A

# Check all nodes
kubectl get nodes

# Check all services
kubectl get svc -A

# Check deployments
kubectl get deployments -A

# Describe a Pod
kubectl describe pod <pod-name>

# Current container logs
kubectl logs <pod-name>

# Previous container logs
kubectl logs <pod-name> --previous

# Follow logs continuously
kubectl logs -f <pod-name>

# Check events
kubectl get events --sort-by=.lastTimestamp

# Check resource usage
kubectl top nodes

# Check Pod resource usage
kubectl top pods -A

# Check namespace resources
kubectl get all -n <namespace>

# Check persistent volumes
kubectl get pv

# Check persistent volume claims
kubectl get pvc -A

# Check ConfigMaps
kubectl get configmaps -A

# Check Secrets
kubectl get secrets -A

# Check EndpointSlices
kubectl get endpointslices -A

# Check HPA
kubectl get hpa -A

# Check PDB
kubectl get pdb -A
```

---

# 17.10 Interview Questions

### Q1. What is the difference between readiness and liveness probes?

**Answer:**

Readiness checks whether a Pod can receive traffic. Liveness checks whether the application is healthy enough to continue running. Failed liveness checks can cause container restarts.

### Q2. What is CrashLoopBackOff?

**Answer:**

It means a container repeatedly starts and crashes. Kubernetes waits before trying to restart it again.

### Q3. What is OOMKilled?

**Answer:**

It means the container was terminated because it exceeded its memory limit or was otherwise killed due to memory pressure.

### Q4. What is PodDisruptionBudget?

**Answer:**

PDB helps maintain a minimum number of available Pods during supported voluntary disruptions such as node draining.

### Q5. What is the difference between requests and limits?

**Answer:**

Requests are used by Kubernetes when scheduling Pods. Limits define the maximum CPU and memory a container can consume.

### Q6. What is etcd?

**Answer:**

etcd is the key-value database that stores Kubernetes cluster state and configuration.

### Q7. What is Velero?

**Answer:**

Velero is a tool used to back up and restore Kubernetes resources and supported persistent volume data.

### Q8. What is the difference between HPA and VPA?

**Answer:**

HPA changes the number of Pods. VPA adjusts CPU and memory requests for containers.

### Q9. What is graceful shutdown?

**Answer:**

Graceful shutdown gives an application time to complete ongoing requests and clean up resources before the container stops.

### Q10. How do you troubleshoot a Pod that is not starting?

**Answer:**

First, check its status using `kubectl get pods`. Then use `kubectl describe pod` to inspect events and `kubectl logs` to investigate application errors.

---

# 17.11 Hands-On Practice

Try these tasks in your Kubernetes lab.

- [ ] Deploy an application with three replicas.
- [ ] Configure CPU and memory requests and limits.
- [ ] Configure startup, readiness, and liveness probes.
- [ ] Create a PodDisruptionBudget.
- [ ] Configure Pod anti-affinity.
- [ ] Create an HPA.
- [ ] Create a ResourceQuota.
- [ ] Intentionally deploy an incorrect image and troubleshoot ImagePullBackOff.
- [ ] Create an application that crashes and troubleshoot CrashLoopBackOff.
- [ ] Test application connectivity using a debug Pod.
- [ ] Check node resource utilization using `kubectl top nodes`.
- [ ] Configure monitoring with Prometheus and Grafana.
- [ ] Create a Velero backup and test restoration in a lab.

---

# Module 17 Summary

In this module, you learned:

1. Production readiness and best practices.
2. CPU and memory requests and limits.
3. Liveness, readiness, and startup probes.
4. PodDisruptionBudgets and high availability.
5. Graceful shutdown.
6. Pod, Service, and Node troubleshooting.
7. Kubernetes debugging tools.
8. Kubernetes cluster upgrades.
9. Disaster recovery using etcd and Velero.
10. Cost optimization using HPA, VPA, and Cluster Autoscaler.
11. Monitoring and logging.
12. Important production troubleshooting commands.

**Remember:** A good DevOps Engineer does not just deploy applications. They make sure applications are reliable, secure, monitored, recoverable, and cost-efficient.

---

**Previous:** [← Module 16](./16-cicd.md) | **Next:** [Module 18 →](./18-cka-ckad-prep.md)

