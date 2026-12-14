# Module 03: Setting Up and Installing Kubernetes

## 1. Introduction

Before working with Kubernetes, we need a Kubernetes cluster.

A Kubernetes cluster can be created in three main ways:

1. Local Kubernetes – Run Kubernetes on your laptop.
2. Self-managed Kubernetes – Install Kubernetes manually on servers using kubeadm.
3. Managed Kubernetes – Use cloud services such as AWS EKS, Azure AKS, or Google GKE.

Let's understand each method.

---

# 2. Local Kubernetes Setup

Local Kubernetes is useful for learning, practicing commands, and testing applications.

There are three popular tools:

| Tool | Description |
|---|---|
| Minikube | Runs a local Kubernetes cluster |
| Kind | Runs Kubernetes nodes as Docker containers |
| K3d | Runs lightweight K3s Kubernetes clusters inside Docker |

## 2.1 Minikube

### What is Minikube?

Minikube is a tool that creates and runs a Kubernetes cluster locally on your computer.

It is commonly used by beginners to learn Kubernetes.

### Why do we need Minikube?

Imagine you want to practice Kubernetes but don't have an AWS account or production servers.

You can install Minikube and create a local Kubernetes cluster.

You can practice:
- Creating Pods.
- Creating Deployments.
- Exposing Services.
- Working with ConfigMaps and Secrets.
- Scaling applications.
- Troubleshooting Kubernetes resources.

### Minikube Architecture

```text
       Your Laptop
           |
           v
        Minikube
           |
           v
    Kubernetes Cluster
           |
    +------+------+
    |             |
    v             v
Control Plane   Worker Node
    |             |
    +------ +-----+
           |
           v
       Kubernetes
        Resources
           |
    +------+------+ 
    |      |      |
    v      v      v
   Pod    Pod    Service
```

A basic Minikube cluster normally runs as a single-node cluster, where the same machine performs Control Plane and Worker Node roles.

### Install Minikube on Linux

Step 1: Download Minikube.

```bash
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
```

Step 2: Install Minikube.

```bash
sudo install minikube-linux-amd64 /usr/local/bin/minikube
```

Step 3: Verify installation.

```bash
minikube version
```

### Install Minikube on Other Operating Systems

Windows PowerShell:

```powershell
choco install minikube
```

macOS:

```bash
brew install minikube
```

### Start Minikube Cluster

The original example uses:

```bash
minikube start --driver=docker --cpus=2 --memory=4096
```

Understanding the command:

| Option | Meaning |
|---|---|
| minikube start | Starts a Kubernetes cluster |
| --driver=docker | Uses Docker as the driver |
| --cpus=2 | Allocates two CPUs |
| --memory=4096 | Allocates 4096 MB RAM |

**Important for a 4 GB RAM laptop:**

Do not allocate all 4 GB to Minikube. Your Linux operating system also needs memory.

A lighter starting configuration is:

```bash
minikube start --driver=docker --cpus=2 --memory=1800
```

This may still be slow depending on your CPU and other running applications.

You need Docker installed and running before using the Docker driver.

Check Docker:

```bash
docker --version
```

Check whether Docker is running:

```bash
sudo systemctl status docker
```

### Useful Minikube Commands

Check cluster status:

```bash
minikube status
```

Open Kubernetes Dashboard:

```bash
minikube dashboard
```

Access an application Service:

```bash
minikube service <service-name>
```

Connect to the Minikube Node:

```bash
minikube ssh
```

List available add-ons:

```bash
minikube addons list
```

Enable Metrics Server:

```bash
minikube addons enable metrics-server
```

Stop the cluster:

```bash
minikube stop
```

Delete the cluster:

```bash
minikube delete
```

### Important Difference

| Command | What it does |
|---|---|
| minikube stop | Stops the cluster but preserves it |
| minikube start | Starts the existing cluster |
| minikube delete | Deletes the cluster |
| minikube status | Checks cluster status |

---

## 2.2 Kind (Kubernetes in Docker)

### What is Kind?

