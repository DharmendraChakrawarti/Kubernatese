
# Module 08: Kubernetes Storage and Volumes

> **Level:** Intermediate  
> **Objective:** Understand how Kubernetes stores data using Volumes, PersistentVolumes (PV), PersistentVolumeClaims (PVC), StorageClasses, and CSI drivers.

---

## 8.1 Why Does Kubernetes Need Storage?

First, understand one important concept: **Containers are ephemeral.**

Ephemeral means temporary.

Suppose you have a container running a database.

You save some data inside the container:

```text
Container
   |
   |-- app.py
   |-- database.db
   |-- user-data
```

Now imagine the container crashes and Kubernetes restarts it.

The container's writable filesystem is replaced when a new container is created. Data stored only in that filesystem can be lost.

This creates a problem for applications that need to store data permanently.

Examples:

- Databases
- User-uploaded files
- Application reports
- Logs that must be retained
- Backup files

### Solution: Kubernetes Storage

Kubernetes provides different storage mechanisms.

For example:

- Volumes
- PersistentVolumes
- PersistentVolumeClaims
- StorageClasses
- CSI drivers

### Kubernetes Storage Architecture

```text
              StorageClass
                   |
                   v
          Dynamic Provisioning
                   |
                   v
          PersistentVolume (PV)
                   |
                   v
       PersistentVolumeClaim (PVC)
                   |
                   v
                  Pod
                   |
                   v
             Volume Mount
                   |
                   v
            Container Path
```

**Remember:**

- PV = Actual storage resource represented in Kubernetes.
- PVC = Request for storage.
- StorageClass = Defines how storage should be provisioned.
- Volume Mount = Makes storage available inside a container.

---

## 8.2 Kubernetes Volume Types

A Volume is a storage resource that can be mounted inside a container.

Kubernetes supports different types of Volumes.

Some are temporary, while others can preserve data beyond the lifetime of a container or Pod.

### 8.2.1 emptyDir Volume

`emptyDir` is a temporary storage volume.

It is created when a Pod is assigned to a node.

All containers in the same Pod can share it if they mount it.

### Example

Suppose your Pod has two containers:

- Application container
- Sidecar container

Both containers need access to the same files.

You can use `emptyDir`.

### YAML Example

Create `emptydir.yaml`.

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: emptydir-demo

spec:
  containers:
    - name: app
      image: busybox:1.36

      command:
        - sh
        - -c
        - "echo Hello from app > /data/message.txt && sleep 3600"

      volumeMounts:
        - name: shared-data
          mountPath: /data

    - name: sidecar
      image: busybox:1.36

      command:
        - sh
        - -c
        - "sleep 3600"

      volumeMounts:
        - name: shared-data
          mountPath: /shared

  volumes:
    - name: shared-data
      emptyDir: {}
```

### Understand the YAML

```yaml
volumes:
  - name: shared-data
    emptyDir: {}
```

This creates temporary storage for the Pod.

The application container mounts it at:

```text
/data
```

The sidecar container mounts the same volume at:

```text
/shared
```

Both containers can access the same files.

### Test It

Create the Pod:

```bash
kubectl apply -f emptydir.yaml
```

Check Pods:

```bash
kubectl get pods
```

Read the file from the sidecar:

```bash
kubectl exec emptydir-demo -c sidecar -- cat /shared/message.txt
```

Output:

```text
Hello from app
```

### Important Points

- Shared between containers in the same Pod.
- Data remains available if a container inside the Pod restarts.
- Data is deleted when the Pod is removed from the node.
- It is not designed for permanent storage.

### emptyDir Using Memory

You can also use RAM instead of the node's normal filesystem.

Example:

```yaml
volumes:
  - name: memory-cache
    emptyDir:
      medium: Memory
      sizeLimit: 256Mi
```

This creates a memory-backed temporary volume, commonly implemented using tmpfs.

**Important:** Memory-backed `emptyDir` uses memory resources and can contribute to memory pressure.

### When Should You Use emptyDir?

- Temporary cache.
- Sharing files between containers.
- Temporary processing data.
- Scratch space.

---

### 8.2.2 ConfigMap and Secret Volumes

Sometimes applications need configuration files or sensitive information.

Kubernetes allows you to mount ConfigMaps and Secrets as Volumes.

Example:

```yaml
volumes:
  - name: config-volume
    configMap:
      name: app-config

  - name: secret-volume
    secret:
      secretName: app-secrets
      defaultMode: 0400
