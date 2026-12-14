
# Module 06: Kubernetes Workload Controllers

> **Level:** Intermediate  
> **Objective:** Understand how Kubernetes manages Pods using ReplicaSets, Deployments, DaemonSets, StatefulSets, Jobs, and CronJobs.

---

## 6.1 What Are Workload Controllers?

In Kubernetes, creating a Pod is easy. But what happens if that Pod crashes or gets deleted?

Who creates a replacement Pod?

This is where **Workload Controllers** come into the picture.

A workload controller continuously checks whether the actual state of your application matches the desired state.

### Example

Suppose you want 3 Nginx Pods running.

You tell Kubernetes:

```yaml
replicas: 3
```

Kubernetes tries to maintain 3 running Pods.

- If one Pod crashes, Kubernetes creates a replacement.
- If one Pod is deleted, Kubernetes creates another.
- If you increase replicas to 5, Kubernetes creates 2 additional Pods.

This process is called **reconciliation**.

### Controller Hierarchy

```text
Deployment
    |
    v
ReplicaSet
    |
    v
Pods


StatefulSet  ------> Pods with stable identities

DaemonSet    ------> One Pod on each selected node

Job          ------> Pods that run until completion

CronJob      ------> Creates Jobs on a schedule
```

### Important Point

A Deployment manages ReplicaSets, and ReplicaSets manage Pods.

Other controllers, such as StatefulSets and DaemonSets, manage their Pods directly.

---

## 6.2 ReplicaSet

### What is a ReplicaSet?

A ReplicaSet ensures that a specified number of identical Pods are running.

For example, if you configure 3 replicas, the ReplicaSet tries to maintain 3 Pods.

### Example YAML

Create a file named `replicaset.yaml`.

```yaml
apiVersion: apps/v1
kind: ReplicaSet

metadata:
  name: my-app-rs

spec:
  replicas: 3

  selector:
    matchLabels:
      app: my-app

  template:
    metadata:
      labels:
        app: my-app

    spec:
      containers:
        - name: nginx
          image: nginx:1.25
          ports:
            - containerPort: 80
```

### Understand the Important Fields

| Field | Meaning |
|---|---|
| `kind` | Type of Kubernetes resource |
| `replicas` | Number of Pods you want |
| `selector` | Identifies which Pods the ReplicaSet manages |
| `template` | Instructions for creating new Pods |
| `labels` | Labels used to identify Pods |

**Important:** The labels inside `template.metadata.labels` must match the ReplicaSet selector.

### Create the ReplicaSet

```bash
kubectl apply -f replicaset.yaml
```

Check ReplicaSet:

```bash
kubectl get rs
```

Check Pods:

```bash
kubectl get pods
```

Describe ReplicaSet:

```bash
kubectl describe rs my-app-rs
```

### Test ReplicaSet Self-Healing

Delete one Pod:

```bash
kubectl delete pod <pod-name>
```

Now check:

```bash
kubectl get pods
```

You will see Kubernetes create a replacement Pod.

### Why Do We Usually Use Deployments Instead?

ReplicaSets maintain Pod replicas, but they do not provide the complete application update and rollback functionality that Deployments provide.

A Deployment manages ReplicaSets automatically.

**In real-world projects, we generally create Deployments instead of managing ReplicaSets directly.**

---

## 6.3 Deployment ⭐

### What is a Deployment?

A Deployment is one of the most commonly used Kubernetes controllers.

It manages applications that need to run continuously, such as:

- Web applications
- Java Spring Boot applications
- React applications
- APIs
- Nginx servers

A Deployment provides:

1. Multiple Pod replicas.
2. Automatic replacement of failed Pods.
3. Rolling updates.
4. Rollbacks.
5. Scaling.
6. Deployment history.

### Deployment Architecture

```text
                 Deployment
                      |
             -----------------
             |               |
          ReplicaSet       ReplicaSet
             |               |
          Version 1        Version 2
             |               |
          Old Pods          New Pods
```

A Deployment creates and manages ReplicaSets.

When you update the application image, Kubernetes normally creates a new ReplicaSet and gradually replaces the old Pods.

### Deployment YAML

Create a file named `deployment.yaml`.

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: my-app