Kind stands for Kubernetes in Docker.

It is a tool used to create Kubernetes clusters using Docker containers as Kubernetes Nodes.

In simple words, instead of creating separate physical or virtual machines, Kind runs Kubernetes Nodes inside Docker containers.

### Why do we use Kind?

- Local Kubernetes testing.
- Kubernetes development.
- Testing multi-node clusters.
- CI/CD pipeline testing.
- Learning Kubernetes architecture.

### Install Kind

Kind requires Docker and Go is one installation option.

Install using Go:

```bash
go install sigs.k8s.io/kind@latest
```

Alternatively, on macOS:

```bash
brew install kind
```

Check installation:

```bash
kind version
```

### Create a Kubernetes Cluster

```bash
kind create cluster --name my-cluster
```

Here:

- kind create cluster = Creates a Kubernetes cluster.
- --name = Specifies the cluster name.
- my-cluster = Name of your cluster.

### Create a Multi-Node Cluster

One advantage of Kind is that we can create multiple Kubernetes Nodes.

Create a configuration file:

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4

nodes:
  - role: control-plane

  - role: worker

  - role: worker
```

Save it as:

`kind-config.yaml`

Create the cluster:

```bash
kind create cluster --name my-cluster --config kind-config.yaml
```

This creates:

- One Control Plane Node.
- Two Worker Nodes.

Check Nodes:

```bash
kubectl get nodes
```

### Delete Kind Cluster

```bash
kind delete cluster --name my-cluster
```

### Kind vs Minikube

| Feature | Minikube | Kind |
|---|---|---|
| Main purpose | Local Kubernetes learning | Kubernetes development and testing |
| Driver | Docker and other supported drivers | Docker |
| Multi-node | Supported | Supported |
| Dashboard | Built-in integration | Requires additional setup |
| CI/CD testing | Possible | Commonly used |

---

## 2.3 K3d (K3s in Docker)

### What is K3d?

K3d is a lightweight tool that runs K3s Kubernetes clusters inside Docker containers.

First understand K3s.

**K3s:** A lightweight Kubernetes distribution designed to use fewer resources and simplify Kubernetes installation.

**K3d:** A tool that makes it easy to run K3s clusters using Docker.

### Why do we use K3d?

- Lightweight Kubernetes environments.
- Local development.
- Testing applications.
- Multi-node Kubernetes practice.
- CI/CD testing.

### Install K3d on Linux

```bash
curl -s https://raw.githubusercontent.com/k3d-io/k3d/main/install.sh | bash
```

Check installation:

```bash
k3d version
```

### Create a K3d Cluster

```bash
k3d cluster create mycluster --agents 2 --port "8080:80@loadbalancer"
```

Understanding the command:

| Option | Meaning |
|---|---|
| cluster create | Creates a cluster |
| mycluster | Cluster name |
| --agents 2 | Creates two agent Nodes |
| --port | Maps a host port to a cluster port |
| 8080:80@loadbalancer | Maps host port 8080 to load balancer port 80 |

### Delete Cluster

```bash
k3d cluster delete mycluster
```

---

# 3. Which Local Kubernetes Tool Should You Choose?

| Tool | Best For |
|---|---|
| Minikube | Beginners learning Kubernetes |
| Kind | Multi-node testing and CI/CD |
| K3d | Lightweight Kubernetes practice |

For your learning journey, start with Minikube.

You can explore Kind and K3d later.

---

# 4. Production Kubernetes Setup Using kubeadm

## 4.1 What is kubeadm?

kubeadm is an official Kubernetes tool used to bootstrap Kubernetes clusters.

In simple words, kubeadm helps us install and configure Kubernetes components on servers.

It is commonly used to create self-managed Kubernetes clusters.

### Why do we need kubeadm?

Imagine your company has three Ubuntu servers.

You want to create a Kubernetes cluster using those servers.

You can use kubeadm to:

- Initialize the Control Plane.
- Configure Kubernetes components.
- Join Worker Nodes.
- Bootstrap the cluster.

### Example Architecture

```text
              Kubernetes Cluster
                      |
              Control Plane Node
                      |
             +--------+--------+
             |                 |
             v                 v
        Worker Node 1     Worker Node 2
             |                 |
             v                 v
          Pods               Pods
