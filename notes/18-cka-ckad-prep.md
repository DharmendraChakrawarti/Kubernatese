
# Module 18: CKA / CKAD Exam Preparation & Cheat Sheets

> **Level:** Advanced
> **Objective:** Prepare for Kubernetes certification exams by learning important commands, practical tasks, YAML configurations, and exam strategies.

---

# 18.1 Kubernetes Certification Overview

There are three popular Kubernetes certifications.

## 1. CKA (Certified Kubernetes Administrator)

CKA focuses on managing Kubernetes clusters.

You should know how to:

- Install Kubernetes clusters.
- Manage worker and control-plane nodes.
- Troubleshoot cluster problems.
- Manage networking.
- Manage storage.
- Perform cluster upgrades.
- Work with etcd.
- Manage workloads.

**Example:** Your company has a Kubernetes cluster. One worker node is not working. As a Kubernetes administrator, you should identify and fix the problem.

## 2. CKAD (Certified Kubernetes Application Developer)

CKAD focuses on deploying and managing applications in Kubernetes.

You should know how to:

- Create Pods and Deployments.
- Configure ConfigMaps and Secrets.
- Create Services.
- Configure application health checks.
- Work with volumes.
- Configure Jobs and CronJobs.
- Troubleshoot application problems.

**Example:** Your company wants to deploy a Java application on Kubernetes. You should know how to create its Deployment, Service, configuration, and health checks.

## 3. CKS (Certified Kubernetes Security Specialist)

CKS focuses on Kubernetes security.

You should know how to:

- Secure Kubernetes clusters.
- Configure RBAC.
- Apply Network Policies.
- Secure container images.
- Configure Pod Security.
- Protect secrets.
- Detect security threats.

## Exam Comparison

The following table describes the general exam format. Always check the official CNCF exam page for the current duration, passing score, and policies before booking.

| Exam | Main Focus | Exam Type |
|---|---|---|
| CKA | Cluster Administration | Practical |
| CKAD | Application Development | Practical |
| CKS | Kubernetes Security | Practical |

**Important:**

These are performance-based exams.

This means:
- You work inside a real Kubernetes environment.
- You complete tasks using terminal commands.
- You create and modify YAML files.
- You troubleshoot actual Kubernetes resources.

It is not just a multiple-choice theory exam.

The allowed documentation and exam environment rules can change. Read the current official exam instructions before attempting the exam.

---

# 18.2 Exam Environment Setup

When your exam starts, you should prepare your terminal so that you can work faster.

These commands are useful shortcuts.

## Step 1: Create kubectl Aliases

Instead of typing `kubectl` every time, create a shorter command.

```bash
alias k='kubectl'
```

Now:

```bash
kubectl get pods
```

Can be written as:

```bash
k get pods
```

Create more shortcuts:

```bash
alias kgp='kubectl get pods'
alias kgs='kubectl get services'
alias kgd='kubectl get deployments'
alias kgn='kubectl get nodes'
alias kd='kubectl describe'
alias kaf='kubectl apply -f'
```

Explanation:

| Alias | Actual Command |
|---|---|
| k | kubectl |
| kgp | kubectl get pods |
| kgs | kubectl get services |
| kgd | kubectl get deployments |
| kgn | kubectl get nodes |
| kd | kubectl describe |
| kaf | kubectl apply -f |

## Step 2: Enable Autocompletion

Autocompletion helps you complete Kubernetes commands by pressing the Tab key.

For Bash:

```bash
source <(kubectl completion bash)
```

Enable completion for the `k` alias:

```bash
complete -o default -F __start_kubectl k
```

## Step 3: Set a Default Editor

When Kubernetes opens a YAML file for editing, you can choose your preferred editor.

```bash
export KUBE_EDITOR=nano
```

Or:

```bash
export KUBE_EDITOR=vim
```

## Step 4: Understand Dry Run

Dry run means generating or testing a Kubernetes resource without actually creating it.

This command generates YAML:

```bash
kubectl run nginx \
  --image=nginx \
  --dry-run=client \
  -o yaml
```

Explanation:

- `--dry-run=client`: Generates the resource locally without creating it in the cluster.
- `-o yaml`: Displays the output in YAML format.