spec:
  replicas: 3

  revisionHistoryLimit: 10

  selector:
    matchLabels:
      app: my-app

  strategy:
    type: RollingUpdate

    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0

  template:
    metadata:
      labels:
        app: my-app

    spec:
      containers:
        - name: nginx
          image: nginx:1.25

          ports:
            - containerPort: 80

          resources:
            requests:
              cpu: 100m
              memory: 128Mi

            limits:
              cpu: 500m
              memory: 256Mi
```

### Understand the Important Fields

| Field | Meaning |
|---|---|
| `replicas: 3` | Maintain 3 Pods |
| `selector` | Identifies Pods managed by the Deployment |
| `template` | Defines how new Pods should be created |
| `image` | Container image to run |
| `revisionHistoryLimit` | Number of old ReplicaSets to retain for rollback |
| `strategy` | Defines how application updates happen |
| `maxSurge` | Maximum additional Pods during an update |
| `maxUnavailable` | Maximum Pods allowed to be unavailable during an update |

### Create Deployment

```bash
kubectl apply -f deployment.yaml
```

Check Deployment:

```bash
kubectl get deployments
```

Check ReplicaSets:

```bash
kubectl get rs
```

Check Pods:

```bash
kubectl get pods
```

Describe Deployment:

```bash
kubectl describe deployment my-app
```

---

### 6.3.1 Deployment Strategies

There are two commonly used Deployment strategies.

#### 1. RollingUpdate

Kubernetes gradually replaces old Pods with new Pods.

Example:

You have 3 application Pods running version 1.

You update the image to version 2.

Kubernetes gradually creates new Pods and removes old Pods according to the rollout settings.

```text
Initial State:

[Pod-v1] [Pod-v1] [Pod-v1]


During Rolling Update:

[Pod-v1] [Pod-v1] [Pod-v2] [Pod-v2]


Final State:

[Pod-v2] [Pod-v2] [Pod-v2]
```

Advantages:

- Application can remain available during updates.
- No need to stop all old Pods together.
- Suitable for most stateless applications.

**Important:** RollingUpdate does not automatically guarantee zero downtime. Your application must also have correct readiness probes, sufficient capacity, and a working update configuration.

#### 2. Recreate

Kubernetes first terminates the existing Pods and then creates new Pods.

```text
Before:

[Pod-v1] [Pod-v1] [Pod-v1]

During:

[No Pods Running]

After:

[Pod-v2] [Pod-v2] [Pod-v2]
```

Disadvantage:

There is normally downtime while the new Pods are being created.

Use it when old and new versions should not run at the same time.

### Difference Between RollingUpdate and Recreate

| Feature | RollingUpdate | Recreate |
|---|---|---|
| Old Pods | Gradually removed | All removed first |
| New Pods | Gradually created | Created after old Pods are removed |
| Downtime | Can be avoided | Usually occurs |
| Common usage | Web apps and APIs | Applications requiring exclusive versions |

---

### 6.3.2 Understanding maxSurge and maxUnavailable

These two settings control how Pods are replaced during a RollingUpdate.

Suppose:

```yaml
replicas: 4

rollingUpdate:
  maxSurge: 1
  maxUnavailable: 1