```

## 4.2 Prerequisites

Before installing Kubernetes using kubeadm, prepare all servers.

You need:

1. Linux servers.
2. Administrative permissions (sudo).
3. Network connectivity between Nodes.
4. A compatible Container Runtime.
5. Required network ports open.
6. A CNI networking plugin.

For learning, you can use Ubuntu servers.

For production, follow the supported Kubernetes installation requirements for your selected version.

---

## 4.3 Step 1: Disable Swap

### What is Swap?

Swap is disk space used by Linux as additional memory when RAM is insufficient.

Kubernetes kubelet traditionally expects swap to be disabled unless swap support is explicitly configured.

The notes use the standard disabled-swap setup.

Run:

```bash
sudo swapoff -a
```

This disables swap immediately.

To disable swap permanently:

```bash
sudo sed -i '/ swap / s/^/#/' /etc/fstab
```

### Why do we disable swap?

The traditional kubeadm installation configuration expects swap to be disabled so that kubelet can manage Node memory predictably.

Note: Newer Kubernetes versions support configured swap usage in certain modes. Follow the requirements of your Kubernetes version.

---

## 4.4 Step 2: Load Kernel Modules

### What is a Kernel?

The Linux Kernel is the core of the operating system.

It manages:
- CPU.
- Memory.
- Processes.
- Hardware.
- Networking.

Kubernetes networking requires certain Linux kernel features.

Run:

```bash
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF
```

Load the modules:

```bash
sudo modprobe overlay
sudo modprobe br_netfilter
```

### Understanding These Modules

**overlay**

Overlay filesystem support is commonly used by container runtimes to manage container filesystem layers.

**br_netfilter**

Allows bridged network traffic to pass through Linux netfilter rules.

These modules help configure networking for Kubernetes.

---

## 4.5 Step 3: Configure Sysctl Parameters

### What is sysctl?

sysctl is a Linux utility used to view and modify kernel parameters.

Kubernetes needs certain networking settings.

Run:

```bash
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward = 1
EOF
```

Apply the configuration:

```bash
sudo sysctl --system
```

### Understanding Parameters

| Parameter | Purpose |
|---|---|
| net.bridge.bridge-nf-call-iptables | Allows bridged IPv4 traffic to be processed by iptables |
| net.bridge.bridge-nf-call-ip6tables | Allows bridged IPv6 traffic to be processed by ip6tables |
| net.ipv4.ip_forward | Enables IPv4 packet forwarding |

### What is IP Forwarding?

IP forwarding allows a Linux machine to forward network packets between different network interfaces.

It is important for routing traffic between Kubernetes Pods and networks.

---

## 4.6 Step 4: Install Containerd

### What is containerd?

containerd is a Container Runtime used to manage container lifecycle operations.

Kubernetes kubelet communicates with containerd through CRI.

Install containerd:

```bash
sudo apt-get update
sudo apt-get install -y containerd
```

Create the configuration directory:

```bash
sudo mkdir -p /etc/containerd
```

Generate the default configuration:

```bash
containerd config default | sudo tee /etc/containerd/config.toml
```

### Configure SystemdCgroup

Open the configuration:

```bash
sudo nano /etc/containerd/config.toml
```

Find:

```toml
SystemdCgroup = false
```

Change it to:

```toml
SystemdCgroup = true
```

Save the file.

### What is SystemdCgroup?

A cgroup (Control Group) is a Linux feature used to manage and limit resources such as:

- CPU.
- Memory.
- Processes.

SystemdCgroup tells containerd to use systemd as its cgroup manager.

This helps keep the cgroup configuration consistent with kubelet.

Restart containerd:

```bash
sudo systemctl restart containerd
```

Enable containerd at startup:

```bash
sudo systemctl enable containerd
```

Check status:

```bash
sudo systemctl status containerd
```

---

## 4.7 Step 5: Install kubeadm, kubelet and kubectl

These are three important Kubernetes tools.

### kubeadm

Used to initialize and bootstrap Kubernetes clusters.

### kubelet

An agent that runs on every Worker Node and manages assigned Pods.

### kubectl

A command-line tool used to communicate with the Kubernetes API Server.

### Install Required Packages

```bash
sudo apt-get install -y apt-transport-https ca-certificates curl
```

Create the keyring directory:

```bash
sudo mkdir -p /etc/apt/keyrings
```

Download the Kubernetes repository signing key.

The original notes use Kubernetes v1.30:

```bash
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.30/deb/Release.key | \
sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
```

Add the repository:

```bash
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] \
https://pkgs.k8s.io/core:/stable:/v1.30/deb/ /' | \
sudo tee /etc/apt/sources.list.d/kubernetes.list
```

Update package information:

```bash
sudo apt-get update
```

Install Kubernetes packages:

```bash
sudo apt-get install -y kubelet kubeadm kubectl
```

Prevent automatic package upgrades:

```bash
sudo apt-mark hold kubelet kubeadm kubectl
```

### Why do we use apt-mark hold?

It prevents these packages from being automatically upgraded through normal package management.

This helps avoid accidental version mismatches.

**Version warning:** The v1.30 repository shown above is the version used in the original notes. It is an older version, not a recommendation for a new production installation in 2026. Select a currently supported Kubernetes version and use the matching repository. Keep kubeadm, kubelet, and kubectl versions compatible.

---

# 5. Initialize the Kubernetes Control Plane

After preparing all servers, initialize the Control Plane.

This step is performed only on the Control Plane Node.

## 5.1 Initialize Cluster

```bash
sudo kubeadm init \
  --pod-network-cidr=192.168.0.0/16 \
  --apiserver-advertise-address=<MASTER_IP>