```

Here:

- `config-volume` contains configuration data.
- `secret-volume` contains sensitive data.
- `defaultMode: 0400` sets restrictive file permissions.

You will learn ConfigMaps and Secrets in Module 09.

**Important:** Mounting a Secret as a volume does not automatically encrypt it. Protect Secrets using encryption at rest, appropriate RBAC, and secure handling practices.

---

### 8.2.3 hostPath Volume

A `hostPath` Volume mounts a directory or file from the Kubernetes node into a Pod.

Example:

```text
Kubernetes Node
     |
     | /var/log
     |
     v
Application Pod
     |
     | /host-logs
     |
     v
Container
```

### YAML Example

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: hostpath-demo

spec:
  containers:
    - name: app
      image: busybox:1.36

      command:
        - sh
        - -c
        - "sleep 3600"

      volumeMounts:
        - name: host-data
          mountPath: /host-logs

  volumes:
    - name: host-data
      hostPath:
        path: /var/log
        type: Directory
```

### Common hostPath Types

| Type | Meaning |
|---|---|
| Directory | Directory must already exist |
| DirectoryOrCreate | Creates the directory if missing |
| File | File must already exist |
| FileOrCreate | Creates an empty file if missing |
| Socket | Unix socket must already exist |

### Why Should You Be Careful With hostPath?

Suppose a Pod runs on Node 1 and writes data to:

```text
/var/data
```

If the Pod moves to Node 2, the same path may contain different data.

This happens because each node has its own filesystem.

### Important

Avoid using `hostPath` for normal application persistence in production.

It creates node dependency and can introduce security risks.

---

## 8.3 PersistentVolume (PV)

### What is a PersistentVolume?

A PersistentVolume is a storage resource available to the Kubernetes cluster.

It can represent storage provided by:

- AWS EBS
- Azure Disk
- Google Persistent Disk
- NFS
- Ceph
- Other storage systems

A PV is not tied to the lifetime of an individual container.

It can continue to exist even after a Pod is deleted.

### Real-World Example

Suppose your application stores user information in a database.

You do not want that information to disappear when a Pod is recreated.

You can use a PersistentVolume.

```text
             Kubernetes Cluster
                     |
                     v
               PersistentVolume
                     |
                     v
                 Storage Disk
                     |
                     v
                Database Pod
```

### PV YAML Example

For learning, we will create a local hostPath PersistentVolume.

Create `pv.yaml`.

```yaml
apiVersion: v1
kind: PersistentVolume

metadata:
  name: my-pv

spec:
  capacity:
    storage: 10Gi

  accessModes:
    - ReadWriteOnce

  persistentVolumeReclaimPolicy: Retain

  storageClassName: manual

  hostPath:
    path: /mnt/data
    type: DirectoryOrCreate
```

### Understand the Fields

| Field | Meaning |
|---|---|
| `capacity` | Storage capacity |
| `accessModes` | How the volume can be mounted |
| `persistentVolumeReclaimPolicy` | What happens after the PVC is deleted |
| `storageClassName` | StorageClass associated with the PV |
| `hostPath` | Node directory used as storage |

**Important:** This hostPath example is for learning only. It is not a production storage solution, especially for multi-node clusters.

### Create PV

```bash
kubectl apply -f pv.yaml
```

Check PV:

```bash
kubectl get pv
```

Describe PV:

```bash
kubectl describe pv my-pv
```

---

## 8.4 PV Access Modes

Access modes describe how a storage volume can be mounted.

There are four important access modes.

| Access Mode | Short Name | Meaning |
|---|---|---|
| ReadWriteOnce | RWO | Can be mounted read-write by one node |
| ReadOnlyMany | ROX | Can be mounted read-only by many nodes |
| ReadWriteMany | RWX | Can be mounted read-write by many nodes |
| ReadWriteOncePod | RWOP | Can be mounted read-write by one Pod |

### 1. ReadWriteOnce (RWO)

One node can mount the volume with read-write access.

Multiple Pods on that same node may be able to use the volume, depending on the storage driver and volume setup.

### 2. ReadOnlyMany (ROX)

Multiple nodes can mount the volume in read-only mode.

### 3. ReadWriteMany (RWX)

Multiple nodes can mount the volume with read-write access.

Useful for shared storage such as supported NFS or network file systems.