Save it directly into a file:

```bash
kubectl run nginx \
  --image=nginx \
  --dry-run=client \
  -o yaml > pod.yaml
```

Now you can edit the YAML file and apply it:

```bash
kubectl apply -f pod.yaml
```

### Create a Shortcut for Dry Run

```bash
export do="--dry-run=client -o yaml"
```

Usage:

```bash
k run nginx --image=nginx $do > pod.yaml
```

Important:

The `do` shortcut is a shell variable, not a Kubernetes command.

---

# 18.3 Imperative Command Cheat Sheet

Imperative commands allow you to create or modify Kubernetes resources directly from the terminal.

They are useful during practical exams because they save time.

## A. Pod Commands

### 1. Create a Pod

```bash
k run nginx --image=nginx:1.25
```

Creates a Pod named `nginx`.

### 2. Create a Pod with a Specific Port

```bash
k run nginx --image=nginx:1.25 --port=80
```

### 3. Generate Pod YAML

```bash
k run nginx --image=nginx $do > pod.yaml
```

### 4. Create Pod with Labels

```bash
k run nginx \
  --image=nginx \
  --labels="app=web,tier=frontend"
```

Labels help identify and group Kubernetes resources.

### 5. Create Pod with Resource Requests and Limits

```bash
k run nginx \
  --image=nginx \
  --requests='cpu=100m,memory=128Mi' \
  --limits='cpu=200m,memory=256Mi'
```

### 6. Create Pod with Environment Variables

```bash
k run nginx \
  --image=nginx \
  --env="APP_ENV=prod" \
  --env="LOG_LEVEL=info"
```

### 7. Create Pod with a Custom Command

```bash
k run nginx \
  --image=nginx \
  --command -- sleep 3600
```

The container runs the `sleep 3600` command instead of its default command.

### 8. Create a Temporary Testing Pod

```bash
k run test --rm -it --image=busybox --restart=Never -- sh
```

Explanation:

- `--rm`: Deletes the Pod when the session ends.
- `-it`: Opens an interactive terminal.
- `busybox`: Lightweight Linux container.
- `--restart=Never`: Creates a Pod instead of a Deployment.

Useful for testing DNS and network connectivity.

---

## B. Deployment Commands

### 1. Create a Deployment

```bash
k create deployment app --image=nginx:1.25
```

### 2. Create Deployment with Replicas

```bash
k create deployment app \
  --image=nginx:1.25 \
  --replicas=3
```

### 3. Generate Deployment YAML

```bash
k create deployment app --image=nginx $do > deploy.yaml
```

### 4. Scale Deployment

```bash
k scale deployment app --replicas=5
```

Changes the number of replicas from the existing count to five.

### 5. Update Container Image

```bash
k set image deployment/app nginx=nginx:1.26
```

Here:
- `deployment/app`: Deployment name.
- `nginx`: Container name.
- `nginx:1.26`: New image.

The container name must match the actual container name in the Deployment.

### 6. Check Deployment Rollout

```bash
k rollout status deployment/app
```

Shows whether the Deployment update has completed successfully.

### 7. Check Rollout History

```bash
k rollout history deployment/app
```

Shows previous Deployment revisions.

### 8. Rollback Deployment

```bash
k rollout undo deployment/app
```

Rolls back to the previous revision.

---

## C. Service Commands

A Service provides a stable network endpoint to access Pods.

### 1. Create ClusterIP Service

```bash
k expose pod nginx \
  --port=80 \
  --type=ClusterIP \
  --name=nginx-svc
```

ClusterIP is used for internal cluster communication.

### 2. Create NodePort Service

```bash
k expose deployment app \
  --port=80 \
  --target-port=8080 \
  --type=NodePort
```

Explanation:

- `port=80`: Service port.
- `target-port=8080`: Container port.
- `type=NodePort`: Exposes the Service through a port on cluster nodes.

### 3. Create ClusterIP Service Directly

```bash
k create service clusterip my-svc --tcp=80:8080
```

### 4. Create NodePort Service Directly

```bash
k create service nodeport my-svc \
  --tcp=80:8080 \
  --node-port=30080
```

Important:

`kubectl create service` creates a Service with its own selector configuration. Verify and modify the selector if you want it to route traffic to existing application Pods.

---

## D. ConfigMaps and Secrets

### What is ConfigMap?

ConfigMap stores non-sensitive application configuration.

Example:

```bash
k create configmap my-config \
  --from-literal=key1=value1 \
  --from-literal=key2=value2
```

### Create ConfigMap from a File

```bash
k create configmap my-config --from-file=config.txt
```

### Create ConfigMap from a Directory

```bash
k create configmap my-config --from-file=config-dir/
```

### What is Secret?

Secret stores sensitive information such as passwords, tokens, and certificates.

Create Secret:

```bash
k create secret generic my-secret \
  --from-literal=password=myPassword
```

Create Secret from File:

```bash
k create secret generic my-secret --from-file=cert.pem
```

Create TLS Secret:

```bash
k create secret tls my-tls \
  --cert=tls.crt \
  --key=tls.key
```

Create Docker Registry Secret:

```bash
k create secret docker-registry reg \
  --docker-server=https://index.docker.io/v1/ \
  --docker-username=username \
  --docker-password=password
```

Important:

Kubernetes Secrets are base64 encoded by default, not automatically encrypted. Production environments should configure encryption at rest and restrict access using RBAC.

---

## E. Namespace, ServiceAccount and RBAC Commands

### 1. Create Namespace

```bash
k create namespace dev
```

Namespaces separate resources inside a cluster.

### 2. Create ServiceAccount

```bash
k create serviceaccount app-sa -n dev
```

ServiceAccounts provide identities to applications and workloads running inside Kubernetes.

### 3. Create Role

```bash
k create role pod-reader \
  --verb=get,list,watch \
  --resource=pods \
  -n dev
```

This Role allows users or ServiceAccounts to read Pods in the `dev` namespace.

### 4. Create RoleBinding

```bash
k create rolebinding read-pods \
  --role=pod-reader \
  --serviceaccount=dev:app-sa \
  -n dev
```

This connects the Role to the ServiceAccount.

### 5. Create ClusterRole

```bash
k create clusterrole node-reader \
  --verb=get,list \
  --resource=nodes
```

ClusterRole works at the cluster level.

### 6. Create ClusterRoleBinding

```bash
k create clusterrolebinding read-nodes \
  --clusterrole=node-reader \
  --user=jane
```

Gives the user `jane` permission to read nodes.

### 7. Check Permissions

```bash
k auth can-i create pods --as jane
```

Checks whether user `jane` can create Pods.

Check ServiceAccount permissions:

```bash
k auth can-i delete deployments \
  --as=system:serviceaccount:dev:app-sa \
  -n dev
```

Output:

```text
yes
```

or:

```text
no
```

---

## F. Jobs and CronJobs

### What is a Job?

A Job runs a task and completes it successfully.

Example:

```bash
k create job my-job \
  --image=busybox \
  -- echo "Hello"
```

### What is a CronJob?

A CronJob runs Jobs automatically according to a schedule.

Example:

```bash
k create cronjob my-cron \
  --image=busybox \
  --schedule="*/5 * * * *" \
  -- echo "Hello"
```

This executes the Job every five minutes.

Cron format:

```text
* * * * *
| | | | |
| | | | └── Day of week
| | | └──── Month
| | └────── Day of month
| └──────── Hour
└────────── Minute
```

---

## G. Ingress Commands

Ingress manages external HTTP and HTTPS access to Services.

Create an Ingress:

```bash
k create ingress my-ingress \
  --rule="myapp.com/=my-svc:80" \
  --class=nginx
```

Create Ingress with multiple paths:

```bash
k create ingress my-ingress \
  --rule="myapp.com/api=api-svc:8080" \
  --rule="myapp.com/web=web-svc:80" \
  --class=nginx
```

Important:

Creating an Ingress resource does not automatically make it work.

You need a compatible Ingress Controller installed and configured in the cluster.

---

# 18.4 Common CKA / CKAD Practical Tasks

In this section, we will understand how to complete common exam tasks using YAML.

## Task 1: Create a Pod with Resource Requests and Limits

Requirements:

- Pod name: resource-pod
- Image: nginx
- CPU request: 100m
- Memory request: 128Mi
- CPU limit: 200m
- Memory limit: 256Mi

