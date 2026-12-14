
# Module 05: Kubernetes Pods – The Smallest Deployable Unit

> **Level:** Intermediate  
> **Objective:** Understand Pods, their lifecycle, multi-container patterns, health checks, security, and resource management.

---

## 5.1 What is a Pod?

A Pod is the **smallest deployable unit in Kubernetes**.

Important: A Pod is not the same as a container.

A Pod is a wrapper that contains one or more containers.

In simple words:

- A container runs an application.
- A Pod provides an environment to run one or more containers.
- Kubernetes manages Pods instead of managing individual containers directly.

### Important characteristics of Pods

1. A Pod can contain one or multiple containers.
2. Containers inside the same Pod share the same network.
3. Containers inside a Pod share the same IP address.
4. Containers can communicate with each other using `localhost`.
5. Containers can share storage through Volumes.
6. Pods are temporary (ephemeral). They can be created, deleted, or replaced.

### Pod Architecture

Example:

```text
             Kubernetes Pod
        +-------------------------+
        |                         |
        |     Pod IP Address      |
        |       10.244.1.5        |
        |                         |
        |  +-------------------+  |
        |  | Application       |  |
        |  | Container         |  |
        |  +-------------------+  |
        |                         |
        |  +-------------------+  |
        |  | Sidecar           |  |
        |  | Container         |  |
        |  +-------------------+  |
        |                         |
        |  +-------------------+  |
        |  | Shared Volume     |  |
        |  +-------------------+  |
        |                         |
        +-------------------------+
```

### Example: Two containers inside one Pod

Suppose we have:

- Application container running on port 8080.
- Sidecar container running on port 9090.

Both containers share the same Pod IP.

They can communicate using:

```text
localhost:8080
localhost:9090
```

**Important:** Two containers inside the same Pod cannot listen on the same IP address and port combination. Doing so causes a port conflict.

### When should we use multiple containers in one Pod?

Use multiple containers when they need to work closely together and share resources.

For example:

- Application + Log collector.
- Application + Proxy.
- Application + Monitoring helper.

For most normal applications, one application container per Pod is a good starting point.

---

## 5.2 Pod YAML Manifest

A Pod is generally created using a YAML manifest.

Let's understand a basic Pod configuration.

Create a file:

`pod.yaml`

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: nginx-pod
  namespace: default

  labels:
    app: nginx
    environment: production

  annotations:
    description: "My nginx application"

spec:
  containers:
    - name: nginx
      image: nginx:1.25

      ports:
        - containerPort: 80
          name: http
          protocol: TCP
```

### Explanation of YAML fields

| Field | Meaning |
|---|---|
| apiVersion | Kubernetes API version |
| kind | Type of resource |
| metadata | Information about the Pod |
| name | Pod name |
| namespace | Namespace where Pod will be created |
| labels | Used to identify and group resources |
| annotations | Additional information |
| spec | Desired Pod configuration |
| containers | Containers running inside the Pod |
| name | Container name |
| image | Docker/container image |
| ports | Container ports |

### Create the Pod

```bash
kubectl apply -f pod.yaml
```

Check the Pod:

```bash
kubectl get pods
```

Get detailed information:

```bash
kubectl describe pod nginx-pod
```

Delete the Pod:

```bash
kubectl delete pod nginx-pod
```

**Important:** `containerPort: 80` documents the container's intended listening port. It does not automatically expose the application outside the Pod. For that, we generally use a Service.

---

## 5.3 Pod Lifecycle

A Pod goes through different stages during its lifetime.

Understanding the lifecycle helps us troubleshoot application problems.

### Pod Lifecycle Flow

```text
              Pod Created
                   |
                   v
                Pending
                   |
                   v
              Scheduling
                   |
                   v
             Container Setup
                   |
                   v
                Running
                   |
          +--------+--------+
          |                 |
          v                 v
       Succeeded          Failed
          |                 |
          v                 v
       Completed        Terminated
