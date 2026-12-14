
# Module 04: kubectl – The Kubernetes Command-Line Tool

> **Level:** Beginner  
> **Objective:** Learn how to manage and troubleshoot Kubernetes resources using kubectl.

---

## 4.1 What is kubectl?

`kubectl` (Kube Control) is a command-line tool used to communicate with and manage a Kubernetes cluster.

In simple words:

**kubectl is the tool we use to give instructions to Kubernetes.**

Using kubectl, we can:

- Create Pods and Deployments.
- Delete Kubernetes resources.
- Check Pod and Node status.
- View application logs.
- Troubleshoot application issues.
- Scale applications.
- Update container images.
- Manage Services and Namespaces.

### How does kubectl work?

The communication flow is:

1. We execute a kubectl command.
2. kubectl sends a request to the Kubernetes API Server.
3. API Server validates and processes the request.
4. Kubernetes components perform the required operation.
5. We receive the result in our terminal.

**Important:** kubectl communicates with the Kubernetes API Server, not directly with Pods.

---

## 4.2 Understanding kubectl Command Syntax

Basic syntax:

```bash
kubectl [command] [TYPE] [NAME] [flags]
```

| Part | Meaning | Example |
|---|---|---|
| kubectl | Kubernetes CLI tool | kubectl |
| command | Operation to perform | get, create, delete |
| TYPE | Resource type | pod, service, deployment |
| NAME | Resource name | nginx |
| flags | Additional options | -n dev, -o yaml |

### Example

```bash
kubectl get pods -n dev
```

Explanation:

- `kubectl` = Kubernetes command-line tool.
- `get` = Retrieve information.
- `pods` = Resource we want to check.
- `-n dev` = Check Pods inside the dev namespace.

---

## 4.3 Cluster Information Commands

These commands help us understand our Kubernetes cluster.

### 1. Check cluster information

```bash
kubectl cluster-info
```

Shows the Kubernetes control plane address and available cluster endpoints.

### 2. Check Nodes

```bash
kubectl get nodes
```

Displays all Nodes in the cluster.

Example output:

```text
NAME           STATUS   ROLES           AGE   VERSION
master-node    Ready    control-plane   10d   v1.30.0
worker-node    Ready    <none>          10d   v1.30.0
```

`Ready` means the Node is healthy and available to run workloads.

### 3. Get additional Node information

```bash
kubectl get nodes -o wide
```

Displays additional information such as:

- Internal IP address.
- External IP address.
- Operating system.
- Container runtime.

### 4. List Kubernetes resource types

```bash
kubectl api-resources
```

Displays available resource types such as:

- Pods
- Services
- Deployments
- ConfigMaps
- Secrets
- StatefulSets

### 5. Check supported API versions

```bash
kubectl api-versions
```

Displays API versions supported by the cluster.

### 6. Get built-in Kubernetes documentation

```bash
kubectl explain pod
```

Explains the Pod resource.

```bash
kubectl explain pod.spec.containers
```

Explains the containers section inside a Pod specification.

**Tip:** Use `kubectl explain` whenever you don't remember a Kubernetes YAML field.

### Note about componentstatuses

```bash
kubectl get componentstatuses
```

This is an old and deprecated command. Modern Kubernetes clusters should use component-specific health checks and other monitoring methods instead.

---

## 4.4 Creating Kubernetes Resources

There are two main ways to create Kubernetes resources.

### Method 1: Declarative Approach (Recommended)

In this approach, we define our desired configuration in a YAML file.

Create a file named `pod.yaml`:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: nginx-pod

spec:
  containers:
    - name: nginx
      image: nginx:latest
      ports:
        - containerPort: 80