```

**maxSurge: 1**

Kubernetes can create 1 extra Pod above the desired 4 replicas.

Maximum Pods during the update can be 5.

**maxUnavailable: 1**

Kubernetes can have 1 fewer available Pod than the desired replica count.

At least 3 Pods should remain available during the update, subject to the Deployment's rollout conditions.

### Default Values

| Parameter | Default |
|---|---|
| maxSurge | 25% |
| maxUnavailable | 25% |

Percentages are calculated from the desired replica count and rounded appropriately.

---

### 6.3.3 Important Deployment Commands

**Update container image**

```bash
kubectl set image deployment/my-app nginx=nginx:1.26
```

Here:
- `my-app` is the Deployment name.
- `nginx` is the container name.
- `nginx:1.26` is the new image.

**Check rollout status**

```bash
kubectl rollout status deployment/my-app
```

**View rollout history**

```bash
kubectl rollout history deployment/my-app
```

**View a particular revision**

```bash
kubectl rollout history deployment/my-app --revision=2
```

**Rollback to the previous version**

```bash
kubectl rollout undo deployment/my-app
```

**Rollback to a specific revision**

```bash
kubectl rollout undo deployment/my-app --to-revision=1
```

**Pause rollout**

```bash
kubectl rollout pause deployment/my-app
```

**Resume rollout**

```bash
kubectl rollout resume deployment/my-app
```

**Scale Deployment**

```bash
kubectl scale deployment/my-app --replicas=5
```

**Check Deployment**

```bash
kubectl get deployment my-app
```

**Check rollout events**

```bash
kubectl describe deployment my-app
```

### Important Note About Rollback

Rollback works using the Deployment's retained revision history.

If old revisions have been removed, you might not be able to roll back to them.

Also, rolling back an application does not automatically reverse database changes.

---

## 6.4 DaemonSet

### What is a DaemonSet?

A DaemonSet ensures that a Pod runs on every eligible node in a Kubernetes cluster.

For example, suppose your cluster has 4 worker nodes.

A DaemonSet can run one monitoring agent on each worker node.

```text
              Kubernetes Cluster

       Node 1      Node 2      Node 3
         |           |           |
       Pod          Pod         Pod
         |           |           |
         -------- DaemonSet ------
```

If a new eligible node joins the cluster, the DaemonSet creates a Pod on that node.

If a node is removed, the corresponding Pod is also removed.

### Real-World Use Cases

DaemonSets are commonly used for:

1. Monitoring agents such as Prometheus Node Exporter.
2. Log collection agents such as Fluent Bit.
3. Network components.
4. Storage-related node agents.

### DaemonSet YAML

Create `daemonset.yaml`.

```yaml
apiVersion: apps/v1
kind: DaemonSet

metadata:
  name: node-monitor

spec:
  selector:
    matchLabels:
      app: node-monitor

  template:
    metadata:
      labels:
        app: node-monitor

    spec:
      containers:
        - name: node-exporter
          image: prom/node-exporter:v1.7.0

          ports:
            - name: metrics
              containerPort: 9100
              hostPort: 9100
```

This is a basic example. Production configurations should also consider security settings, resource requests, host networking requirements, and monitoring configuration.

### Create DaemonSet

```bash
kubectl apply -f daemonset.yaml
```

Check DaemonSet:

```bash
kubectl get daemonsets
```

Check Pods:

```bash
kubectl get pods -o wide
```

Describe DaemonSet:

```bash
kubectl describe daemonset node-monitor
```

### Important: Control Plane Nodes

Some clusters apply taints to control-plane nodes.

A DaemonSet may need a matching toleration to run on those nodes.

Example:

```yaml
spec:
  template:
    spec:
      tolerations:
        - key: node-role.kubernetes.io/control-plane
          operator: Exists
          effect: NoSchedule

      containers:
        - name: node-exporter
          image: prom/node-exporter:v1.7.0
```

A toleration allows a Pod to be scheduled on a node with a matching taint. It does not force the Pod to run there.

### DaemonSet vs Deployment

| Feature | Deployment | DaemonSet |
|---|---|---|
| Pod placement | Based on scheduling and replica count | One Pod per eligible node |
| Replicas | You specify the number | Based on eligible nodes |
| Common usage | Applications and APIs | Monitoring and logging agents |
| New node added | No automatic extra replica just because a node joined | Pod is created on the new eligible node |

---

## 6.5 StatefulSet

### What is a StatefulSet?

A StatefulSet is used for applications that need a stable identity and persistent storage.

Examples:

- Databases
- MongoDB
- Cassandra
- Kafka
- Stateful application clusters

Unlike a normal Deployment, StatefulSet Pods have predictable names.

Example:

```text
postgres-0
postgres-1
postgres-2
```

If `postgres-1` is deleted, Kubernetes can create another Pod with the same identity.

### Why Do We Need StatefulSets?

Imagine a database cluster with 3 members.

Each member may need:

- A stable name.
- Its own persistent storage.
- A stable network identity.

A Deployment does not provide the same ordered identity and per-replica storage guarantees.

StatefulSet is designed for these requirements.

### StatefulSet YAML

For this example, we will create a PostgreSQL StatefulSet.

Create `statefulset.yaml`.

```yaml
apiVersion: v1
kind: Service

metadata:
  name: postgres-headless