```

### 1. Pending

The Pod has been accepted by Kubernetes but its containers have not all started.

Possible reasons:

- Kubernetes has not found a suitable Node.
- Insufficient CPU or memory.
- Container images are downloading.
- Persistent Volume is not available.

Check:

```bash
kubectl get pods
```

### 2. Running

The Pod has been assigned to a Node and at least one container is running or starting.

Check:

```bash
kubectl get pods
```

### 3. Succeeded

All containers in the Pod have terminated successfully.

Exit code:

```text
0
```

This is common for Jobs and one-time tasks.

### 4. Failed

All containers have terminated, and at least one container terminated unsuccessfully.

For example:

- Application error.
- Invalid command.
- Missing configuration.
- Application process crashed.

### 5. Unknown

Kubernetes cannot determine the actual state of the Pod because it cannot communicate with the Node.

This may happen when a Node becomes unreachable.

### Important: Pod Phase vs Pod Status

When you execute:

```bash
kubectl get pods
```

You might see:

```text
NAME        READY   STATUS
nginx       1/1     Running
mysql       0/1     Pending
redis       0/1     CrashLoopBackOff
```

Remember:

`CrashLoopBackOff`, `ImagePullBackOff`, and `ContainerCreating` are displayed status reasons. They are not official Pod phases.

The official Pod phases are:

- Pending
- Running
- Succeeded
- Failed
- Unknown

### Common Pod problems

| Status | Meaning | Possible solution |
|---|---|---|
| Pending | Pod cannot start yet | Check scheduling and resources |
| ImagePullBackOff | Image download failed | Check image name and registry access |
| CrashLoopBackOff | Container repeatedly crashes | Check logs and application configuration |
| ErrImagePull | Image cannot be downloaded | Check image and credentials |
| ContainerCreating | Container setup is in progress | Check events and volume setup |
| OOMKilled | Container exceeded memory limit | Investigate memory usage |

### Troubleshooting commands

```bash
kubectl get pods
kubectl describe pod nginx-pod
kubectl logs nginx-pod
kubectl logs nginx-pod --previous
kubectl get events --sort-by=.metadata.creationTimestamp
```

---

## 5.4 Pod Conditions

Pod conditions describe whether different stages of Pod initialization and readiness have been completed.

There are four important conditions.

| Condition | Meaning |
|---|---|
| PodScheduled | Pod has been assigned to a Node |
| Initialized | All init containers have completed successfully |
| ContainersReady | All containers are ready |
| Ready | Pod is ready to receive traffic |

### Example

```bash
kubectl describe pod nginx-pod
```

You might see:

```text
Conditions:
  Type              Status
  PodScheduled      True
  Initialized       True
  ContainersReady   True
  Ready             True
```

If `Ready` is False, the Pod might not receive traffic through a normal Kubernetes Service.

**Important:** Pod phase and Pod conditions are different things.

- Phase tells us the overall lifecycle stage.
- Conditions tell us whether specific requirements are satisfied.

---

## 5.5 Health Probes

Health probes are checks performed by Kubernetes to understand whether an application container is healthy and ready.

There are three main types:

1. Liveness Probe
2. Readiness Probe
3. Startup Probe

### 1. Liveness Probe

Liveness checks whether the application is still working.

Imagine your application gets stuck and stops responding.

The container process may still exist, but the application is not functioning correctly.

Kubernetes detects the failure and restarts the container after the configured failure threshold is reached.

Example:

```yaml
livenessProbe:
  httpGet:
    path: /healthz
    port: 8080

  initialDelaySeconds: 15
  periodSeconds: 10
  failureThreshold: 3
```

Meaning:

- Check `/healthz`.
- Use port 8080.
- Start checking after 15 seconds.
- Check every 10 seconds.
- Restart after three consecutive failures.

### 2. Readiness Probe

Readiness checks whether the application is ready to receive traffic.

Imagine your application is running but still connecting to the database.

It should not receive customer requests until it is ready.

Kubernetes removes the Pod from the ready endpoints of its Service while the readiness check fails.

Example:

```yaml
readinessProbe:
  httpGet:
    path: /ready
    port: 8080

  initialDelaySeconds: 5
  periodSeconds: 5
```

### 3. Startup Probe

Startup probes are useful for applications that take a long time to start.

For example:

- Java Spring Boot applications.
- Applications performing database initialization.
- Applications loading large configurations.

Example:

```yaml
startupProbe:
  httpGet:
    path: /healthz
    port: 8080

  failureThreshold: 30
  periodSeconds: 10