### 4. ReadWriteOncePod (RWOP)

Only one Pod can mount the volume read-write at a time.

It requires support from the CSI driver.

**Important:** Access modes are not a complete security system. Actual sharing and enforcement depend on the storage backend and CSI driver.

### Easy Way to Remember

```text
RWO  = Read and write from one node.

ROX  = Read-only from many nodes.

RWX  = Read and write from many nodes.

RWOP = Read and write from one Pod.
```

---

## 8.5 PV Reclaim Policies

A reclaim policy defines what happens to the underlying storage when a PVC is deleted and the PV is released.

There are three commonly discussed policies.

### 1. Retain

```yaml
persistentVolumeReclaimPolicy: Retain
```

The PV and its underlying storage are preserved after the PVC is deleted.

An administrator must manually handle the released storage before it can be reused.

Useful for important data.

### 2. Delete

```yaml
persistentVolumeReclaimPolicy: Delete
```

The PV and the underlying storage may be deleted when the PVC is deleted.

The exact cleanup depends on the storage provisioner.

Be careful because this can result in permanent data loss.

### 3. Recycle

Recycle was an old policy that performed basic cleanup of the volume.

It is deprecated and should not be used.

### Comparison

| Policy | What Happens? |
|---|---|
| Retain | Storage is preserved for manual recovery or cleanup |
| Delete | Storage is deleted by the provisioner, when supported |
| Recycle | Deprecated |

---

## 8.6 PersistentVolumeClaim (PVC)

### What is a PVC?

A PersistentVolumeClaim is a request for storage made by a user or application.

Think of it like ordering storage from an administrator or storage system.

Example:

You need 5 GB of storage.

You create a PVC requesting 5Gi.

Kubernetes searches for a suitable PV or provisions storage through a StorageClass.

### Simple Difference

```text
PV  = Available storage.

PVC = Request for storage.

Pod = Uses the storage through the PVC.
```

### PVC YAML Example

Create `pvc.yaml`.

```yaml
apiVersion: v1
kind: PersistentVolumeClaim

metadata:
  name: my-pvc

spec:
  accessModes:
    - ReadWriteOnce

  storageClassName: manual

  resources:
    requests:
      storage: 5Gi
```

### Understand the Fields

| Field | Meaning |
|---|---|
| `accessModes` | Required storage access mode |
| `storageClassName` | StorageClass requested |
| `resources.requests.storage` | Amount of storage requested |

### Create PVC

```bash
kubectl apply -f pvc.yaml
```

Check PVC:

```bash
kubectl get pvc
```

Describe PVC:

```bash
kubectl describe pvc my-pvc
```

### PV-PVC Binding

Kubernetes tries to find a PV that satisfies the PVC requirements.

For example:

```text
PVC Request                 Available PV

5Gi RWO manual       <-->   10Gi RWO manual
                             |
                             v
                           MATCH
```

The PV must satisfy the PVC's requirements, including:

- Sufficient storage capacity.
- Compatible access modes.
- Matching StorageClass.
- Any applicable selector or volume binding constraints.

A PV with 10Gi capacity can satisfy a 5Gi request.

But a PV with only 2Gi cannot satisfy a 5Gi request.

### Important: PVC Status

| Status | Meaning |
|---|---|
| Pending | PVC is waiting for suitable storage |
| Bound | PVC is successfully connected to a PV |
| Lost | Previously bound storage is no longer available |

---

## 8.7 Using PVC Inside a Pod

Creating a PVC is not enough.

You must attach it to a Pod.

This is done using:

- `volumes`
- `persistentVolumeClaim`
- `volumeMounts`

### YAML Example

Create `pod-with-pvc.yaml`.

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: storage-demo

spec:
  containers:
    - name: app
      image: busybox:1.36

      command:
        - sh
        - -c
        - "sleep 3600"

      volumeMounts:
        - name: storage
          mountPath: /app/data

  volumes:
    - name: storage
      persistentVolumeClaim:
        claimName: my-pvc
```

### Understand the Flow

```text
PersistentVolume
       |
       v
PersistentVolumeClaim
       |
       v
      Pod
       |
       v
  Volume Mount
       |
       v
/app/data
```

The application can now write data inside:

```text
/app/data
```

The files are stored on the persistent volume instead of only in the container's writable filesystem.

### Create the Pod

```bash
kubectl apply -f pod-with-pvc.yaml
```

Check:

```bash
kubectl get pods
```

### Write Data

```bash
kubectl exec storage-demo -- sh -c \
  "echo Hello Kubernetes > /app/data/test.txt"