spec:
  clusterIP: None

  selector:
    app: postgres

  ports:
    - name: postgres
      port: 5432
      targetPort: 5432
---
apiVersion: apps/v1
kind: StatefulSet

metadata:
  name: postgres

spec:
  serviceName: postgres-headless

  replicas: 3

  selector:
    matchLabels:
      app: postgres

  template:
    metadata:
      labels:
        app: postgres

    spec:
      containers:
        - name: postgres
          image: postgres:16

          ports:
            - containerPort: 5432

          env:
            - name: POSTGRES_PASSWORD
              value: "change-this-example-password"

          volumeMounts:
            - name: data
              mountPath: /var/lib/postgresql/data

  volumeClaimTemplates:
    - metadata:
        name: data

      spec:
        accessModes:
          - ReadWriteOnce

        resources:
          requests:
            storage: 10Gi
```

**Important:** This is a learning example, not a production-ready PostgreSQL cluster. Production databases need proper secret management, backup and recovery, replication configuration, storage planning, and database-specific high availability.

### Understand the Important Fields

| Field | Meaning |
|---|---|
| `serviceName` | Governing Service associated with the StatefulSet |
| `replicas` | Number of StatefulSet Pods |
| `volumeClaimTemplates` | Creates a separate PVC for each Pod |
| `clusterIP: None` | Makes the Service headless |
| `volumeMounts` | Mounts persistent storage inside the container |

### What is a Headless Service?

A normal Kubernetes Service usually provides a virtual IP address.

A headless Service does not have a virtual ClusterIP.

It is created using:

```yaml
spec:
  clusterIP: None
```

It helps StatefulSet Pods get stable DNS names.

### Example DNS Names

```text
postgres-0.postgres-headless.default.svc.cluster.local

postgres-1.postgres-headless.default.svc.cluster.local

postgres-2.postgres-headless.default.svc.cluster.local
```

These names are based on:

```text
<pod-name>.<service-name>.<namespace>.svc.cluster.local
```

### StatefulSet Storage

Suppose you create 3 replicas.

Kubernetes creates separate PersistentVolumeClaims:

```text
data-postgres-0
data-postgres-1
data-postgres-2
```

Each Pod gets its own PVC.

If `postgres-1` is recreated, it can use its existing PVC again, provided the storage is available and correctly configured.

### StatefulSet Ordering

By default, StatefulSets use ordered Pod management.

Creation:

```text
postgres-0
    |
    v
postgres-1
    |
    v
postgres-2
```

Deletion normally happens in reverse order:

```text
postgres-2
    |
    v
postgres-1
    |
    v
postgres-0
```

This behavior can be changed using the StatefulSet Pod management policy.

### Create StatefulSet

```bash
kubectl apply -f statefulset.yaml
```

Check StatefulSet:

```bash
kubectl get statefulsets
```

Check Pods:

```bash
kubectl get pods
```

Check PVCs:

```bash
kubectl get pvc
```

Describe StatefulSet:

```bash
kubectl describe statefulset postgres
```

### StatefulSet vs Deployment

| Feature | Deployment | StatefulSet |
|---|---|---|
| Pod names | Generated names | Stable ordered names |
| Identity | Not stable across replacement | Stable identity |
| Storage | Can use shared or separate volumes | Can create dedicated PVCs per replica |
| Startup order | No ordered guarantee | Ordered by default |
| Common usage | Web apps and APIs | Databases and stateful applications |

**Important:** StatefulSet does not automatically make a database highly available. Database replication and failover must also be configured.

---

## 6.6 Job

### What is a Job?

A Job creates Pods that run a task until it successfully completes.

Unlike Deployments, Jobs are not designed to keep Pods running forever.

Example tasks:

- Database migration.
- Data processing.
- Report generation.
- One-time backup.
- File conversion.

### Real-World Example

Suppose you need to migrate database records.

You want the migration script to run successfully 5 times.

A Job can manage these executions.

### Job YAML

Create `job.yaml`.

```yaml
apiVersion: batch/v1
kind: Job

metadata:
  name: data-migration