```

This allows the application time to start before Kubernetes begins relying on the liveness and readiness probes.

When a startup probe is configured, liveness and readiness probes do not run until the startup probe succeeds.

### Difference Between Three Probes

| Probe | Purpose | What happens when it fails? |
|---|---|---|
| Liveness | Is application alive? | Container restarts |
| Readiness | Can application receive traffic? | Removed from ready Service endpoints |
| Startup | Has application started? | Container restarts after failure threshold |

### Probe Mechanisms

Kubernetes supports different methods for performing health checks.

#### A. HTTP GET

Kubernetes sends an HTTP request to an endpoint.

```yaml
livenessProbe:
  httpGet:
    path: /healthz
    port: 8080
```

Useful for web applications.

#### B. TCP Socket

Kubernetes checks whether a TCP connection can be established.

```yaml
livenessProbe:
  tcpSocket:
    port: 3306
```

Useful for checking whether a service is accepting TCP connections.

#### C. Exec Command

Kubernetes executes a command inside the container.

```yaml
livenessProbe:
  exec:
    command:
      - cat
      - /tmp/healthy
```

If the command returns exit code 0, the probe succeeds.

#### D. gRPC

Kubernetes performs a gRPC health check.

```yaml
livenessProbe:
  grpc:
    port: 50051
```

Useful for applications implementing the gRPC health checking protocol.

### Important Probe Parameters

| Parameter | Default | Meaning |
|---|---|---|
| initialDelaySeconds | 0 | Wait before starting probes |
| periodSeconds | 10 | Time between checks |
| timeoutSeconds | 1 | Maximum time for a check |
| successThreshold | 1 | Consecutive successes needed |
| failureThreshold | 3 | Consecutive failures needed |

**Real-world tip:** Incorrect probe configuration can cause unnecessary container restarts or send traffic to applications that are not ready.

---

## 5.6 Multi-Container Pod Patterns

Sometimes one application needs additional containers to perform supporting tasks.

Kubernetes commonly uses three multi-container design patterns.

### 1. Sidecar Pattern

A sidecar is an additional container that helps the main application container.

Example:

- Main container runs the application.
- Sidecar container collects application logs.

Both containers share a volume.

Architecture:

```text
              Kubernetes Pod
          +----------------------+
          |                      |
          |  +----------------+  |
          |  | Application    |  |
          |  | Container      |  |
          |  +----------------+  |
          |          |           |
          |          v           |
          |    Shared Volume     |
          |          |           |
          |          v           |
          |  +----------------+  |
          |  | Log Collector  |  |
          |  | Container      |  |
          |  +----------------+  |
          |                      |
          +----------------------+
```

Example YAML:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: sidecar-pod

spec:
  containers:

    - name: app
      image: nginx

      volumeMounts:
        - name: logs
          mountPath: /var/log/app

    - name: log-shipper
      image: busybox

      command:
        - sh
        - -c
        - "while true; do sleep 30; done"

      volumeMounts:
        - name: logs
          mountPath: /var/log/app

  volumes:
    - name: logs
      emptyDir: {}
```

Both containers can access the shared volume.

**Real-world example:** A sidecar can collect application logs and forward them to a logging system such as Loki.

### 2. Ambassador Pattern

An ambassador container acts as a proxy between the main application and an external service.

Example:

- Application wants to connect to a database.
- Ambassador container acts as a proxy.
- Application connects to localhost.
- Ambassador forwards requests to the database.

Architecture:

```text
Application Container
        |
        | localhost
        v
Ambassador Container
        |
        v
External Database
```

Example configuration:

```yaml
spec:
  containers:

    - name: app
      image: my-app:v1

      env:
        - name: DB_HOST
          value: "localhost"

    - name: db-proxy
      image: envoyproxy/envoy:v1.28
```

Note: This is a simplified illustration. The proxy must also be configured to listen on the expected port and forward traffic to the database.

### 3. Adapter Pattern

An adapter container converts information from one format into another.

Example:

- Main application generates metrics.
- Adapter container converts metrics into a format expected by a monitoring system.
- Prometheus collects the converted metrics.

Architecture:

```text
Application
     |
     v
Metrics Adapter
     |
     v
Prometheus
```