```

Apply the configuration:

```bash
kubectl apply -f pod.yaml
```

Explanation:

- `apply` = Creates or updates a resource.
- `-f` = Specifies a file.
- `pod.yaml` = Kubernetes configuration file.

Check the Pod:

```bash
kubectl get pods
```

Apply an entire directory:

```bash
kubectl apply -f ./manifests/
```

You can also apply a manifest from a URL:

```bash
kubectl apply -f https://example.com/manifest.yaml
```

**Important:** Declarative configuration is commonly used in production because YAML files can be stored in Git and maintained through CI/CD and GitOps workflows.

### Method 2: Imperative Approach

In this approach, we directly execute commands without creating a YAML file first.

Create a Deployment:

```bash
kubectl create deployment nginx --image=nginx
```

Create a Namespace:

```bash
kubectl create namespace dev
```

Create a Pod:

```bash
kubectl run my-pod --image=nginx --port=80
```

Create a ClusterIP Service:

```bash
kubectl create service clusterip my-svc --tcp=80:8080
```

Expose a Deployment:

```bash
kubectl expose deployment nginx --port=80 --type=NodePort
```

### Declarative vs Imperative

| Declarative | Imperative |
|---|---|
| Uses YAML files | Uses direct commands |
| Uses kubectl apply | Uses kubectl create |
| Easy to maintain in Git | Useful for quick operations |
| Recommended for production workflows | Useful for testing and quick tasks |

---

## 4.5 Getting Kubernetes Resources

The `get` command is one of the most frequently used kubectl commands.

### 1. Get all Pods

```bash
kubectl get pods
```

Example output:

```text
NAME         READY   STATUS    RESTARTS   AGE
nginx-pod    1/1     Running   0          5m
mysql-pod    0/1     Pending   0          2m
```

Understanding the columns:

| Column | Meaning |
|---|---|
| NAME | Pod name |
| READY | Ready containers / total containers |
| STATUS | Current displayed Pod status |
| RESTARTS | Number of container restarts |
| AGE | How long the Pod has existed |

### 2. Get detailed Pod information

```bash
kubectl get pods -o wide
```

### 3. Get Pod YAML configuration

```bash
kubectl get pod nginx-pod -o yaml
```

Displays the complete configuration and current state of the Pod.

### 4. Get JSON output

```bash
kubectl get pods -o json
```

Useful for automation and scripting.

### 5. Get Pods from all Namespaces

```bash
kubectl get pods -A
```

`-A` means `--all-namespaces`.

### 6. Get Pods from a specific Namespace

```bash
kubectl get pods -n kube-system
```

### 7. Display Pod labels

```bash
kubectl get pods --show-labels
```

### 8. Filter Pods using labels

```bash
kubectl get pods -l app=nginx
```

Displays Pods with the label `app=nginx`.

### 9. Filter Pods using their phase

```bash
kubectl get pods --field-selector=status.phase=Running
```

Displays Pods whose phase is Running.

### 10. Sort Pods by creation time

```bash
kubectl get pods --sort-by=.metadata.creationTimestamp
```

### 11. Get multiple resource types

```bash
kubectl get pods,services,deployments
```

### 12. Get common Kubernetes resources

```bash
kubectl get all
```

**Important:** `kubectl get all` does not show literally every Kubernetes resource. It displays a selected set of common resources in the current Namespace.

### 13. Display custom columns

```bash
kubectl get pods -o custom-columns=NAME:.metadata.name,STATUS:.status.phase,NODE:.spec.nodeName
```

Displays only the information you need.

---

## 4.6 Describing Kubernetes Resources

The `describe` command provides detailed information about a Kubernetes resource.

Example:

```bash
kubectl describe pod nginx-pod
```

It displays:

- Pod name.
- Namespace.
- Labels.
- Container information.
- Container image.
- IP address.
- Node name.
- Conditions.
- Events.

### Why is describe important?

Suppose your Pod is not starting.

First execute:

```bash
kubectl get pods
```

Output:

```text
NAME        READY   STATUS             RESTARTS
nginx-pod   0/1     ImagePullBackOff   0
```

Now execute:

```bash
kubectl describe pod nginx-pod
```

Check the Events section at the bottom.

You might find:

```text
Failed to pull image "nginx-invalid"
```

Now you know the issue is related to the image name or image availability.

Other examples:

```bash
kubectl describe node worker-1

kubectl describe service my-svc