```

Read Data:

```bash
kubectl exec storage-demo -- cat /app/data/test.txt
```

Output:

```text
Hello Kubernetes
```

### Test Persistence

Delete the Pod:

```bash
kubectl delete pod storage-demo
```

Create it again:

```bash
kubectl apply -f pod-with-pvc.yaml
```

Check the file:

```bash
kubectl exec storage-demo -- cat /app/data/test.txt
```

The file should still exist if the underlying storage remains available and has been correctly configured.

This is the main benefit of persistent storage.

---

## 8.8 Static Provisioning vs Dynamic Provisioning

Kubernetes supports two common ways to provide persistent storage.

### 1. Static Provisioning

In static provisioning, an administrator creates the PV manually.

Example:

```text
Administrator
      |
      v
Creates PV
      |
      v
User creates PVC
      |
      v
PVC binds to PV
      |
      v
Pod uses storage
```

Use it when storage has already been created and needs to be made available to Kubernetes.

### 2. Dynamic Provisioning

In dynamic provisioning, Kubernetes can automatically request storage from a storage provider when a PVC is created.

You do not need to create each PV manually.

Example:

```text
User creates PVC
       |
       v
StorageClass
       |
       v
CSI Provisioner
       |
       v
Cloud Storage Disk
       |
       v
PersistentVolume
       |
       v
PVC becomes Bound
```

This is commonly used in cloud environments.

---

## 8.9 StorageClass

### What is a StorageClass?

A StorageClass defines how Kubernetes should provision storage.

For example, you may need:

- Fast SSD storage.
- Standard storage.
- High-performance database storage.
- Encrypted storage.

You can define different StorageClasses for different storage requirements.

### Example

```text
StorageClass: fast-ssd
      |
      v
Creates high-performance storage

StorageClass: standard
      |
      v
Creates standard storage
```

### StorageClass YAML Example

Create `storageclass.yaml`.

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass

metadata:
  name: fast-ssd

provisioner: ebs.csi.aws.com

parameters:
  type: gp3

reclaimPolicy: Delete

volumeBindingMode: WaitForFirstConsumer

allowVolumeExpansion: true
```

This example uses the AWS EBS CSI driver.

The driver must be installed and configured in the cluster.

### Understand the Fields

| Field | Meaning |
|---|---|
| `provisioner` | Storage driver that creates storage |
| `parameters` | Storage-specific settings |
| `reclaimPolicy` | Cleanup behavior after PVC deletion |
| `volumeBindingMode` | When storage should be provisioned and bound |
| `allowVolumeExpansion` | Allows supported volumes to be expanded |

### Check StorageClasses

```bash
kubectl get storageclass
```

Or:

```bash
kubectl get sc
```

Describe:

```bash
kubectl describe storageclass fast-ssd
```

---

## 8.10 Common Storage Provisioners

Different cloud providers use different CSI drivers.

| Platform | CSI Driver | Storage |
|---|---|---|
| AWS | ebs.csi.aws.com | Amazon EBS |
| Google Cloud | pd.csi.storage.gke.io | Persistent Disk |
| Azure | disk.csi.azure.com | Azure Managed Disk |
| On-premises | nfs.csi.k8s.io | NFS |
| Kubernetes storage | driver-specific | Ceph, Longhorn, OpenEBS |

**Important:** A StorageClass only defines the storage configuration. The required CSI driver must be installed and working.

---

## 8.11 Volume Binding Modes

StorageClass supports two important volume binding modes.

### 1. Immediate

```yaml
volumeBindingMode: Immediate
```

Storage provisioning and binding happen as soon as the PVC is created, without waiting for a Pod to be scheduled.

### 2. WaitForFirstConsumer

```yaml
volumeBindingMode: WaitForFirstConsumer
```

Kubernetes waits until a Pod using the PVC is scheduled before completing volume provisioning and binding.

This helps Kubernetes choose storage in a suitable location or availability zone for the Pod.

### Example

Suppose your cluster has nodes in two availability zones:

```text
Availability Zone A
     |
     | Node 1
     |
     v
   Pod


Availability Zone B
     |
     | Node 2
```

An EBS volume is tied to a particular Availability Zone.