### Difference Between Patterns

| Pattern | Purpose | Example |
|---|---|---|
| Sidecar | Supports the main application | Log collector |
| Ambassador | Acts as a proxy | Database proxy |
| Adapter | Transforms information | Metrics format converter |

---

## 5.7 Init Containers

Init containers are special containers that run before the main application containers.

They execute sequentially.

The next init container starts only after the previous one completes successfully.

The main application containers start after all init containers have completed successfully.

### Why do we need Init Containers?

Suppose your application depends on a PostgreSQL database.

Your application should start only after the database becomes reachable.

An init container can wait for the database.

### Example YAML

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: app-pod

spec:
  initContainers:

    - name: wait-for-db
      image: busybox:1.36

      command:
        - sh
        - -c
        - "until nc -z postgres-svc 5432; do echo waiting; sleep 2; done"

    - name: migrate-db
      image: my-app:v1

      command:
        - python
        - manage.py
        - migrate

  containers:

    - name: app
      image: my-app:v1
```

### Execution Flow

```text
Pod Created
    |
    v
Init Container 1
Wait for Database
    |
    v
Init Container 2
Run Database Migration
    |
    v
Main Application Container
    |
    v
Application Running
```

### Common Use Cases

- Wait for database availability.
- Run database migrations.
- Download configuration files.
- Prepare directories.
- Set file permissions.

**Important:** If an init container fails, Kubernetes normally retries it according to the Pod restart policy. The main application containers will not start until initialization succeeds.

---

## 5.8 Static Pods

A Static Pod is a Pod managed directly by the kubelet on a specific Node.

Unlike normal Pods, Static Pods are not created through the Kubernetes API Server.

### Important characteristics

1. Managed directly by kubelet.
2. Defined in a manifest file on the Node.
3. Commonly used for Kubernetes control plane components.
4. Cannot be managed like normal Pods through API operations.
5. A mirror Pod may appear in the API Server.

### Static Pod location

In many kubeadm-based Kubernetes installations, the default directory is:

```text
/etc/kubernetes/manifests/
```

Example:

```text
/etc/kubernetes/manifests/
    |
    |-- kube-apiserver.yaml
    |-- kube-controller-manager.yaml
    |-- kube-scheduler.yaml
    |-- etcd.yaml
```

### Check Static Pod configuration

```bash
cat /var/lib/kubelet/config.yaml | grep staticPodPath
```

Example output:

```text
staticPodPath: /etc/kubernetes/manifests
```

The exact configuration location can vary depending on how Kubernetes was installed.

### What is a Mirror Pod?

A mirror Pod is an API representation of a Static Pod.

It allows us to see information about the Static Pod through kubectl.

However, deleting or modifying the mirror Pod through the API does not manage the actual Static Pod. The kubelet continues managing it from its local manifest.

---

## 5.9 Pod Security Context

Security Context defines security settings for Pods and containers.

It controls how containers run and what permissions they have.

For example:

- Which Linux user runs the application?
- Which Linux group does it use?
- Can the container get additional privileges?
- Can it modify the root filesystem?
- Which Linux capabilities are allowed?

### Example YAML

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: secure-pod

spec:
  securityContext:
    runAsUser: 1000
    runAsGroup: 3000
    fsGroup: 2000

  containers:
    - name: app
      image: nginx

      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        runAsNonRoot: true

        capabilities:
          drop:
            - ALL
          add:
            - NET_BIND_SERVICE
```

### Explanation

| Field | Meaning |
|---|---|
| runAsUser | Linux user ID |
| runAsGroup | Linux group ID |
| fsGroup | Group used for supported volume permissions |
| allowPrivilegeEscalation | Controls privilege escalation |
| readOnlyRootFilesystem | Makes the container root filesystem read-only |
| runAsNonRoot | Prevents running as root |
| capabilities | Controls Linux capabilities |

### Pod-Level vs Container-Level Security Context

**Pod-level:**

```yaml
spec:
  securityContext:
    runAsUser: 1000
```

Applies to containers unless overridden by container-level settings.

**Container-level:**

```yaml
containers:
  - name: app
    securityContext:
      allowPrivilegeEscalation: false
```

Applies to that specific container.