kubectl describe deployment my-app
```

**Remember:**

- `get` = Quickly check resource status.
- `describe` = Investigate detailed information and events.

---

## 4.7 Editing and Updating Resources

Sometimes we need to update an existing application.

For example:

- Change the Docker image.
- Increase the number of Pods.
- Update configurations.
- Roll back an application.

### 1. Edit a Deployment

```bash
kubectl edit deployment my-app
```

Opens the Deployment configuration in your configured terminal editor.

You can modify the configuration and save it.

### 2. Update container image

```bash
kubectl set image deployment/my-app app=nginx:1.26
```

Explanation:

- `deployment/my-app` = Deployment name.
- `app` = Container name inside the Deployment.
- `nginx:1.26` = New image.

### 3. Scale a Deployment

```bash
kubectl scale deployment my-app --replicas=5
```

Changes the desired number of replicas to five.

For example:

Before scaling:

```text
2 Pods Running
```

After scaling:

```text
5 Pods Running
```

### 4. Check rollout status

```bash
kubectl rollout status deployment/my-app
```

Checks whether the latest Deployment update has completed successfully.

### 5. Check rollout history

```bash
kubectl rollout history deployment/my-app
```

Displays previous Deployment revisions.

### 6. Roll back a Deployment

```bash
kubectl rollout undo deployment/my-app
```

Rolls back to the previous revision.

Roll back to a specific revision:

```bash
kubectl rollout undo deployment/my-app --to-revision=2
```

### 7. Patch a resource

```bash
kubectl patch deployment my-app -p '{"spec":{"replicas":3}}'
```

Changes the Deployment replica count to three.

**Important:** Avoid changing a running Pod's container image directly. Many Pod fields are immutable. Update the Deployment instead.

---

## 4.8 Deleting Kubernetes Resources

The `delete` command removes Kubernetes resources.

### Delete a specific Pod

```bash
kubectl delete pod nginx-pod
```

### Delete a Deployment

```bash
kubectl delete deployment nginx
```

### Delete resources using YAML

```bash
kubectl delete -f pod.yaml
```

### Delete all Pods in the current Namespace

```bash
kubectl delete pods --all
```

### Delete common resources in a specific Namespace

```bash
kubectl delete all --all -n dev
```

**Important:** This does not delete every possible Kubernetes resource, such as Secrets and ConfigMaps.

### Force delete a Pod

```bash
kubectl delete pod nginx-pod --grace-period=0 --force
```

Use force deletion carefully. The API object can be removed before Kubernetes confirms that the container has stopped on its Node.

---

## 4.9 Debugging and Troubleshooting

This is one of the most important sections for real-world DevOps engineers.

When an application fails, we need to identify the root cause.

### 1. Check Pod logs

```bash
kubectl logs nginx-pod
```

Displays logs from the Pod's container.

### 2. Check logs of a specific container

```bash
kubectl logs nginx-pod -c nginx
```

Useful when a Pod contains multiple containers.

### 3. Check previous container logs

```bash
kubectl logs nginx-pod --previous
```

Useful when a container crashes and restarts.

### 4. Continuously monitor logs

```bash
kubectl logs nginx-pod -f
```

`-f` means follow.

It continuously displays new log entries.

### 5. Display the last 100 log lines

```bash
kubectl logs nginx-pod --tail=100
```

### 6. Display logs from the last hour

```bash
kubectl logs nginx-pod --since=1h
```

### 7. Check logs using labels

```bash
kubectl logs -l app=nginx --all-containers=true
```

### 8. Enter inside a Pod

```bash
kubectl exec -it nginx-pod -- /bin/sh
```

Opens a shell inside the container.

After entering:

```bash
ls
pwd
ps
```

To exit:

```bash
exit
```

**Note:** Use `/bin/bash` if Bash is installed. Lightweight images such as Alpine often provide only `/bin/sh`.

### 9. Execute a command inside a Pod

```bash
kubectl exec nginx-pod -- ls /usr/share/nginx/html
```

You don't need to open an interactive shell for this command.

### 10. Execute a command in a specific container

```bash
kubectl exec -it nginx-pod -c sidecar -- /bin/sh
```

### 11. Port forwarding

```bash
kubectl port-forward pod/nginx-pod 8080:80
```

Now open:

```text
http://localhost:8080
```

Your local port 8080 forwards traffic to port 80 inside the Pod.

You can also forward a Service:

```bash
kubectl port-forward service/my-svc 8080:80
```

### 12. Check CPU and Memory usage

```bash
kubectl top nodes
```

Displays Node resource usage.

```bash
kubectl top pods
```

Displays Pod resource usage.

```bash
kubectl top pods --containers
```

Displays resource usage for individual containers.

**Note:** These commands normally require Metrics Server to be installed and working.

### 13. Check Kubernetes events

```bash
kubectl get events
```

Sort events by creation time:

```bash
kubectl get events --sort-by=.metadata.creationTimestamp
```

Check events in a specific Namespace:

```bash
kubectl get events -n kube-system
```

### Real-world troubleshooting example

Suppose your application is not working.

Follow this process:

```bash
# Step 1: Check Pods
kubectl get pods -A