```

### Understanding the Command

| Parameter | Meaning |
|---|---|
| kubeadm init | Initializes the Control Plane |
| --pod-network-cidr | Defines the Pod network address range |
| --apiserver-advertise-address | IP address advertised by the API Server |

Replace `<MASTER_IP>` with the actual private IP address of your Control Plane server.

Example:

```bash
sudo kubeadm init \
  --pod-network-cidr=192.168.0.0/16 \
  --apiserver-advertise-address=192.168.1.100
```

The example IP is illustrative. Use your actual server IP.

### What happens after kubeadm init?

kubeadm:
1. Performs system checks.
2. Generates Kubernetes certificates.
3. Configures the Control Plane.
4. Starts Control Plane components.
5. Creates the initial cluster configuration.
6. Generates a command for joining Worker Nodes.

**Important:** The Pod network CIDR must match the selected CNI plugin configuration.

---

## 5.2 Configure kubectl

After initializing the Control Plane, configure kubectl.

Create the Kubernetes configuration directory:

```bash
mkdir -p $HOME/.kube
```

Copy the admin configuration:

```bash
sudo cp /etc/kubernetes/admin.conf $HOME/.kube/config
```

Set correct ownership:

```bash
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

### What is ~/.kube/config?

It is the default configuration file used by kubectl.

It contains:
- Cluster information.
- API Server address.
- Authentication information.
- User details.
- Context information.

Without the correct kubeconfig, kubectl may not know which cluster to communicate with or how to authenticate.

---

## 5.3 Install CNI Plugin (Calico)

### What is Calico?

Calico is a Kubernetes networking plugin.

It provides Pod networking and can also enforce network policies.

After creating a Kubernetes cluster, you need a compatible networking plugin so that Pods can communicate.

Install Calico using the example from the original notes:

```bash
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.27.0/manifests/calico.yaml
```

### What does kubectl apply do?

It applies Kubernetes resource configuration from a YAML file.

### Verify Calico

```bash
kubectl get pods -n kube-system
```

Check Nodes:

```bash
kubectl get nodes
```

Wait until the Node becomes Ready.