Container-level settings can override applicable Pod-level settings.

**Real-world DevOps tip:** Running containers as non-root users and disabling unnecessary privileges helps reduce security risks.

Note: `readOnlyRootFilesystem: true` may require writable temporary or application directories to be mounted separately.

---

## 5.10 Resource Management

Kubernetes needs CPU and memory information to schedule and manage containers.

We use two important settings:

1. Resource Requests.
2. Resource Limits.

### 1. Resource Requests

Requests define the amount of CPU and memory Kubernetes uses when scheduling a container.

Example:

```yaml
resources:
  requests:
    cpu: "100m"
    memory: "128Mi"
```

Meaning:

- CPU request = 100 millicores.
- Memory request = 128 MiB.

Kubernetes tries to schedule the Pod on a Node with sufficient available resources.

### 2. Resource Limits

Limits define the maximum CPU and memory resources a container can consume.

Example:

```yaml
resources:
  limits:
    cpu: "500m"
    memory: "256Mi"
```

Meaning:

- CPU limit = 0.5 CPU.
- Memory limit = 256 MiB.

### Complete Example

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
          cpu: "100m"
          memory: "128Mi"

        limits:
          cpu: "500m"
          memory: "256Mi"
```

### Understanding CPU Units

| CPU Value | Meaning |
|---|---|
| 100m | 0.1 CPU |
| 250m | 0.25 CPU |
| 500m | 0.5 CPU |
| 1000m | 1 CPU |
| 2000m | 2 CPUs |

`m` means millicores.

1000 millicores = 1 CPU core.

### Understanding Memory Units

| Value | Meaning |
|---|---|
| 128Mi | 128 MiB |
| 256Mi | 256 MiB |
| 512Mi | 512 MiB |
| 1Gi | 1 GiB |
| 2Gi | 2 GiB |

### What happens when limits are exceeded?

**CPU limit exceeded:**

The container is throttled. Kubernetes restricts CPU usage.

**Memory limit exceeded:**

The container may be terminated with `OOMKilled`.

OOMKilled means the container was killed because it exceeded its memory limit.

Check:

```bash
kubectl describe pod resource-pod
```

Check resource usage:

```bash
kubectl top pod resource-pod
```

---

## 5.11 Kubernetes QoS Classes

QoS means Quality of Service.

Kubernetes assigns a QoS class to each Pod based on its CPU and memory requests and limits.

There are three QoS classes.

### 1. Guaranteed

A Pod receives Guaranteed QoS when every container has CPU and memory requests equal to their corresponding limits, with both specified.

Example:

```yaml
resources:
  requests:
    cpu: "500m"
    memory: "256Mi"

  limits:
    cpu: "500m"
    memory: "256Mi"
```

Guaranteed Pods have the highest priority against memory-pressure eviction among the three QoS classes.

### 2. Burstable

A Pod receives Burstable QoS when it does not qualify for Guaranteed but at least one container has a CPU or memory request or limit.

Example:

```yaml
resources:
  requests:
    cpu: "100m"
    memory: "128Mi"

  limits:
    cpu: "500m"
    memory: "256Mi"
```

### 3. BestEffort

A Pod receives BestEffort QoS when no container in the Pod specifies CPU or memory requests or limits.

Example:

```yaml
containers:
  - name: nginx
    image: nginx
```

### QoS Comparison

| QoS Class | Condition | Eviction Priority |
|---|---|---|
| Guaranteed | Requests equal limits for CPU and memory in every container | Lowest eviction priority |
| Burstable | Does not qualify for Guaranteed but has at least one resource request or limit | Middle |
| BestEffort | No CPU or memory requests or limits | Highest eviction priority |

### Check Pod QoS Class

```bash
kubectl get pod resource-pod -o jsonpath='{.status.qosClass}'
```

Example output:

```text
Burstable
```

**Important:** QoS is especially important when a Node experiences memory pressure.

---

## 5.12 Complete Pod Example

Let's combine important Pod concepts into one example.

Create a file named `complete-pod.yaml`.

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: complete-pod

  labels:
    app: nginx
    environment: production

spec:
  restartPolicy: Always

  terminationGracePeriodSeconds: 30

  securityContext:
    runAsNonRoot: true
    runAsUser: 101

  initContainers:
    - name: initialization
      image: busybox:1.36
      command:
        - sh
        - -c
        - "echo Initializing application"

  containers:
    - name: nginx
      image: nginx:1.25

      ports:
        - containerPort: 80

      resources:
        requests:
          cpu: "100m"
          memory: "128Mi"

        limits:
          cpu: "500m"
          memory: "256Mi"

      livenessProbe:
        httpGet:
          path: /
          port: 80
        periodSeconds: 10

      readinessProbe:
        httpGet:
          path: /
          port: 80
        periodSeconds: 5
```