# Step 2: Get detailed information
kubectl describe pod my-pod -n dev

# Step 3: Check application logs
kubectl logs my-pod -n dev

# Step 4: Check previous logs if the container restarted
kubectl logs my-pod -n dev --previous

# Step 5: Check resource usage
kubectl top pods -n dev

# Step 6: Check events
kubectl get events -n dev --sort-by=.metadata.creationTimestamp
```

This helps identify common issues:

- ImagePullBackOff
- CrashLoopBackOff
- OOMKilled
- Failed scheduling
- Application errors
- Insufficient CPU or memory

---

## 4.10 Labels and Annotations

Both labels and annotations attach additional information to Kubernetes resources.

However, their purposes are different.

### What are Labels?

Labels are key-value pairs used to identify and group Kubernetes resources.

Example:

```yaml
metadata:
  name: nginx-pod
  labels:
    app: nginx
    environment: production
```

Here:

- `app=nginx`
- `environment=production`

### Add a label

```bash
kubectl label pod nginx-pod environment=production
```

### Remove a label

```bash
kubectl label pod nginx-pod environment-
```

### Show labels

```bash
kubectl get pods --show-labels
```

### Filter using labels

```bash
kubectl get pods -l environment=production
```

### What are Annotations?

Annotations store additional information about a Kubernetes resource.

For example:

- Application owner.
- Build number.
- Git commit.
- Description.
- Monitoring configuration.

Add an annotation:

```bash
kubectl annotate pod nginx-pod description="My application"
```

Remove an annotation:

```bash
kubectl annotate pod nginx-pod description-
```

### Labels vs Annotations

| Labels | Annotations |
|---|---|
| Identify resources | Store additional information |
| Support selectors | Not used for normal label selection |
| Useful for grouping | Useful for metadata |
| Example: app=nginx | Example: build=12345 |

---

## 4.11 Output Formatting

Sometimes we don't need complete output. We only need specific information.

Kubernetes provides different output formats.

| Flag | Purpose |
|---|---|
| -o wide | Additional information |
| -o yaml | YAML configuration |
| -o json | JSON output |
| -o name | Resource names only |
| -o jsonpath | Extract specific fields |
| -o custom-columns | Create custom columns |

### JSONPath

JSONPath helps extract specific information from Kubernetes resources.

Example 1: Get all Pod names.

```bash
kubectl get pods -o jsonpath='{.items[*].metadata.name}'
```

Example 2: Get Node internal IP addresses.

```bash
kubectl get nodes -o jsonpath='{.items[*].status.addresses[?(@.type=="InternalIP")].address}'
```

Example 3: Get Pod names and statuses.

```bash
kubectl get pods -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.status.phase}{"\n"}{end}'
```

Example output:

```text
nginx-pod    Running
mysql-pod    Pending
redis-pod    Running
```

**Remember:** JSONPath is useful in shell scripting and DevOps automation.

---

## 4.12 Imperative Commands for CKA/CKAD Exams

In Kubernetes certification exams, speed matters.

Instead of manually writing every YAML file, you can generate YAML using kubectl.

### 1. Generate Pod YAML

```bash
kubectl run nginx --image=nginx --dry-run=client -o yaml > pod.yaml
```

Creates a YAML file without creating the actual Pod.

### 2. Generate Deployment YAML

```bash
kubectl create deployment app --image=nginx --dry-run=client -o yaml > deploy.yaml
```

### 3. Generate Service YAML

```bash
kubectl create service clusterip my-svc --tcp=80:80 --dry-run=client -o yaml
```

### 4. Generate NodePort Service YAML

```bash
kubectl expose pod nginx --port=80 --type=NodePort --dry-run=client -o yaml
```

### What is dry-run?

`--dry-run=client` means kubectl prepares the request locally without creating the resource in the cluster.

It is useful for generating and checking YAML files.

### 5. Create Pod with Resource Requests and Limits

```bash
kubectl run nginx --image=nginx \
  --requests='cpu=100m,memory=128Mi' \
  --limits='cpu=200m,memory=256Mi'