**Version note:** Calico v3.27.0 is the version in the original notes. For a new cluster, select a currently supported Calico version compatible with your Kubernetes version.

---

# 6. Join Worker Nodes

After initializing the Control Plane, we need to connect Worker Nodes to the cluster.

### What is kubeadm join?

`kubeadm join` is used to add a Node to an existing Kubernetes cluster.

Run the following command on each Worker Node:

```bash
sudo kubeadm join <MASTER_IP>:6443 \
  --token <token> \
  --discovery-token-ca-cert-hash sha256:<hash>
```

### Understanding the Command

| Parameter | Meaning |
|---|---|
| kubeadm join | Joins a Node to the cluster |
| MASTER_IP | Control Plane IP address |
| 6443 | Kubernetes API Server port |
| --token | Authentication token |
| --discovery-token-ca-cert-hash | Validates the Control Plane CA certificate |

The actual join command is displayed after running `kubeadm init`.

### What if the Token Expires?

Generate a new join command on the Control Plane:

```bash
sudo kubeadm token create --print-join-command
```

This generates a new command that you can execute on the Worker Node.

### Verify Worker Nodes

On the Control Plane:

```bash
kubectl get nodes
```

Expected output will look similar to:

```text
NAME       STATUS   ROLES           AGE   VERSION
master     Ready    control-plane   10m   v1.x.x
worker1    Ready    <none>          5m    v1.x.x
worker2    Ready    <none>          5m    v1.x.x
```

The actual names and versions depend on your cluster.

---

# 7. Verify Kubernetes Cluster

After joining Worker Nodes, verify the cluster.

### Check Nodes

```bash
kubectl get nodes
```

### Check All Pods

```bash
kubectl get pods -A
```

Here:

- get pods = Lists Pods.
- -A = Shows Pods across all namespaces.

### Check Cluster Information

```bash
kubectl cluster-info
```

### Check System Components

```bash
kubectl get pods -n kube-system
```

If the cluster is configured correctly, the required components should become healthy.

---

# 8. Cloud Managed Kubernetes Services

Instead of manually installing Kubernetes, cloud providers offer managed Kubernetes services.

The three popular services are:

| Cloud Provider | Managed Kubernetes |
|---|---|
| AWS | EKS |
| Microsoft Azure | AKS |
| Google Cloud | GKE |

### What is Managed Kubernetes?

A managed Kubernetes service allows a cloud provider to manage important parts of the Kubernetes infrastructure.

For example, AWS EKS manages the Kubernetes Control Plane.

You still need to manage your application workloads and other responsibilities according to the service configuration.

---

## 8.1 AWS EKS

### What is EKS?

EKS stands for Elastic Kubernetes Service.

It is AWS's managed Kubernetes service.

AWS manages the Kubernetes Control Plane, while you deploy and manage your applications on the cluster.

Worker workloads can run on:
- Amazon EC2.
- AWS Fargate.

### Create EKS Cluster Using eksctl

First, install and configure:
- AWS CLI.
- eksctl.
- kubectl.

Check AWS credentials:

```bash
aws sts get-caller-identity
```

Create a cluster:

```bash
eksctl create cluster \
  --name my-cluster \
  --region us-east-1 \
  --nodegroup-name workers \
  --node-type t3.medium \
  --nodes 3
```

### Understanding the Command

| Parameter | Meaning |
|---|---|
| eksctl create cluster | Creates an EKS cluster |
| --name | Cluster name |
| --region | AWS region |
| --nodegroup-name | Worker Node Group name |
| --node-type | EC2 instance type |
| --nodes | Number of Worker Nodes |

### Configure kubectl

```bash
aws eks update-kubeconfig --name my-cluster --region us-east-1
```

This command updates your kubeconfig so kubectl can communicate with the EKS cluster.

Verify:

```bash
kubectl get nodes
```

**Important:** Creating EKS infrastructure can generate AWS charges. Always check pricing and delete practice clusters when finished.

---

## 8.2 Google GKE

### What is GKE?

GKE stands for Google Kubernetes Engine.

It is Google's managed Kubernetes service.