spec:
  completions: 5
  parallelism: 2
  backoffLimit: 3
  activeDeadlineSeconds: 300
  ttlSecondsAfterFinished: 100

  template:
    spec:
      restartPolicy: Never

      containers:
        - name: migrate
          image: python:3.12

          command:
            - python
            - -c
            - "print('Database migration completed')"
```

### Understand the Important Fields

| Field | Meaning |
|---|---|
| `completions` | Number of successful completions required |
| `parallelism` | Maximum number of Job Pods running at the same time |
| `backoffLimit` | Number of retries before the Job is marked failed |
| `activeDeadlineSeconds` | Maximum time the Job is allowed to run |
| `ttlSecondsAfterFinished` | Time after completion before automatic cleanup |
| `restartPolicy` | Must be `Never` or `OnFailure` for Job Pods |

### Example

```yaml
completions: 5
parallelism: 2
```

Meaning:

- Kubernetes needs 5 successful completions.
- It can run up to 2 Pods at the same time.
- After successful completions, the Job finishes.

**Important:** `completions: 5` means five successful task executions, not necessarily five Pods in total. Failed attempts can cause additional Pods or container restarts depending on the restart policy.

### Create Job

```bash
kubectl apply -f job.yaml
```

Check Jobs:

```bash
kubectl get jobs
```

Check Pods:

```bash
kubectl get pods
```

View Job logs:

```bash
kubectl logs job/data-migration
```

Describe Job:

```bash
kubectl describe job data-migration
```

Delete Job:

```bash
kubectl delete job data-migration
```

---

## 6.7 CronJob

### What is a CronJob?

A CronJob creates Jobs automatically according to a schedule.

Think of it like Linux cron.

For example:

- Run a backup every night.
- Generate a report every morning.
- Clean temporary files every Sunday.
- Run a database maintenance task every hour.

### CronJob Architecture

```text
             CronJob
                |
          Runs on schedule
                |
                v
               Job
                |
                v
               Pod
                |
                v
          Task Completed
```

### CronJob YAML

Create `cronjob.yaml`.

```yaml
apiVersion: batch/v1
kind: CronJob

metadata:
  name: nightly-backup

spec:
  schedule: "0 2 * * *"

  concurrencyPolicy: Forbid

  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 1

  startingDeadlineSeconds: 200

  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: OnFailure

          containers:
            - name: backup
              image: busybox:1.36

              command:
                - /bin/sh
                - -c
                - "echo Backup task completed"
```

This example prints a message. A real backup needs a backup script, access to the database or files, suitable credentials, and persistent or external backup storage.

### Understand the Important Fields

| Field | Meaning |
|---|---|
| `schedule` | When the Job should run |
| `concurrencyPolicy` | Controls overlapping Jobs |
| `successfulJobsHistoryLimit` | Number of successful Jobs to retain |
| `failedJobsHistoryLimit` | Number of failed Jobs to retain |
| `startingDeadlineSeconds` | How late a missed schedule can still be started |
| `jobTemplate` | Defines the Job that the CronJob creates |

### Concurrency Policy

There are three options:

**1. Allow**

```yaml
concurrencyPolicy: Allow
```

Allows multiple Jobs to run at the same time.

**2. Forbid**

```yaml
concurrencyPolicy: Forbid
```

Does not start a new Job if the previous Job is still running.

**3. Replace**

```yaml
concurrencyPolicy: Replace
```

Replaces an existing running Job with the newly scheduled Job.

### Cron Schedule Syntax

A Cron schedule contains five fields.

```text
┌──────────── minute (0-59)
│ ┌────────── hour (0-23)
│ │ ┌──────── day of month (1-31)
│ │ │ ┌────── month (1-12)
│ │ │ │ ┌──── day of week (0-6, Sunday=0)
│ │ │ │ │
  * * * * *
```

### Common Examples

| Schedule | Meaning |
|---|---|
| `*/5 * * * *` | Every 5 minutes |
| `0 */2 * * *` | Every 2 hours |
| `0 9 * * 1-5` | 9 AM, Monday to Friday |
| `0 0 1 * *` | Midnight on the first day of every month |
| `0 2 * * *` | Every day at 2 AM |

### Create CronJob

```bash
kubectl apply -f cronjob.yaml
```

Check CronJobs:

```bash
kubectl get cronjobs
```

Check Jobs:

```bash
kubectl get jobs
```

Check Pods:

```bash
kubectl get pods
```

Describe CronJob:

```bash
kubectl describe cronjob nightly-backup
```

### Manually Trigger a CronJob

You can create a Job from an existing CronJob:

```bash
kubectl create job manual-backup \
  --from=cronjob/nightly-backup