YAML:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: resource-pod
spec:
  containers:
    - name: app
      image: nginx

      resources:
        requests:
          cpu: 100m
          memory: 128Mi

        limits:
          cpu: 200m
          memory: 256Mi
```

Apply:

```bash
k apply -f resource-pod.yaml
```

Verify:

```bash
k get pods
k describe pod resource-pod
```

---

## Task 2: Create a Multi-Container Pod with Shared Volume

What is a Multi-Container Pod?

It means multiple containers run inside the same Pod.

Containers in the same Pod can share network access and volumes.

Example requirement:

- First container writes logs.
- Second container reads those logs.
- Both containers use the same volume.

YAML:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: multi-container

spec:
  containers:

    - name: writer
      image: busybox

      command:
        - sh
        - -c
        - while true; do echo $(date) >> /data/log.txt; sleep 5; done

      volumeMounts:
        - name: shared
          mountPath: /data

    - name: reader
      image: busybox

      command:
        - sh
        - -c
        - tail -f /data/log.txt

      volumeMounts:
        - name: shared
          mountPath: /data

  volumes:
    - name: shared
      emptyDir: {}
```

Explanation:

- `writer`: Writes date and time into a log file.
- `reader`: Reads the same log file.
- `emptyDir`: Creates temporary storage for the lifetime of the Pod.
- `volumeMounts`: Mounts the same volume inside both containers.

Apply:

```bash
k apply -f multi-container.yaml
```

Check writer logs:

```bash
k logs multi-container -c writer
```

Check reader logs:

```bash
k logs multi-container -c reader
```

---

## Task 3: Create PersistentVolume and PersistentVolumeClaim

First, understand the difference.

**PersistentVolume (PV):**

Represents storage available in the cluster.

**PersistentVolumeClaim (PVC):**

Represents a request for storage by an application.

Example:

```text
Application
    |
    v
   PVC
    |
    v
    PV
    |
    v
 Storage
```

YAML:

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: task-pv

spec:
  capacity:
    storage: 1Gi

  accessModes:
    - ReadWriteOnce

  persistentVolumeReclaimPolicy: Retain

  hostPath:
    path: /mnt/data

---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: task-pvc

spec:
  accessModes:
    - ReadWriteOnce

  resources:
    requests:
      storage: 500Mi
```

Apply:

```bash
k apply -f storage.yaml
```

Check:

```bash
k get pv
k get pvc
```

Important:

- PV provides storage.
- PVC requests storage.
- Kubernetes binds a suitable PV to the PVC.

`hostPath` is mainly useful for local labs and is not a recommended production storage solution for multi-node clusters.

---

## Task 4: Create NetworkPolicy

What is NetworkPolicy?

NetworkPolicy controls network communication between Pods.

Example requirement:

Only Pods with label `app=frontend` should be able to access Pods with label `app=web` on TCP port 80.

YAML:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-port-80

spec:
  podSelector:
    matchLabels:
      app: web

  policyTypes:
    - Ingress

  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: frontend

      ports:
        - protocol: TCP
          port: 80
```

Explanation:

- `podSelector`: Selects the destination Pods.
- `matchLabels`: Finds Pods with `app=web`.
- `Ingress`: Controls incoming traffic.
- `from`: Defines which source Pods are allowed.
- `port: 80`: Allows TCP traffic on port 80.

Apply:

```bash
k apply -f network-policy.yaml
```

Important:

Your cluster's networking implementation must support NetworkPolicy enforcement. Creating the resource alone does not guarantee that traffic is blocked or allowed as intended.

---

## Task 5: Node Maintenance

Sometimes you need to perform maintenance on a worker node.

For example:
- Upgrade Kubernetes.
- Update the operating system.
- Repair a node.
- Perform hardware maintenance.

### Step 1: Cordon Node

```bash
kubectl cordon <node-name>
```

Cordon prevents new Pods from being scheduled on that node.

Existing Pods continue running.

### Step 2: Drain Node

```bash
kubectl drain <node-name> \
  --ignore-daemonsets \
  --delete-emptydir-data
```

Drain evicts eligible Pods so that maintenance can be performed.