### Create GKE Cluster

First, install and configure Google Cloud CLI.

Example command:

```bash
gcloud container clusters create my-cluster \
  --zone us-central1-a \
  --num-nodes 3 \
  --machine-type e2-medium
```

### Understanding the Command

| Parameter | Meaning |
|---|---|
| clusters create | Creates a Kubernetes cluster |
| --zone | Google Cloud zone |
| --num-nodes | Number of Nodes |
| --machine-type | Virtual machine type |

### Configure kubectl

```bash
gcloud container clusters get-credentials my-cluster \
  --zone us-central1-a
```

Verify:

```bash
kubectl get nodes
```

---

## 8.3 Azure AKS

### What is AKS?

AKS stands for Azure Kubernetes Service.

It is Microsoft's managed Kubernetes service.

Azure manages the Kubernetes Control Plane.

### Create AKS Cluster

First, install and configure Azure CLI.

Login:

```bash
az login
```

Create a Resource Group:

```bash
az group create \
  --name myRG \
  --location eastus
```

Create an AKS cluster:

```bash
az aks create \
  --resource-group myRG \
  --name myAKSCluster \
  --node-count 3 \
  --node-vm-size Standard_DS2_v2 \
  --generate-ssh-keys
```

### Understanding the Command

| Parameter | Meaning |
|---|---|
| az aks create | Creates an AKS cluster |
| --resource-group | Resource Group |
| --name | Cluster name |
| --node-count | Number of Worker Nodes |
| --node-vm-size | Azure VM size |
| --generate-ssh-keys | Generates SSH keys if required |

### Configure kubectl

```bash
az aks get-credentials \
  --resource-group myRG \
  --name myAKSCluster
```

Verify:

```bash
kubectl get nodes
```

---

# 9. kubectl Installation

### What is kubectl?

kubectl is the Kubernetes command-line tool.

It allows administrators and developers to interact with Kubernetes clusters.

Using kubectl, we can:
- Create Pods.
- Deploy applications.
- Delete resources.
- Check logs.
- Troubleshoot issues.
- Scale applications.
- Manage cluster resources.

### Install kubectl on Linux

Download the latest stable client binary:

```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
```

Install:

```bash
sudo install kubectl /usr/local/bin/kubectl
```

Verify:

```bash
kubectl version --client
```

### Install on macOS

```bash
brew install kubectl
```

### Install on Windows

```powershell
choco install kubernetes-cli
```

**Important:** kubectl should be compatible with the Kubernetes cluster version. Check the supported version-skew policy when choosing a client version.

---

# 10. kubeconfig File

### What is kubeconfig?

kubeconfig is a configuration file that tells kubectl how to connect to a Kubernetes cluster.

Default location:

```text
~/.kube/config
```

### What Does kubeconfig Contain?

1. Cluster details.
2. API Server address.
3. Authentication details.
4. User information.
5. Context information.

### Example kubeconfig

```yaml
apiVersion: v1
kind: Config

clusters:
  - cluster:
      server: https://192.168.1.100:6443
      certificate-authority-data: <base64-ca-cert>
    name: my-cluster

contexts:
  - context:
      cluster: my-cluster
      user: admin
      namespace: default
    name: my-context

current-context: my-context

users:
  - name: admin
    user:
      client-certificate-data: <base64-cert>
      client-key-data: <base64-key>
```

This is an illustrative configuration. The IP address and certificate data must match your actual cluster.

### Understanding Important Fields

| Field | Meaning |
|---|---|
| clusters | Defines Kubernetes clusters |
| contexts | Connects a cluster, user, and optional namespace |
| users | Defines authentication information |
| current-context | Specifies the currently selected context |
| server | API Server address |

### What is Context?

A context is a combination of:
- Cluster.
- User.
- Namespace (optional).

Suppose you work with three Kubernetes clusters:

- Development.
- Testing.
- Production.

You can configure different contexts and switch between them using kubectl.

---

# 11. kubectl Context Management

### List Available Contexts

```bash
kubectl config get-contexts
```