```

Check the newly created Job:

```bash
kubectl get jobs
```

**Important:** CronJob schedules are approximate. Kubernetes tries to start Jobs according to the schedule, but they are not guaranteed to start at the exact second. Your task should also be safe against accidental duplicate execution.

---

## 6.8 Comparison of All Workload Controllers

| Controller | Main Purpose | Example |
|---|---|---|
| ReplicaSet | Maintains a specified number of Pods | Maintain 3 Pods |
| Deployment | Manages stateless applications and updates | Nginx, Java API |
| DaemonSet | Runs a Pod on every eligible node | Node Exporter, Fluent Bit |
| StatefulSet | Manages Pods with stable identity and storage | PostgreSQL, Cassandra |
| Job | Runs tasks until completion | Database migration |
| CronJob | Runs Jobs on a schedule | Nightly backup |

### Easy Way to Remember

```text
Deployment  = Run my application continuously.

ReplicaSet  = Maintain the required number of Pods.

DaemonSet   = Run an agent on every eligible node.

StatefulSet = Run applications with stable identity and storage.

Job         = Run a task until it completes.

CronJob     = Run a task according to a schedule.
```

---

## 6.9 Real-World DevOps Examples

Imagine you are managing an application on AWS EKS.

Your architecture might look like this:

```text
                 AWS EKS Cluster
                        |
          --------------------------------
          |              |               |
      Deployment      DaemonSet      StatefulSet
          |              |               |
      Java API       Node Exporter    Database
          |              |               |
       Pods          Every Node      Stable Pods
          |
       Service
          |
     Load Balancer