`WaitForFirstConsumer` helps coordinate Pod scheduling and volume provisioning so that the storage is created in a compatible location.

### Comparison

| Mode | Behavior |
|---|---|
| Immediate | Provisioning starts when PVC is created |
| WaitForFirstConsumer | Provisioning waits for a Pod to be scheduled |

---

## 8.12 AWS EBS and Kubernetes Storage

Since AWS EKS is commonly used in DevOps projects, understand how EBS works with Kubernetes.

### What is AWS EBS?

EBS stands for Elastic Block Store.

It provides block storage volumes for EC2 instances.

In EKS, EBS volumes can be attached to worker nodes and mounted into Pods using the AWS EBS CSI driver.

### Architecture

```text
             EKS Cluster
                  |
                  v
                 Pod
                  |
                  v
                 PVC
                  |
                  v
                 PV
                  |
                  v
          AWS EBS CSI Driver
                  |
                  v
              AWS EBS
                  |
                  v
              EBS Volume
```

### Important AWS EBS Points

1. EBS volumes are associated with an Availability Zone.
2. An EBS volume can normally be attached to only one EC2 instance at a time for standard use.
3. Multiple Pods on the same node may use a volume if supported by the driver and access configuration.
4. EBS is not a shared multi-node filesystem like EFS.
5. If you need shared file storage across multiple nodes, AWS EFS with an appropriate CSI driver is a common option.

### EBS vs EFS

| Feature | EBS | EFS |
|---|---|---|
| Storage type | Block storage | Network file storage |
| Typical access | Single-node attachment | Multiple clients |
| Kubernetes access | Commonly RWO | Commonly RWX |
| Common usage | Databases | Shared application files |
| AWS service | Elastic Block Store | Elastic File System |

---

## 8.13 Volume Expansion

Sometimes an application needs more storage.

For example:

Initially, you request:

```yaml
resources:
  requests:
    storage: 5Gi
```

Later, you need 10Gi.

If the StorageClass supports volume expansion, you can increase the PVC request.

### StorageClass Requirement

```yaml
allowVolumeExpansion: true
```

### Edit PVC

```bash
kubectl edit pvc my-pvc
```

Change:

```yaml
resources:
  requests:
    storage: 10Gi
```

Save the file.

### Check PVC

```bash
kubectl get pvc my-pvc
```

**Important:**

- You can generally increase a PVC's requested storage, not decrease it.
- The storage driver must support expansion.
- Filesystem expansion may be required.
- Some volumes may require a Pod restart or remount before the filesystem reflects the new size.

---

## 8.14 StatefulSet VolumeClaimTemplates

StatefulSets are commonly used with persistent storage.

Suppose you create a StatefulSet with 3 replicas.

Each replica needs its own storage.

Kubernetes supports this through `volumeClaimTemplates`.

### Example

```yaml
apiVersion: apps/v1
kind: StatefulSet

metadata:
  name: app

spec:
  serviceName: app-headless

  replicas: 3

  selector:
    matchLabels:
      app: app

  template:
    metadata:
      labels:
        app: app

    spec:
      containers:
        - name: app
          image: busybox:1.36

          command:
            - sh
            - -c
            - "sleep 3600"

          volumeMounts:
            - name: data
              mountPath: /data

  volumeClaimTemplates:
    - metadata:
        name: data

      spec:
        accessModes:
          - ReadWriteOnce

        storageClassName: fast-ssd

        resources:
          requests:
            storage: 10Gi
```

### What Happens?

If the StatefulSet has 3 replicas, Kubernetes creates separate PVCs:

```text
StatefulSet: app

Pod: app-0
   |
   v
PVC: data-app-0

Pod: app-1
   |
   v
PVC: data-app-1

Pod: app-2
   |
   v
PVC: data-app-2
```

Each Pod gets its own storage claim.

**Important:** Deleting a StatefulSet does not automatically delete the PVCs created by its volumeClaimTemplates. Their lifecycle and cleanup should be handled carefully.

---

## 8.15 CSI: Container Storage Interface

### What is CSI?

CSI stands for Container Storage Interface.

It is a standard interface that allows Kubernetes to communicate with external storage systems.

Before CSI, storage integrations were more tightly connected to Kubernetes.

CSI allows storage providers to develop their own drivers.

### Simple Architecture