### Switch Context

```bash
kubectl config use-context my-context
```

### Change Current Namespace

```bash
kubectl config set-context --current --namespace=dev
```

### View Current Context Configuration

```bash
kubectl config view --minify
```

### Why is Context Important?

Imagine you have two clusters:

```text
Development Cluster
Production Cluster
```

If you accidentally execute a delete command on the Production Cluster, it can cause serious problems.

Always verify the current context before performing important operations.

Check:

```bash
kubectl config current-context
```

---

# 12. Complete Kubernetes Installation Flow

Let's understand the complete workflow for installing Kubernetes using kubeadm.

```text
        Prepare Linux Servers
                |
                v
          Disable Swap
                |
                v
       Configure Kernel Modules
                |
                v
       Configure Sysctl Settings
                |
                v
       Install Containerd
                |
                v
     Install kubeadm, kubelet,
             kubectl
                |
                v
       Initialize Control Plane
                |
                v
        Configure kubeconfig
                |
                v
         Install CNI Plugin
                |
                v
       Join Worker Nodes
                |
                v
        Verify Kubernetes
             Cluster
                |
                v
       Deploy Applications
```

---

# 13. Important Differences

## Minikube vs kubeadm vs EKS

| Feature | Minikube | kubeadm | EKS |
|---|---|---|---|
| Type | Local Kubernetes | Cluster bootstrap tool | Managed Kubernetes |
| Infrastructure | Local machine | Your servers | AWS infrastructure |
| Control Plane management | Local | You manage it | AWS manages it |
| Best for | Learning | Self-managed clusters | Cloud production workloads |
| Cost | No Kubernetes service fee | Infrastructure costs | AWS charges apply |

## kubeadm vs kubectl

| kubeadm | kubectl |
|---|---|
| Bootstraps Kubernetes clusters | Communicates with Kubernetes clusters |
| Initializes Control Plane | Creates and manages resources |
| Joins Worker Nodes | Lists and describes Pods |
| Used during cluster setup | Used during daily operations |

---

# 14. Common Installation Problems

### Problem 1: Minikube Fails to Start

Possible reasons:
- Docker is not running.
- Insufficient RAM.
- Insufficient CPU.
- Incorrect driver configuration.

Check:

```bash
docker ps
minikube status
minikube logs
```

### Problem 2: Node Status is NotReady

Possible reasons:
- CNI plugin is not installed.
- kubelet is not running.
- Container Runtime has problems.
- Networking configuration is incorrect.

Check:

```bash
kubectl get nodes
kubectl describe node <node-name>
sudo systemctl status kubelet
sudo systemctl status containerd
```

### Problem 3: Worker Node Cannot Join

Possible reasons:
- Incorrect join token.
- Expired token.
- Network connectivity problems.
- Port 6443 is blocked.
- Certificate hash is incorrect.

Generate a new join command:

```bash
sudo kubeadm token create --print-join-command
```

### Problem 4: kubectl Cannot Connect to Cluster

Possible reasons:
- Incorrect kubeconfig.
- Wrong current context.
- API Server is unavailable.
- Network connectivity problems.

Check:

```bash
kubectl config get-contexts
kubectl config current-context
kubectl cluster-info
```

---

# 15. Important Commands for Revision

```bash
# Minikube
minikube start
minikube status
minikube stop
minikube delete

# Kind
kind create cluster
kind get clusters
kind delete cluster

# K3d
k3d cluster create mycluster
k3d cluster list
k3d cluster delete mycluster

# Kubernetes
kubectl get nodes
kubectl get pods -A
kubectl cluster-info
kubectl version --client

# kubeadm
sudo kubeadm init
sudo kubeadm token create --print-join-command
sudo kubeadm join <MASTER_IP>:6443 --token <token> --discovery-token-ca-cert-hash sha256:<hash>

# Containerd
sudo systemctl status containerd
sudo systemctl restart containerd

# kubelet
sudo systemctl status kubelet
sudo systemctl restart kubelet

# kubeconfig
kubectl config get-contexts
kubectl config current-context
kubectl config use-context <context-name>
```