### Step 3: Perform Maintenance

Upgrade packages, restart services, or repair the node.

### Step 4: Uncordon Node

```bash
kubectl uncordon <node-name>
```

The node becomes available for new Pod scheduling again.

Remember:

```text
Cordon  = Stop scheduling new Pods.
Drain   = Evict eligible existing Pods.
Uncordon = Allow scheduling again.
```

---

## Task 6: etcd Backup and Restore

### What is etcd?

etcd is the database that stores Kubernetes cluster state.

Backing up etcd is important because losing its data can affect the entire cluster.

These commands are for a self-managed cluster using a local etcd instance.

### Step 1: Backup

```bash
ETCDCTL_API=3 etcdctl snapshot save /opt/backup/etcd.db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key
```

Explanation:

- `snapshot save`: Creates an etcd backup.
- `--endpoints`: Specifies the etcd server.
- `--cacert`: Specifies the CA certificate.
- `--cert`: Specifies the client certificate.
- `--key`: Specifies the client private key.

### Step 2: Verify Backup

```bash
ETCDCTL_API=3 etcdctl snapshot status /opt/backup/etcd.db -w table
```

### Step 3: Restore

```bash
ETCDCTL_API=3 etcdctl snapshot restore /opt/backup/etcd.db \
  --data-dir=/var/lib/etcd-restored
```

This creates a restored etcd data directory.

Important:

Restoring etcd is more complicated than just running the snapshot restore command.

For a real cluster, you must follow the appropriate recovery procedure, update the etcd static Pod configuration and data directory, handle ownership and permissions, and safely restart etcd.

Do not experiment with etcd restoration on a live production cluster without a recovery plan.

---

## Task 7: Kubernetes Cluster Upgrade

For kubeadm-based clusters, follow the supported version upgrade procedure.

### Control Plane

```bash
apt-mark unhold kubeadm

apt-get update

apt-get install -y kubeadm=1.30.0-1.1

kubeadm upgrade plan

kubeadm upgrade apply v1.30.0

apt-mark unhold kubelet kubectl

apt-get install -y kubelet=1.30.0-1.1 kubectl=1.30.0-1.1

systemctl daemon-reload

systemctl restart kubelet
```

### Worker Node

From the control plane:

```bash
kubectl drain <worker-node> --ignore-daemonsets
```

On the worker:

```bash
apt-mark unhold kubeadm

apt-get install -y kubeadm=1.30.0-1.1

kubeadm upgrade node

apt-mark unhold kubelet

apt-get install -y kubelet=1.30.0-1.1

systemctl daemon-reload

systemctl restart kubelet
```

From the control plane:

```bash
kubectl uncordon <worker-node>
```

The package versions shown are examples. Use the correct repository and package versions for your cluster.

---

# 18.5 Kubernetes API Resources Cheat Sheet

Kubernetes has different resources for managing applications and infrastructure.

You should know their short names and whether they are namespaced.

| Resource | Short Name | API Group | Namespaced? |
|---|---|---|---|
| Pods | po | v1 | Yes |
| Services | svc | v1 | Yes |
| Deployments | deploy | apps/v1 | Yes |
| ReplicaSets | rs | apps/v1 | Yes |
| StatefulSets | sts | apps/v1 | Yes |
| DaemonSets | ds | apps/v1 | Yes |
| ConfigMaps | cm | v1 | Yes |
| Secrets | - | v1 | Yes |
| PersistentVolumes | pv | v1 | No |
| PersistentVolumeClaims | pvc | v1 | Yes |
| Nodes | no | v1 | No |
| Namespaces | ns | v1 | No |
| Ingresses | ing | networking.k8s.io/v1 | Yes |
| NetworkPolicies | netpol | networking.k8s.io/v1 | Yes |
| Jobs | - | batch/v1 | Yes |
| CronJobs | cj | batch/v1 | Yes |
| ServiceAccounts | sa | v1 | Yes |
| Roles | - | rbac.authorization.k8s.io/v1 | Yes |
| ClusterRoles | - | rbac.authorization.k8s.io/v1 | No |

Namespaced means the resource belongs to a particular namespace.

Non-namespaced means the resource belongs to the cluster rather than an individual namespace.