### Important Note

This is an educational example combining several concepts. The official Nginx image and its runtime configuration may need adjustments for non-root execution and writable directories. Also, the root URL check is only a simple demonstration, not necessarily a complete application health check.

Create the Pod:

```bash
kubectl apply -f complete-pod.yaml
```

Check the Pod:

```bash
kubectl get pods
```

Check detailed information:

```bash
kubectl describe pod complete-pod
```

Check logs:

```bash
kubectl logs complete-pod
```

Delete the Pod:

```bash
kubectl delete -f complete-pod.yaml
```

---

## 5.13 Important Real-World DevOps Scenarios

### Scenario 1: Pod is in CrashLoopBackOff

Problem:

Your application container keeps restarting.

Troubleshooting:

```bash
kubectl get pods
kubectl describe pod my-pod
kubectl logs my-pod
kubectl logs my-pod --previous
```

Possible reasons:

- Application configuration error.
- Database connection failure.
- Incorrect startup command.
- Missing environment variables.
- Application process crashing.

Solution:

Check logs, identify the root cause and fix the application configuration.

### Scenario 2: Pod is in ImagePullBackOff

Problem:

Kubernetes cannot download the container image.

Check:

```bash
kubectl describe pod my-pod
```

Possible reasons:

- Incorrect image name.
- Incorrect image tag.
- Private registry authentication problem.
- Image does not exist.

Solution:

Verify the image and registry credentials.

### Scenario 3: Pod is Pending

Problem:

Pod is not getting scheduled.

Check:

```bash
kubectl describe pod my-pod
kubectl get nodes
kubectl top nodes
```

Possible reasons:

- Insufficient CPU.
- Insufficient memory.
- Node selector mismatch.
- Taints and tolerations.
- Persistent Volume problems.

Solution:

Check scheduling events and resolve the resource or scheduling issue.

### Scenario 4: Pod is Running but application is not accessible

Check:

```bash
kubectl get pods
kubectl describe pod my-pod
kubectl get svc
kubectl get endpoints
```

On modern clusters, you can also check EndpointSlices:

```bash
kubectl get endpointslices
```

Possible reasons:

- Application is not listening on the expected port.
- Service selector does not match Pod labels.
- Readiness probe is failing.
- Incorrect Service targetPort.

Solution:

Check application ports, Service selectors and readiness conditions.

---

## 5.14 Important Interview Questions

### Q1. What is a Pod?

A Pod is the smallest deployable unit in Kubernetes. It contains one or more containers that share networking and can share storage.

### Q2. Can a Pod contain multiple containers?

Yes. Multiple containers can run inside one Pod and share the same network namespace and shared volumes.

### Q3. What is the difference between a Pod and a Container?

A container runs an application, whereas a Pod is a Kubernetes object that provides an environment for one or more containers.

### Q4. What happens when a Pod dies?

A standalone Pod is not automatically recreated just because it dies. If managed by a Deployment or another controller, Kubernetes can create a replacement Pod.

### Q5. What is CrashLoopBackOff?

It means a container repeatedly crashes and Kubernetes is waiting before attempting another restart.

### Q6. What is the difference between Liveness and Readiness probes?

Liveness checks whether an application is functioning. Readiness checks whether it can receive traffic.

### Q7. What is a Startup Probe?

It checks whether an application has completed its startup process. It protects slow-starting applications from premature liveness failures.

### Q8. What is an Init Container?

An Init Container runs before the main application containers and performs initialization tasks.

### Q9. What is a Sidecar Container?

A sidecar is an additional container that provides supporting functionality to the main application, such as log collection.

### Q10. What is a Static Pod?