---

# 16. Interview Questions and Answers

### Q1. What is Minikube?

Minikube is a tool used to create and run a local Kubernetes cluster for learning, development, and testing.

### Q2. What is kubeadm?

kubeadm is a Kubernetes tool used to initialize and bootstrap Kubernetes clusters.

### Q3. What is the difference between kubeadm and kubectl?

kubeadm is used to initialize and configure Kubernetes clusters, while kubectl is used to interact with and manage Kubernetes resources.

### Q4. What is Kind?

Kind stands for Kubernetes in Docker. It creates Kubernetes clusters using Docker containers as Nodes.

### Q5. What is K3d?

K3d is a tool used to run K3s Kubernetes clusters inside Docker containers.

### Q6. Why do we disable swap during Kubernetes installation?

Traditional kubeadm configurations require swap to be disabled so kubelet can manage memory resources predictably. Newer Kubernetes versions also support configured swap modes.

### Q7. What is containerd?

containerd is a container runtime responsible for managing container lifecycle operations.

### Q8. What is CNI?

CNI stands for Container Network Interface. It provides the networking infrastructure required for Kubernetes Pods.

### Q9. What is the purpose of kubeadm init?

It initializes the Kubernetes Control Plane and creates the initial cluster configuration.

### Q10. What is the purpose of kubeadm join?

It connects a new Worker Node or an additional Control Plane Node to an existing cluster.

### Q11. What is kubeconfig?

kubeconfig is a configuration file that contains the cluster, user, authentication, and context information required by kubectl.

### Q12. What is the difference between EKS, AKS, and GKE?

EKS is AWS's managed Kubernetes service, AKS is Azure's managed Kubernetes service, and GKE is Google Cloud's managed Kubernetes service.

### Q13. What is a Kubernetes context?

A context combines a cluster, user, and optionally a namespace. It tells kubectl which cluster and identity to use.

### Q14. Why do we need a CNI plugin after initializing a cluster?

A CNI plugin provides Pod networking. Without a properly configured networking plugin, Nodes and Pods may not become fully operational.

### Q15. What happens after kubeadm init?

The Control Plane is initialized, certificates and configuration are created, and kubeadm provides instructions to configure kubectl and join additional Nodes.

---

# 17. Practical Tasks

Try these tasks to understand Kubernetes installation practically.

## Task 1: Install Minikube

- Install Docker.
- Install Minikube.
- Start a local cluster.
- Check cluster status.

## Task 2: Verify Kubernetes

Run:

```bash
kubectl cluster-info
kubectl get nodes
kubectl get pods -A
```

Understand the output of each command.

## Task 3: Explore Minikube

Run:

```bash
minikube dashboard
minikube addons list
minikube status
```

## Task 4: Practice Context Management

Run:

```bash
kubectl config get-contexts
kubectl config current-context
kubectl config view --minify
```

## Task 5: Understand kubeadm

Learn the complete process of:

- Preparing Linux servers.
- Installing containerd.
- Installing Kubernetes packages.
- Initializing the Control Plane.
- Installing CNI.
- Joining Worker Nodes.

You can practice kubeadm later using multiple cloud VMs.

---

# 18. Final Revision

Remember these important points:

1. Minikube is useful for local Kubernetes learning.
2. Kind runs Kubernetes Nodes inside Docker containers.
3. K3d runs K3s clusters inside Docker.
4. kubeadm bootstraps self-managed Kubernetes clusters.
5. kubelet manages Pods on Worker Nodes.
6. kubectl communicates with Kubernetes clusters.
7. containerd runs containers.
8. CNI provides Pod networking.
9. EKS, AKS, and GKE are managed Kubernetes services.
10. kubeconfig stores cluster connection and authentication configuration.
11. Contexts help manage multiple Kubernetes clusters.
12. Always verify the current context before executing production commands.

**Previous:** Module 02 – Kubernetes Architecture

**Next:** Module 04 – kubectl Commands and Practical Usage