---

# 18.6 Useful kubectl Shortcuts

Keep these commands handy.

```bash
# Pods
k get po

# Services
k get svc

# Deployments
k get deploy

# ReplicaSets
k get rs

# DaemonSets
k get ds

# StatefulSets
k get sts

# ConfigMaps
k get cm

# PersistentVolumes
k get pv

# PersistentVolumeClaims
k get pvc

# Nodes
k get no

# Namespaces
k get ns

# Ingress
k get ing

# NetworkPolicies
k get netpol

# ServiceAccounts
k get sa

# CronJobs
k get cj

# HorizontalPodAutoscalers
k get hpa

# StorageClasses
k get sc

# Endpoints
k get ep
```

## Useful Commands for Finding Information

### 1. Check Available API Resources

```bash
kubectl api-resources
```

### 2. Check Resource Details

```bash
kubectl explain pod
```

### 3. Check Nested YAML Fields

```bash
kubectl explain pod.spec.containers
```

### 4. Get All Resources in a Namespace

```bash
kubectl get all -n dev
```

Note: `get all` does not literally show every Kubernetes resource.

### 5. Get Resources from All Namespaces

```bash
kubectl get pods -A
```

### 6. Display YAML of a Resource

```bash
kubectl get pod nginx -o yaml
```

### 7. Display Resource as JSON

```bash
kubectl get pod nginx -o json
```

### 8. Watch Resource Changes

```bash
kubectl get pods -w
```

---

# 18.7 Important Exam Tips

Follow these practices during your practical exam.

## 1. Read the Question Carefully

Understand:
- Resource name.
- Namespace.
- Container image.
- Required ports.
- Labels.
- Replicas.
- Resource limits.

Missing one small requirement can make a task incorrect.

## 2. Check the Current Context

Before executing commands:

```bash
kubectl config current-context
```

If the question specifies another context, switch to it:

```bash
kubectl config use-context <context-name>
```

Always make sure you are working on the correct cluster.

## 3. Set the Correct Namespace

```bash
kubectl config set-context --current --namespace=dev
```

Verify:

```bash
kubectl config view --minify
```

You can also specify the namespace directly:

```bash
kubectl get pods -n dev
```

## 4. Use Imperative Commands

Instead of manually writing everything, generate YAML quickly.

Example:

```bash
kubectl run nginx --image=nginx --dry-run=client -o yaml > pod.yaml
```

Then modify the generated YAML.

## 5. Verify Every Task

After creating a resource:

```bash
kubectl get pods
```

For detailed information:

```bash
kubectl describe pod nginx
```

For YAML verification:

```bash
kubectl get pod nginx -o yaml
```

## 6. Learn Basic Vim or Nano

You may need to edit YAML files from the terminal.

Vim shortcuts:

| Shortcut | Meaning |
|---|---|
| i | Enter insert mode |
| Esc | Exit insert mode |
| :w | Save |
| :q | Quit |
| :wq | Save and quit |
| :q! | Quit without saving |

## 7. Manage Your Time

- Solve easy questions first.
- Do not spend too much time on one task.
- Mark difficult tasks mentally and return later.
- Verify important configurations.
- Leave enough time to review your work.

## 8. Use Official Documentation

Official Kubernetes documentation:

https://kubernetes.io/docs/

Useful pages:

- kubectl Cheat Sheet: https://kubernetes.io/docs/reference/kubectl/cheatsheet/
- Pods: https://kubernetes.io/docs/concepts/workloads/pods/
- Services: https://kubernetes.io/docs/concepts/services-networking/service/
- Storage: https://kubernetes.io/docs/concepts/storage/persistent-volumes/
- Network Policies: https://kubernetes.io/docs/concepts/services-networking/network-policies/
- RBAC: https://kubernetes.io/docs/reference/access-authn-authz/rbac/
- Cluster Upgrade: https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade/

Always follow the current exam's documentation access rules.

---

# 18.8 CKA Exam Domains

The following weights are from the 2024 exam blueprint and should not be treated as current guaranteed weights.

| Domain | Weight |
|---|---:|
| Cluster Architecture, Installation & Configuration | 25% |
| Workloads & Scheduling | 15% |
| Services & Networking | 20% |
| Storage | 10% |
| Troubleshooting | 30% |