```text
          Application Pod
                |
                v
               PVC
                |
                v
                PV
                |
                v
          Kubernetes Node
                |
                v
           CSI Driver
                |
                v
        Storage Provider API
                |
                v
          Physical / Cloud Disk
```

### Common CSI Drivers

- AWS EBS CSI Driver
- AWS EFS CSI Driver
- Azure Disk CSI Driver
- Google Persistent Disk CSI Driver
- Ceph CSI
- Longhorn
- OpenEBS

### Important CSI Components

**Controller Plugin**

Handles storage operations such as:

- Creating volumes.
- Deleting volumes.
- Attaching volumes.
- Detaching volumes.

**Node Plugin**

Runs on cluster nodes and handles operations such as:

- Mounting volumes.
- Unmounting volumes.
- Making storage available to Pods.

The exact component arrangement depends on the CSI driver.

---

## 8.16 Important Storage Commands

### PersistentVolumes

```bash
kubectl get pv
kubectl describe pv <pv-name>
```

### PersistentVolumeClaims

```bash
kubectl get pvc
kubectl get pvc -A
kubectl describe pvc <pvc-name>
```

### StorageClasses

```bash
kubectl get storageclass
kubectl get sc
kubectl describe storageclass <storage-class-name>
```

### Pods and Storage

```bash
kubectl get pods -o wide
kubectl describe pod <pod-name>
```

### Check Events

```bash
kubectl get events --sort-by=.metadata.creationTimestamp
```

### Check Volume Mounts

```bash
kubectl describe pod <pod-name>
```

### Check CSI Driver Pods

```bash
kubectl get pods -A
```

Look for the CSI driver components in the appropriate namespace.

---

## 8.17 Common Storage Problems and Troubleshooting

Storage problems are common in real Kubernetes environments.

Here are some important issues.

### Problem 1: PVC Stuck in Pending

Check:

```bash
kubectl get pvc
```

Possible reasons:

- No matching PV.
- Incorrect StorageClass.
- StorageClass does not exist.
- CSI driver is not installed.
- Insufficient cloud permissions.
- Storage provisioning failure.
- Pod scheduling or topology issue.

Describe PVC:

```bash
kubectl describe pvc <pvc-name>
```

Check StorageClasses:

```bash
kubectl get sc
```

### Problem 2: Pod Stuck in ContainerCreating

Check:

```bash
kubectl describe pod <pod-name>
```

Possible reasons:

- Volume cannot be mounted.
- EBS volume cannot be attached.
- CSI node plugin problem.
- Incorrect filesystem configuration.
- Storage volume is unavailable.

### Problem 3: Multi-Attach Error

An EBS volume may be attached to another node already.

Possible reason:

A Pod is being scheduled on a different node while its existing EBS volume is still attached elsewhere.

Check:

```bash
kubectl describe pod <pod-name>
```

Check the PVC:

```bash
kubectl get pvc
```

Check the PV:

```bash
kubectl describe pv <pv-name>
```

### Problem 4: Data Disappears After Pod Restart

Possible reason:

The application is storing data inside the container filesystem or using temporary storage.

Solution:

Use a properly configured PersistentVolumeClaim.

### Problem 5: Storage Does Not Expand

Possible reasons:

- `allowVolumeExpansion` is false.
- CSI driver does not support expansion.
- Storage backend expansion failed.
- Filesystem expansion is pending.

Check:

```bash
kubectl describe pvc <pvc-name>
```

---

## 8.18 Real-World DevOps Example: PostgreSQL on AWS EKS

Suppose you deploy a PostgreSQL database on AWS EKS.

You need persistent storage because database information must survive Pod recreation.

Architecture:

```text
                 AWS EKS
                    |
                    v
              PostgreSQL Pod
                    |
                    v
                   PVC
                    |
                    v
                   PV
                    |
                    v
              AWS EBS CSI
                    |
                    v
                AWS EBS
                    |
                    v
              Persistent Data
```

### What Happens When the Pod Crashes?

1. Kubernetes detects that the Pod is not running.
2. The workload controller creates a replacement Pod.
3. Kubernetes schedules the new Pod.
4. The storage system makes the existing volume available to the new Pod.
5. The Pod mounts the PVC.
6. The application can access its previous data.

The exact attachment and mounting process depends on the storage driver and node placement.

**Important:** Persistent storage protects data from normal container and Pod recreation. It does not replace database backups, replication, or disaster recovery.

---

## 8.19 Interview Questions and Answers