```

Explanation:

| Resource | Request | Limit |
|---|---|---|
| CPU | 100m | 200m |
| Memory | 128Mi | 256Mi |

- Request = Amount of resources requested for scheduling.
- Limit = Maximum resources the container can consume.

### 6. Create ConfigMap

```bash
kubectl create configmap my-config --from-literal=key1=value1
```

ConfigMaps store non-sensitive configuration data.

You can also create a ConfigMap from a file:

```bash
kubectl create configmap my-config --from-file=config.txt
```

### 7. Create Secret

```bash
kubectl create secret generic my-secret --from-literal=password=myPassword
```

Secrets store sensitive configuration data.

**Important:** Kubernetes Secrets are not automatically encrypted just because they are Base64 encoded. Configure encryption at rest and proper access controls.

---

## 4.13 Aliases and Productivity

DevOps engineers execute kubectl commands frequently.

Aliases help save time.

### Create aliases

Open your terminal:

```bash
nano ~/.bashrc
```

Add these lines:

```bash
alias k='kubectl'
alias kg='kubectl get'
alias kd='kubectl describe'
alias kl='kubectl logs'
alias ka='kubectl apply -f'
alias kdel='kubectl delete'
alias kex='kubectl exec -it'
```

Save the file and execute:

```bash
source ~/.bashrc
```

Now instead of:

```bash
kubectl get pods
```

You can execute:

```bash
k get pods
```

Instead of:

```bash
kubectl describe pod nginx-pod
```

You can execute:

```bash
kd pod nginx-pod
```

### Enable Auto-completion

Auto-completion suggests available kubectl commands and resource names when you press the Tab key.

For Bash:

```bash
source <(kubectl completion bash)
```

Enable it permanently:

```bash
echo 'source <(kubectl completion bash)' >> ~/.bashrc
```

For the `k` alias:

```bash
complete -o default -F __start_kubectl k
```

---

## 4.14 Additional Important Commands

These commands are also useful in real-world DevOps projects.

### Check current Kubernetes context

```bash
kubectl config current-context
```

### List all contexts

```bash
kubectl config get-contexts
```

### Switch Kubernetes context

```bash
kubectl config use-context my-cluster
```

### Check current Namespace

```bash
kubectl config view --minify --output 'jsonpath={..namespace}'
```

### Change current Namespace

```bash
kubectl config set-context --current --namespace=dev
```

### Check Services

```bash
kubectl get services
```

### Check Deployments

```bash
kubectl get deployments
```

### Watch resources continuously

```bash
kubectl get pods -w
```

`-w` means watch. It continuously displays changes.

### Check Persistent Volumes

```bash
kubectl get pv
```

### Check Persistent Volume Claims

```bash
kubectl get pvc
```

### Check ReplicaSets

```bash
kubectl get rs
```

---

## 4.15 Important DevOps Interview Questions

### Q1. What is kubectl?

kubectl is a command-line tool used to communicate with the Kubernetes API Server and manage Kubernetes resources.

### Q2. What is the difference between kubectl get and kubectl describe?

- `get` displays resource information.
- `describe` displays detailed information, conditions and events.

### Q3. What is the difference between kubectl apply and kubectl create?

- `apply` is primarily used for declarative resource management and can create or update resources.
- `create` creates a resource and normally returns an error if it already exists.

### Q4. How do you check logs of a crashed container?

```bash
kubectl logs pod-name --previous
```

### Q5. How do you enter inside a Pod?

```bash
kubectl exec -it pod-name -- /bin/sh
```

### Q6. How do you scale a Deployment?

```bash
kubectl scale deployment my-app --replicas=5
```

### Q7. How do you roll back a Deployment?

```bash
kubectl rollout undo deployment my-app
```

### Q8. How do you check Pods in all Namespaces?

```bash
kubectl get pods -A
```

### Q9. How do you check CPU and memory usage?

```bash
kubectl top nodes
kubectl top pods
```

### Q10. What is the purpose of --dry-run=client?

It allows us to test or generate a Kubernetes resource configuration without creating the actual resource.

### Q11. What is the difference between Labels and Annotations?

Labels identify and group resources, whereas annotations store additional metadata.

### Q12. How do you check why a Pod is failing?

```bash
kubectl describe pod pod-name
kubectl logs pod-name
kubectl get events
```

---

## 4.16 Practical Hands-on Lab

**Objective:** Create an Nginx Deployment, expose it, check it, scale it and delete it.

### Step 1: Create a Deployment

```bash
kubectl create deployment nginx-app --image=nginx
```

### Step 2: Check Deployment

```bash
kubectl get deployments
```

### Step 3: Check Pods

```bash
kubectl get pods -o wide
```

### Step 4: Describe Deployment

```bash
kubectl describe deployment nginx-app
```

### Step 5: Scale to three replicas

```bash
kubectl scale deployment nginx-app --replicas=3
```

### Step 6: Verify Pods

```bash
kubectl get pods
```

You should see three Pods.

### Step 7: Expose the Deployment

```bash
kubectl expose deployment nginx-app --port=80 --type=NodePort
```

### Step 8: Check Service

```bash
kubectl get services
```

### Step 9: Check application logs

```bash
kubectl logs deployment/nginx-app
```

### Step 10: Delete the Deployment and Service

```bash
kubectl delete deployment nginx-app
kubectl delete service nginx-app
```

---

## 4.17 Quick Revision Cheat Sheet

| Requirement | Command |
|---|---|
| Check Pods | `kubectl get pods` |
| Check all Namespaces | `kubectl get pods -A` |
| Check Nodes | `kubectl get nodes` |
| Pod details | `kubectl describe pod NAME` |
| Create Pod | `kubectl run NAME --image=nginx` |
| Create Deployment | `kubectl create deployment NAME --image=nginx` |
| Apply YAML | `kubectl apply -f file.yaml` |
| Delete Pod | `kubectl delete pod NAME` |
| Check logs | `kubectl logs NAME` |
| Previous logs | `kubectl logs NAME --previous` |
| Enter Pod | `kubectl exec -it NAME -- /bin/sh` |
| Scale Deployment | `kubectl scale deployment NAME --replicas=3` |
| Rollback | `kubectl rollout undo deployment/NAME` |
| Check events | `kubectl get events` |
| CPU/Memory usage | `kubectl top pods` |
| Watch Pods | `kubectl get pods -w` |
| Check YAML | `kubectl get pod NAME -o yaml` |
| Check current context | `kubectl config current-context` |

---

## 4.18 What You Should Remember

1. kubectl is the primary command-line tool for Kubernetes.
2. Kubernetes API Server handles kubectl requests.
3. `get` checks resources.
4. `describe` helps troubleshoot resources.
5. `apply` manages resources using YAML.
6. `logs` helps investigate application errors.
7. `exec` lets you execute commands inside containers.
8. `scale` changes the number of replicas.
9. `rollout undo` rolls back Deployment updates.
10. `-n` specifies a Namespace.
11. `-A` checks all Namespaces.
12. `-o yaml` displays YAML configuration.

---

**Previous:** [← Module 03](./03-setup-installation.md) | **Next:** [Module 05 →](./05-pods.md)