Important:

Troubleshooting has a significant weight in this blueprint.

Practise:
- Pod failures.
- Node failures.
- Network problems.
- etcd.
- Cluster components.
- Storage issues.

---

# 18.9 CKAD Exam Domains

The following weights are from the 2024 exam blueprint.

| Domain | Weight |
|---|---:|
| Application Design and Build | 20% |
| Application Deployment | 20% |
| Application Observability and Maintenance | 15% |
| Application Environment, Configuration and Security | 25% |
| Services and Networking | 20% |

Important:

CKAD focuses more on application development and deployment than cluster administration.

Practise:
- Multi-container Pods.
- ConfigMaps and Secrets.
- Deployments.
- Probes.
- Jobs and CronJobs.
- Volumes.
- Services.
- Application troubleshooting.

---

# 18.10 Important Differences: CKA vs CKAD vs CKS

| Topic | CKA | CKAD | CKS |
|---|---|---|---|
| Cluster Administration | High | Low | High |
| Application Deployment | Medium | High | Medium |
| Networking | High | High | High |
| Storage | High | Medium | Low |
| Troubleshooting | High | Medium | High |
| Security | Medium | Medium | Very High |
| RBAC | High | Medium | High |

These are broad study priorities, not official domain weightings.

---

# 18.11 Hands-On Practice Checklist

Before attempting a certification exam, practise these tasks.

## Basic Kubernetes

- [ ] Create a Pod.
- [ ] Create a Deployment.
- [ ] Scale a Deployment.
- [ ] Update a container image.
- [ ] Roll back a Deployment.
- [ ] Create a Service.
- [ ] Create a Namespace.

## Application Configuration

- [ ] Create ConfigMaps.
- [ ] Create Secrets.
- [ ] Use environment variables.
- [ ] Mount ConfigMaps as volumes.
- [ ] Mount Secrets as volumes.
- [ ] Configure liveness probes.
- [ ] Configure readiness probes.
- [ ] Create multi-container Pods.

## Networking

- [ ] Create ClusterIP Services.
- [ ] Create NodePort Services.
- [ ] Create Ingress resources.
- [ ] Configure NetworkPolicies.
- [ ] Troubleshoot DNS.
- [ ] Test Pod-to-Pod communication.

## Storage

- [ ] Create PersistentVolumes.
- [ ] Create PersistentVolumeClaims.
- [ ] Configure StorageClasses.
- [ ] Mount volumes inside Pods.
- [ ] Understand access modes.

## Cluster Administration

- [ ] Drain a node.
- [ ] Cordon a node.
- [ ] Uncordon a node.
- [ ] Backup etcd.
- [ ] Restore etcd in a lab.
- [ ] Upgrade Kubernetes.
- [ ] Troubleshoot cluster components.

## Security

- [ ] Create ServiceAccounts.
- [ ] Create Roles.
- [ ] Create RoleBindings.
- [ ] Create ClusterRoles.
- [ ] Create ClusterRoleBindings.
- [ ] Configure Pod Security Standards.
- [ ] Understand NetworkPolicy.

---

# Module 18 Summary

In this module, you learned:

1. CKA, CKAD, and CKS certification differences.
2. How to prepare your exam terminal.
3. kubectl aliases and autocompletion.
4. Imperative commands.
5. Pod and Deployment creation.
6. Services and Ingress.
7. ConfigMaps and Secrets.
8. ServiceAccounts and RBAC.
9. Jobs and CronJobs.
10. Common Kubernetes YAML tasks.
11. PersistentVolumes and PersistentVolumeClaims.
12. NetworkPolicies.
13. Node maintenance.
14. etcd backup and restoration.
15. Kubernetes cluster upgrades.
16. kubectl shortcuts.
17. Certification exam preparation strategies.

**Final Advice:**

Do not try to memorize every command.

Understand what each command does and practise it in a real Kubernetes cluster.

The more you practise creating, modifying, and troubleshooting resources, the more comfortable you will become with CKA and CKAD practical tasks.

---

**Previous:** [← Module 17](./17-production-best-practices.md) | **Home:** [🏠 README](../README.md)