A Static Pod is managed directly by the kubelet using a local manifest file instead of being created through the API Server.

### Q11. What is OOMKilled?

OOMKilled means the container was terminated because it exceeded its available memory limit or the system killed it due to memory pressure.

### Q12. What is the difference between Resource Requests and Limits?

Requests help Kubernetes schedule a Pod. Limits restrict the maximum CPU or memory a container can consume.

### Q13. What are Kubernetes QoS classes?

There are three classes:

- Guaranteed
- Burstable
- BestEffort

They help Kubernetes determine Pod eviction priority during resource pressure.

### Q14. Can two containers inside the same Pod use the same port?

No. They share the same network namespace, so they cannot bind to the same IP address and port combination.

### Q15. What is a Mirror Pod?

A Mirror Pod is an API representation of a Static Pod. The kubelet continues managing the actual Static Pod using its local manifest.

---

## 5.15 Practical Hands-on Lab

**Objective:** Create a Pod, configure resource requests and limits, check its health, inspect logs and delete it.

### Step 1: Create a YAML file

```bash
nano nginx-pod.yaml
```

Add:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: nginx-pod

  labels:
    app: nginx

spec:
  containers:
    - name: nginx
      image: nginx

      ports:
        - containerPort: 80

      resources:
        requests:
          cpu: "100m"
          memory: "128Mi"

        limits:
          cpu: "500m"
          memory: "256Mi"

      livenessProbe:
        httpGet:
          path: /
          port: 80
        periodSeconds: 10

      readinessProbe:
        httpGet:
          path: /
          port: 80
        periodSeconds: 5
```

### Step 2: Create the Pod

```bash
kubectl apply -f nginx-pod.yaml
```

### Step 3: Check Pod status

```bash
kubectl get pods
```

### Step 4: Get detailed information

```bash
kubectl describe pod nginx-pod
```

### Step 5: Check logs

```bash
kubectl logs nginx-pod
```

### Step 6: Enter inside the container

```bash
kubectl exec -it nginx-pod -- /bin/sh
```

### Step 7: Check Nginx files

```bash
ls /usr/share/nginx/html
```

### Step 8: Test application using port forwarding

Open another terminal:

```bash
kubectl port-forward pod/nginx-pod 8080:80
```

Open your browser:

```text
http://localhost:8080
```

You should see the Nginx welcome page.

### Step 9: Check resource usage

```bash
kubectl top pod nginx-pod
```

This requires Metrics Server.

### Step 10: Delete the Pod

```bash
kubectl delete pod nginx-pod
```

---

## 5.16 Quick Revision Cheat Sheet

| Concept | Meaning |
|---|---|
| Pod | Smallest deployable Kubernetes unit |
| Container | Runs the application |
| Pod IP | Shared IP for containers inside the Pod |
| Init Container | Runs before main containers |
| Sidecar | Supports the main application |
| Ambassador | Acts as a proxy |
| Adapter | Transforms information |
| Static Pod | Managed directly by kubelet |
| Mirror Pod | API representation of Static Pod |
| Liveness Probe | Checks whether application is alive |
| Readiness Probe | Checks whether application can receive traffic |
| Startup Probe | Checks whether application has started |
| Resource Requests | Resources required for scheduling |
| Resource Limits | Maximum allowed resources |
| OOMKilled | Container killed due to memory exhaustion |
| QoS | Quality of Service class |

---

## 5.17 What You Should Remember

1. Pod is the smallest deployable unit in Kubernetes.
2. A Pod can contain one or multiple containers.
3. Containers inside a Pod share networking.
4. Pods are ephemeral.
5. Init Containers run before application containers.
6. Sidecars provide additional functionality.
7. Liveness probes check application health.
8. Readiness probes control whether a Pod receives traffic.
9. Startup probes protect slow-starting applications.
10. Static Pods are managed by kubelet.
11. Resource requests help Kubernetes schedule Pods.
12. Resource limits restrict container resource usage.
13. OOMKilled indicates a memory-related termination.
14. Kubernetes has three QoS classes: Guaranteed, Burstable and BestEffort.

---

**Previous:** [← Module 04](./04-kubectl-commands.md) | **Next:** [Module 06 →](./06-workload-controllers.md)