```

### Example 1: Java Application

Use Deployment.

Why?

Because you may need 3 or 5 Java application replicas, rolling updates, and rollback support.

### Example 2: Prometheus Node Exporter

Use DaemonSet.

Why?

Because you generally want a monitoring agent running on every eligible node.

### Example 3: Database

Use StatefulSet when the database deployment requires stable Pod identities and persistent storage.

Remember that the database itself also needs replication and backup configuration.

### Example 4: Database Migration

Use Job.

Why?

Because database migration is a task that should execute and finish.

### Example 5: Nightly Backup

Use CronJob.

Why?

Because backup tasks need to run automatically at a scheduled time.

---

## 6.10 Common Troubleshooting Commands

When a workload is not working, start with these commands.

### Check All Resources

```bash
kubectl get all
```

Note: `kubectl get all` does not display every Kubernetes resource type. For example, PVCs and Secrets need separate commands.

### Check Pods

```bash
kubectl get pods -o wide
```

### Describe a Pod

```bash
kubectl describe pod <pod-name>
```

### Check Logs

```bash
kubectl logs <pod-name>
```

### Check Previous Container Logs

```bash
kubectl logs <pod-name> --previous
```

### Check Deployment

```bash
kubectl describe deployment <deployment-name>
```

### Check Events

```bash
kubectl get events --sort-by=.metadata.creationTimestamp
```

### Common Problems

| Problem | Possible Reason |
|---|---|
| ImagePullBackOff | Image does not exist or registry authentication failed |
| CrashLoopBackOff | Container repeatedly crashes |
| Pending | Insufficient resources, scheduling restrictions, or storage problems |
| CreateContainerConfigError | Missing ConfigMap, Secret, or invalid container configuration |
| PVC Pending | StorageClass or volume provisioning issue |
| Job Failed | Task failed or retry limit reached |
| CronJob not running | Incorrect schedule, missed deadline, or suspended CronJob |

---

## 6.11 Practical Hands-On Lab

Let's create a Deployment and understand how it works.

### Step 1: Create a Deployment

```bash
kubectl create deployment nginx-app --image=nginx
```

### Step 2: Scale It to 3 Replicas

```bash
kubectl scale deployment nginx-app --replicas=3
```

### Step 3: Check Pods

```bash
kubectl get pods
```

You should see 3 Pods.

### Step 4: Delete One Pod

```bash
kubectl delete pod <pod-name>
```

### Step 5: Check Again

```bash
kubectl get pods
```

Kubernetes will create a replacement Pod because the Deployment wants 3 replicas.

### Step 6: Update the Image

```bash
kubectl set image deployment/nginx-app nginx=nginx:1.26
```

### Step 7: Check Rollout

```bash
kubectl rollout status deployment/nginx-app
```

### Step 8: Check History

```bash
kubectl rollout history deployment/nginx-app
```

### Step 9: Rollback

```bash
kubectl rollout undo deployment/nginx-app
```

### Step 10: Delete Deployment

```bash
kubectl delete deployment nginx-app
```

---

## 6.12 Interview Questions and Answers

### Q1. What is a ReplicaSet?

A ReplicaSet maintains the desired number of identical Pods.

For example, if we configure 3 replicas, it tries to keep 3 Pods running.

### Q2. What is the difference between Deployment and ReplicaSet?

A ReplicaSet maintains Pod replicas.

A Deployment manages ReplicaSets and provides rolling updates, rollbacks, and deployment history.

### Q3. What happens if a Pod managed by a Deployment is deleted?

The ReplicaSet managed by the Deployment detects that the number of Pods is below the desired count and creates a replacement.

### Q4. What is a Rolling Update?

A Rolling Update gradually replaces old application Pods with new Pods without terminating all old Pods at once.

### Q5. What is the difference between RollingUpdate and Recreate?

RollingUpdate gradually replaces old Pods.

Recreate terminates old Pods first and then creates new Pods.

### Q6. What is maxSurge?

It defines how many extra Pods can be created above the desired replica count during a RollingUpdate.

### Q7. What is maxUnavailable?

It defines how many Pods can be unavailable during a RollingUpdate.

### Q8. What is a DaemonSet?

A DaemonSet ensures that a Pod runs on every eligible node.

It is commonly used for monitoring and logging agents.

### Q9. What is a StatefulSet?

A StatefulSet manages applications that need stable Pod identities and persistent storage.

Examples include databases and distributed systems.

### Q10. What is a Headless Service?

A Headless Service is a Service without a ClusterIP.

It is commonly used with StatefulSets to provide stable DNS records for individual Pods.

### Q11. What is a Job?

A Job creates Pods to execute a task until the required successful completions are reached.

### Q12. What is a CronJob?

A CronJob creates Jobs according to a schedule.

### Q13. What is the difference between Job and CronJob?

A Job runs a task to completion.

A CronJob creates Jobs repeatedly according to a schedule.

### Q14. Does StatefulSet automatically provide database high availability?

No. StatefulSet provides stable identities and storage association. Database replication, failover, and recovery must be configured separately.

### Q15. Which controller would you use for Prometheus Node Exporter?

DaemonSet, because we generally need one monitoring agent on every eligible node.

---

## 6.13 Quick Revision

```text
ReplicaSet:
Maintains the required number of Pods.

Deployment:
Manages ReplicaSets and provides updates and rollback.

DaemonSet:
Runs a Pod on every eligible node.

StatefulSet:
Provides stable Pod identity and persistent storage association.

Job:
Runs a task until completion.

CronJob:
Runs Jobs on a schedule.
```

### Important Commands

```bash
# Deployments
kubectl get deployments
kubectl describe deployment nginx-app
kubectl scale deployment nginx-app --replicas=3
kubectl set image deployment/nginx-app nginx=nginx:1.26

# Rollout
kubectl rollout status deployment/nginx-app
kubectl rollout history deployment/nginx-app
kubectl rollout undo deployment/nginx-app

# ReplicaSets
kubectl get rs

# DaemonSets
kubectl get daemonsets

# StatefulSets
kubectl get statefulsets
kubectl get pvc

# Jobs
kubectl get jobs
kubectl describe job <job-name>

# CronJobs
kubectl get cronjobs
kubectl describe cronjob <cronjob-name>

# General troubleshooting
kubectl get pods -o wide
kubectl describe pod <pod-name>
kubectl logs <pod-name>
kubectl get events
```

---

**Previous:** [← Module 05: Pods](./05-pods.md)

**Next:** [Module 07: Services and Networking →](./07-services-networking.md)