### Q1. Why do we need Volumes in Kubernetes?

Containers have temporary writable filesystems. Volumes allow containers to share files or use storage that can outlive a container.

### Q2. What is the difference between Volume and PersistentVolume?

A Volume is storage mounted inside a Pod.

A PersistentVolume is a cluster storage resource that can be claimed and used by Pods through a PVC.

### Q3. What is a PVC?

A PersistentVolumeClaim is a request for storage made by a Kubernetes user or application.

### Q4. What is a StorageClass?

A StorageClass defines how storage should be provisioned, including the provisioner and storage parameters.

### Q5. What is the difference between PV and PVC?

PV represents available storage.

PVC requests storage from Kubernetes.

### Q6. What is Dynamic Provisioning?

Dynamic Provisioning automatically creates storage when a PVC requests it through a suitable StorageClass and provisioner.

### Q7. What is Static Provisioning?

Static Provisioning means an administrator creates the PV manually before a PVC uses it.

### Q8. What is emptyDir?

emptyDir is temporary storage created for a Pod. Containers in that Pod can share it.

### Q9. What is hostPath?

hostPath mounts a file or directory from the Kubernetes node into a Pod.

### Q10. What is the difference between RWO and RWX?

RWO allows read-write mounting by one node.

RWX allows read-write mounting by multiple nodes, when supported by the storage backend.

### Q11. What is a Reclaim Policy?

It defines what happens to the storage after the PVC is deleted.

Common policies are Retain and Delete.

### Q12. What is CSI?

CSI stands for Container Storage Interface. It provides a standard way for Kubernetes to communicate with storage providers.

### Q13. What happens when a Pod using a PVC is deleted?

The PVC and PV can remain available. A replacement Pod can use the same PVC, subject to storage availability and access constraints.

### Q14. What is the difference between EBS and EFS?

EBS is block storage commonly used for databases and individual node-attached volumes.

EFS is network file storage that supports shared access from multiple clients.

### Q15. Why does a PVC remain Pending?

Possible reasons include:

- No matching PV.
- Incorrect StorageClass.
- CSI driver problems.
- Insufficient storage.
- Provisioning or topology issues.

### Q16. What is volumeClaimTemplates?

It is a StatefulSet feature that creates a separate PVC for each replica.

### Q17. What is WaitForFirstConsumer?

It delays volume provisioning and binding until a Pod using the PVC is scheduled.

This helps with storage topology and availability zone placement.

### Q18. Does PersistentVolume guarantee data backup?

No. PersistentVolume provides persistent storage, not automatic backup or disaster recovery.

---

## 8.20 Quick Revision

```text
Volume:
Storage mounted inside a Pod.

emptyDir:
Temporary storage shared by containers in a Pod.

hostPath:
Mounts a directory from the node.

PV:
Represents available persistent storage.

PVC:
Request for persistent storage.

StorageClass:
Defines how storage is provisioned.

Dynamic Provisioning:
Automatically creates storage when requested.

Static Provisioning:
Administrator creates storage manually.

CSI:
Standard interface for connecting storage providers.

RWO:
Read-write from one node.

ROX:
Read-only from many nodes.

RWX:
Read-write from many nodes.

RWOP:
Read-write from one Pod.

Retain:
Preserves storage after PVC deletion.

Delete:
Deletes the underlying storage when supported.

WaitForFirstConsumer:
Waits for Pod scheduling before volume binding/provisioning.
```

### Important Commands

```bash
# PersistentVolumes
kubectl get pv
kubectl describe pv <pv-name>

# PersistentVolumeClaims
kubectl get pvc
kubectl describe pvc <pvc-name>

# StorageClasses
kubectl get sc
kubectl describe sc <storage-class-name>

# Pods
kubectl get pods -o wide
kubectl describe pod <pod-name>

# Events
kubectl get events --sort-by=.metadata.creationTimestamp

# Check all resources
kubectl get all

# Delete resources
kubectl delete pod <pod-name>
kubectl delete pvc <pvc-name>
kubectl delete pv <pv-name>
```

**Warning:** Deleting PVCs or PVs can result in data loss depending on the reclaim policy and storage provider. Always verify the data and backup requirements before deleting storage resources.

---

**Previous:** [← Module 07: Services and Networking](./07-services-networking.md)

**Next:** [Module 09: ConfigMaps and Secrets →](./09-configmaps-secrets.md)

