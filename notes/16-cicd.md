
# Module 16: CI/CD with Kubernetes

> **Level:** Advanced  
> **Objective:** Understand how to automate application builds, testing, Docker image creation, image publishing, and Kubernetes deployments using Jenkins, GitHub Actions, and ArgoCD.

---

# 16.1 What Is CI/CD?

CI/CD stands for:

- CI = Continuous Integration
- CD = Continuous Delivery or Continuous Deployment

It is a process that automates application building, testing, and deployment.

Imagine you are working on a Java Spring Boot application.

Whenever you push new code to GitHub, you want the following tasks to happen automatically:

1. Download the latest source code.
2. Build the application.
3. Run tests.
4. Create a Docker image.
5. Push the image to a container registry.
6. Deploy the application to Kubernetes.
7. Verify that the deployment is successful.

This complete automated process is called a CI/CD pipeline.

## Basic CI/CD Workflow

```text
Developer
    |
    v
Write Application Code
    |
    v
Push Code to GitHub
    |
    v
CI Pipeline Starts
    |
    v
Build Application
    |
    v
Run Tests
    |
    v
Build Docker Image
    |
    v
Push Image to Registry
    |
    v
Deploy to Kubernetes
    |
    v
Application Running
```

## What Is Continuous Integration?

Continuous Integration means developers regularly merge their code into a shared repository.

Whenever new code is pushed, an automated pipeline can:

- Compile the application.
- Run unit tests.
- Check code quality.
- Identify errors early.

Example:

You and another developer are working on the same project.

Both developers push their code to GitHub.

The CI pipeline checks whether the latest code builds successfully and passes the tests.

## What Is Continuous Delivery?

Continuous Delivery means the application is automatically built, tested, and prepared for deployment.

The production deployment may require manual approval.

## What Is Continuous Deployment?

Continuous Deployment means every change that successfully passes the required pipeline checks can be deployed automatically to production.

**Remember:**

| Term | Meaning |
|---|---|
| CI | Automatically build and test code |
| Continuous Delivery | Prepare changes for deployment, often with manual production approval |
| Continuous Deployment | Automatically deploy successful changes to production |

---

# 16.2 Push-Based vs Pull-Based Deployment

There are two common ways to deploy applications to Kubernetes.

## 1. Push-Based Deployment

In push-based deployment, the CI/CD tool directly communicates with the Kubernetes cluster and deploys the application.

Examples:

- Jenkins
- GitHub Actions
- GitLab CI

### Architecture

```text
Developer
    |
    v
GitHub
    |
    v
Jenkins / GitHub Actions
    |
    v
Build and Test
    |
    v
Docker Image
    |
    v
Container Registry
    |
    v
kubectl
    |
    v
Kubernetes Cluster
```

Here, Jenkins or GitHub Actions needs permission to access the Kubernetes cluster.

## 2. Pull-Based Deployment (GitOps)

In pull-based deployment, an agent running inside or connected to the Kubernetes cluster continuously checks Git for the desired configuration.

Examples:

- ArgoCD
- Flux

### Architecture

```text
Developer
    |
    v
GitHub Application Repository
    |
    v
CI Pipeline
    |
    v
Build and Push Docker Image
    |
    v
Update Kubernetes Manifest in Git
    |
    v
GitOps Repository
    |
    v
ArgoCD Detects Changes
    |
    v
ArgoCD Syncs Cluster
    |
    v
Kubernetes Cluster
```

ArgoCD compares the desired configuration in Git with the actual state of Kubernetes.

If there is a difference, it can synchronize the cluster.

## Push vs Pull

| Feature | Push-Based | Pull-Based |
|---|---|---|
| Deployment | CI pushes changes | Cluster-side agent pulls desired state |
| Tools | Jenkins, GitHub Actions | ArgoCD, Flux |
| Cluster credentials | Usually available to CI | Usually kept within the cluster-side GitOps system |
| Configuration source | Pipeline commands or manifests | Git repository |
| Drift correction | Requires additional automation | Supported through reconciliation |
| Common approach | Traditional CI/CD | GitOps |

**Important:** GitOps does not replace CI. CI still builds and tests the application. GitOps handles deployment and reconciliation.

---

# 16.3 Docker Image Best Practices

Before deploying an application to Kubernetes, we need a Docker image.

A Docker image contains:

- Application code
- Runtime
- Dependencies
- Required configuration and files

Kubernetes runs containers created from these images.

## What Is a Multi-Stage Docker Build?

A multi-stage build uses multiple `FROM` instructions.

The first stage builds the application.

The second stage contains only what is required to run it.

This helps reduce the final image size.

### Example Dockerfile for Node.js

```dockerfile
# Stage 1: Build application
FROM node:20-alpine AS builder

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

RUN npm run build


# Stage 2: Run application
FROM node:20-alpine

WORKDIR /app

ENV NODE_ENV=production

RUN addgroup -S appgroup && \
    adduser -S appuser -G appgroup

COPY --from=builder --chown=appuser:appgroup \
    /app/dist ./dist

COPY --from=builder --chown=appuser:appgroup \
    /app/node_modules ./node_modules

USER appuser

EXPOSE 3000

CMD ["node", "dist/index.js"]
```

**Note:** This example assumes the application produces `dist/index.js` and needs the copied dependencies at runtime. Adapt it to your application's actual build output.

## Why Use Multi-Stage Builds?

Without multi-stage builds, the final image may contain:

- Build tools
- Development dependencies
- Temporary files
- Source files not needed at runtime

With multi-stage builds, we can keep the runtime image smaller.

## Important Docker Image Best Practices

### 1. Use Specific Image Tags

Avoid:

```dockerfile
FROM node:latest
```

Prefer:

```dockerfile
FROM node:20-alpine
```

For stronger reproducibility, pin the exact image digest.

### 2. Run Containers as Non-Root

Avoid running applications as root.

Use:

```dockerfile
USER appuser
```

This reduces the impact of a container compromise.

### 3. Scan Images for Vulnerabilities

Common tools:

- Trivy
- Snyk
- Docker Scout

Example Trivy command:

```bash
trivy image nginx:latest
```

### 4. Use .dockerignore

Create a `.dockerignore` file.

```text
node_modules
.git
.env
*.log
coverage
```

This prevents unnecessary files from entering the Docker build context.

Never include passwords, tokens, or private keys in Docker images.

### 5. Use Image Tags Properly

Avoid using only:

```text
my-app:latest
```

Prefer unique tags:

```text
my-app:v1.0.0
my-app:v1.0.1
my-app:build-105
my-app:a1b2c3d
```

A Git commit SHA is useful because it identifies the exact source-code version.

### 6. Understand imagePullPolicy

Kubernetes supports three common values:

| Value | Meaning |
|---|---|
| Always | Always check the registry for the image |
| IfNotPresent | Pull only if the image is not already present locally |
| Never | Never pull; use a locally available image |

For immutable, unique image tags, `IfNotPresent` is commonly suitable.

For mutable tags such as `latest`, `Always` is generally safer, but unique tags or digests are better deployment practices.

---

# 16.4 GitHub Actions CI/CD Pipeline

## What Is GitHub Actions?

GitHub Actions is an automation platform provided by GitHub.

It allows you to automate tasks such as:

- Building applications.
- Running tests.
- Creating Docker images.
- Pushing images to registries.
- Deploying applications.

The workflow configuration is stored inside:

```text
.github/workflows/
```

Example:

```text
my-project/
    |
    +--- src/
    |
    +--- Dockerfile
    |
    +--- .github/
           |
           +--- workflows/
                   |
                   +--- deploy.yaml
```

## Important GitHub Actions Terms

| Term | Meaning |
|---|---|
| Workflow | Complete automation process |
| Event | Something that triggers the workflow |
| Job | Collection of steps running on a runner |
| Step | Individual task inside a job |
| Runner | Machine that executes the job |
| Action | Reusable automation component |
| Secret | Secure value used by a workflow |

## GitHub Actions Example: Build and Push Docker Image

Create:

`.github/workflows/build.yaml`

```yaml
name: Build and Push Docker Image

on:
  push:
    branches:
      - main

permissions:
  contents: read
  packages: write

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Login to GHCR
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Build and Push Image
        uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: |
            ghcr.io/${{ github.repository }}:${{ github.sha }}
```

### Understand the Workflow

**Step 1: Trigger**

```yaml
on:
  push:
    branches:
      - main
```

Whenever code is pushed to the `main` branch, the workflow starts.

**Step 2: Runner**

```yaml
runs-on: ubuntu-latest
```

GitHub provides an Ubuntu runner to execute the workflow.

**Step 3: Checkout**

```yaml
uses: actions/checkout@v4
```

Downloads your GitHub repository onto the runner.

**Step 4: Login**

```yaml
uses: docker/login-action@v3
```

Authenticates with GitHub Container Registry.

**Step 5: Build and Push**

```yaml
uses: docker/build-push-action@v6
```

Builds the Docker image and pushes it to GHCR.

The image tag uses:

```yaml
${{ github.sha }}
```

This is the commit SHA that triggered the workflow.

The resulting image looks like:

```text
ghcr.io/username/repository:commit-sha
```

## Important: Build and Deploy Are Separate

The above workflow only builds and pushes the image.

It does not deploy the image to Kubernetes.

You can deploy it using a push-based deployment workflow or update a GitOps repository so ArgoCD can deploy it.

For production, prefer separate build, test, security scan, and deployment stages.

---

# 16.5 Jenkins CI/CD Pipeline

## What Is Jenkins?

Jenkins is an open-source automation server.

It is widely used to create CI/CD pipelines.

Jenkins can automate:

- Application builds
- Unit testing
- Docker image creation
- Image scanning
- Registry authentication
- Kubernetes deployments

## Jenkins Architecture

```text
Developer
    |
    v
GitHub Repository
    |
    v
Jenkins
    |
    v
Jenkins Pipeline
    |
    +--- Build Application
    |
    +--- Run Tests
    |
    +--- Build Docker Image
    |
    +--- Scan Image
    |
    +--- Push Image
    |
    +--- Deploy Application
    |
    v
Kubernetes Cluster
```

## Important Jenkins Terms

| Term | Meaning |
|---|---|
| Jenkins Controller | Manages jobs and schedules work |
| Jenkins Agent | Executes pipeline tasks |
| Pipeline | Automated sequence of stages |
| Stage | Logical section of the pipeline |
| Step | Individual command or action |
| Jenkinsfile | File containing pipeline configuration |
| Credentials | Securely stored passwords, tokens, and keys |

## What Is Jenkinsfile?

Jenkinsfile is a text file that defines the Jenkins pipeline.

It is usually stored in the root of the Git repository.

Example:

```text
my-project/
    |
    +--- src/
    |
    +--- Dockerfile
    |
    +--- Jenkinsfile
```

## Jenkins Pipeline Example

This example assumes:

- Docker is available on the Jenkins agent.
- The application has an `npm test` command.
- Jenkins has the required Docker and Kubernetes credentials.
- The Kubernetes Deployment and container are named `my-app` and `app`.

```groovy
pipeline {

    agent any

    environment {
        REGISTRY = 'docker.io'
        IMAGE = 'your-dockerhub-username/my-app'
        TAG = "${BUILD_NUMBER}"
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/your-user/my-project.git'
            }
        }

        stage('Test') {
            steps {
                sh 'npm ci'
                sh 'npm test'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh "docker build -t ${IMAGE}:${TAG} ."
            }
        }

        stage('Scan Image') {
            steps {
                sh "trivy image ${IMAGE}:${TAG}"
            }
        }

        stage('Push Image') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'docker-creds',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    sh '''
                        echo "$DOCKER_PASS" |
                        docker login docker.io \
                            -u "$DOCKER_USER" \
                            --password-stdin
                    '''

                    sh "docker push ${IMAGE}:${TAG}"
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                withKubeConfig([
                    credentialsId: 'kubeconfig'
                ]) {
                    sh """
                        kubectl set image deployment/my-app \
                            app=${IMAGE}:${TAG} \
                            -n production

                        kubectl rollout status deployment/my-app \
                            -n production \
                            --timeout=300s
                    """
                }
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check the logs.'
        }
    }
}
```

### Understand the Pipeline Stages

| Stage | Work |
|---|---|
| Checkout | Download source code |
| Test | Run application tests |
| Build Docker Image | Create the image |
| Scan Image | Check image vulnerabilities |
| Push Image | Upload image to registry |
| Deploy | Update Kubernetes Deployment |

### Important Jenkins Plugins

Depending on your pipeline, you may need:

- Pipeline
- Git
- Credentials Binding
- Docker Pipeline
- Kubernetes CLI or Kubernetes plugin
- Configuration File Provider, if used

The `withKubeConfig` step requires a compatible Kubernetes CLI plugin and configured credentials.

**Security note:** Do not put passwords directly in Jenkinsfiles. Use Jenkins Credentials. Also, restrict Kubernetes permissions to the namespace and resources the pipeline needs.

---

# 16.6 GitOps with ArgoCD

## What Is GitOps?

GitOps is a deployment approach where Git stores the desired state of your infrastructure and applications.

Instead of manually changing Kubernetes resources, you update configuration files in Git.

A GitOps tool continuously checks Git and reconciles the Kubernetes cluster with the desired state.

Common GitOps tools:

- ArgoCD
- Flux

## What Is ArgoCD?

ArgoCD is a declarative GitOps continuous delivery tool for Kubernetes.

It continuously compares:

1. Desired state: Configuration stored in Git.
2. Actual state: Resources currently running in Kubernetes.

If they are different, ArgoCD can synchronize the cluster.

### Example

Your Git repository contains:

```yaml
replicas: 3
```

But someone manually changes the Deployment to:

```yaml
replicas: 1
```

ArgoCD detects the difference.

If self-healing is enabled, ArgoCD can restore the desired replica count of 3.

This is called drift correction.

## ArgoCD Architecture

```text
          Developer
              |
              v
         GitHub Repo
              |
              v
      Kubernetes YAML Files
              |
              v
            ArgoCD
              |
              v
       Compare Desired State
          with Actual State
              |
              v
        Synchronize Cluster
              |
              v
       Kubernetes Resources
```

## Install ArgoCD

### Step 1: Create Namespace

```bash
kubectl create namespace argocd
```

### Step 2: Install ArgoCD

```bash
kubectl apply -n argocd -f \
https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

For production, use a tested and pinned ArgoCD release instead of relying on the changing `stable` manifest.

### Step 3: Check Pods

```bash
kubectl get pods -n argocd
```

### Step 4: Get Initial Admin Password

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d

echo
```

### Step 5: Access ArgoCD UI

```bash
kubectl port-forward svc/argocd-server \
  -n argocd 8080:443
```

Open:

```text
https://localhost:8080
```

Login:

```text
Username: admin
Password: Output from previous command
```

Use the initial password only for initial access. Secure the installation and rotate or disable the initial admin account according to your organization's security policy.

## What Is an ArgoCD Application?

An ArgoCD Application is a Kubernetes custom resource that tells ArgoCD:

- Which Git repository to monitor.
- Which branch or revision to use.
- Which folder contains Kubernetes manifests.
- Which cluster to deploy into.
- Which namespace to use.

### Example ArgoCD Application

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application

metadata:
  name: my-app
  namespace: argocd

spec:
  project: default

  source:
    repoURL: https://github.com/myorg/my-app-k8s.git
    targetRevision: main
    path: k8s/overlays/production

  destination:
    server: https://kubernetes.default.svc
    namespace: production

  syncPolicy:
    automated:
      prune: true
      selfHeal: true

    syncOptions:
      - CreateNamespace=true
```

### Understand Important Fields

| Field | Meaning |
|---|---|
| project | ArgoCD project |
| repoURL | Git repository URL |
| targetRevision | Branch, tag, or commit |
| path | Directory containing deployment configuration |
| destination.server | Kubernetes cluster API address |
| destination.namespace | Target namespace |
| prune | Remove resources deleted from Git |
| selfHeal | Correct drift from desired state |
| CreateNamespace | Create target namespace if missing |

### What Is Prune?

Suppose Git contains:

```text
deployment.yaml
service.yaml
configmap.yaml
```

Later, you delete `configmap.yaml` from Git.

If automatic pruning is enabled and the resource is managed by ArgoCD, ArgoCD can delete the corresponding Kubernetes ConfigMap.

### What Is Self-Heal?

Suppose Git says:

```yaml
replicas: 3
```

Someone manually changes the live Deployment to:

```yaml
replicas: 1
```

ArgoCD detects the difference and restores the desired configuration when self-healing is enabled.

### Apply Application

```bash
kubectl apply -f application.yaml
```

Check:

```bash
kubectl get applications -n argocd
```

**Important:** ArgoCD Application resources are managed in the ArgoCD namespace, while application workloads are deployed to the destination namespace.

---

# 16.7 Complete CI/CD + GitOps Workflow

This is a common production-style approach using Jenkins and ArgoCD.

### Step-by-Step Workflow

**Step 1: Developer Pushes Code**

Developer pushes application code to GitHub.

**Step 2: Jenkins Starts**

A webhook or polling configuration triggers Jenkins.

**Step 3: Jenkins Builds Application**

Jenkins downloads the code and builds the application.

**Step 4: Run Tests**

Jenkins runs unit tests and other required checks.

**Step 5: Build Docker Image**

Jenkins creates a Docker image.

**Step 6: Scan Image**

Jenkins scans the image using Trivy or another security tool.

**Step 7: Push Image**

Jenkins pushes the image to a registry such as:

- Docker Hub
- Amazon ECR
- GitHub Container Registry

**Step 8: Update GitOps Repository**

Jenkins updates the image tag in the Kubernetes manifest repository.

For example:

Before:

```yaml
image: my-app:v1
```

After:

```yaml
image: my-app:105
```

**Step 9: ArgoCD Detects Change**

ArgoCD detects the updated image tag in Git.

**Step 10: ArgoCD Synchronizes Kubernetes**

ArgoCD applies the desired configuration.

**Step 11: Verify Deployment**

Kubernetes starts the new Pods and performs the rollout.

### Complete Architecture

```text
               Developer
                   |
                   v
             Push Application
                Code to Git
                   |
                   v
                GitHub
                   |
                   v
                 Jenkins
                   |
          +--------+--------+
          |        |        |
          v        v        v
        Build    Test    Security Scan
          |
          v
      Docker Image
          |
          v
      Push to ECR
          |
          v
   Update Image Tag in GitOps Repo
          |
          v
       GitOps Repository
          |
          v
         ArgoCD
          |
          v
    Detect Configuration Change
          |
          v
       Sync Kubernetes
          |
          v
       Application Pods
          |
          v
      Running Application
```

### Why Use Jenkins and ArgoCD Together?

| Jenkins | ArgoCD |
|---|---|
| Builds application | Deploys application configuration |
| Runs tests | Monitors Git repository |
| Creates Docker images | Synchronizes Kubernetes resources |
| Pushes images to registry | Detects configuration changes |
| Updates GitOps repository | Corrects configuration drift |

**Important:** In this architecture, Jenkins does not need direct Kubernetes deployment credentials. ArgoCD handles deployment.

---

# 16.8 Kubernetes Deployment Strategies

When deploying a new application version, we need to decide how to replace the old version.

Different deployment strategies help reduce downtime and deployment risk.

## 1. Rolling Update

Rolling Update gradually replaces old Pods with new Pods.

Example:

Initially:

```text
Pod 1: v1
Pod 2: v1
Pod 3: v1
```

During deployment:

```text
Pod 1: v2
Pod 2: v1
Pod 3: v1
```

After deployment:

```text
Pod 1: v2
Pod 2: v2
Pod 3: v2
```

### YAML Example

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: my-app

spec:
  replicas: 3

  strategy:
    type: RollingUpdate

    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0

  selector:
    matchLabels:
      app: my-app

  template:
    metadata:
      labels:
        app: my-app

    spec:
      containers:
        - name: app
          image: my-app:v2
          ports:
            - containerPort: 8080
```

### Important Fields

| Field | Meaning |
|---|---|
| maxSurge | Maximum extra Pods allowed during update |
| maxUnavailable | Maximum Pods that can be unavailable during update |

In this example, Kubernetes can create one extra Pod during the rollout and should keep all three desired replicas available.

Actual availability still depends on readiness probes, application behavior, and available cluster resources.

## 2. Blue-Green Deployment

Blue-Green deployment uses two separate application environments.

- Blue = Current version.
- Green = New version.

### Example

Initially, traffic goes to Blue:

```text
Users
  |
  v
Service
  |
  v
Blue Environment (v1)
```

Deploy the new version to Green:

```text
Users
  |
  v
Service
  |
  v
Blue Environment (v1)


Green Environment (v2)
```

Test Green.

After successful testing, change the Service selector to Green.

```text
Users
  |
  v
Service
  |
  v
Green Environment (v2)
```

### Advantages

- Easy traffic switching.
- Simple rollback by switching traffic back.
- New version can be tested before receiving production traffic.

### Disadvantages

- Requires additional infrastructure resources.
- Database compatibility must be considered.
- Switching traffic does not automatically make every background process safe.

## 3. Canary Deployment

Canary deployment gradually sends a small portion of production traffic to a new version.

Example:

- 90% traffic → v1
- 10% traffic → v2

If the new version works correctly, increase traffic gradually.

```text
             Users
               |
               v
          Traffic Router
               |
         +-----+-----+
         |           |
         v           v
      Version 1   Version 2
        90%          10%
```

After successful testing:

```text
Version 1: 50%
Version 2: 50%
```

Eventually:

```text
Version 2: 100%
```

## 4. A/B Testing

A/B testing routes different groups of users to different application versions.

For example:

- Users with a specific cookie receive version A.
- Other users receive version B.

This helps compare application behavior and user experience.

**Important:** A/B testing is based on user segmentation, while canary deployment is primarily used to gradually release a new version and evaluate its safety.

## Deployment Strategy Comparison

| Strategy | Explanation | Main Benefit |
|---|---|---|
| Rolling Update | Gradually replaces Pods | Simple Kubernetes deployment |
| Blue-Green | Switches between two environments | Easy traffic switching |
| Canary | Gradually increases traffic to new version | Reduces release risk |
| A/B Testing | Routes user groups to different versions | Compare user experience |

---

# 16.9 Canary Deployment with NGINX Ingress

NGINX Ingress Controller supports canary traffic routing through specific annotations.

**Prerequisite:** You must have a compatible NGINX Ingress Controller installed. These annotations are specific to that controller, not standard Kubernetes Ingress behavior.

Suppose:

- Stable application receives 90% traffic.
- Canary application receives 10% traffic.

### Stable Ingress

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress

metadata:
  name: my-app-stable

spec:
  ingressClassName: nginx

  rules:
    - host: myapp.example.com

      http:
        paths:
          - path: /
            pathType: Prefix

            backend:
              service:
                name: my-app-stable
                port:
                  number: 80
```

### Canary Ingress

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress

metadata:
  name: my-app-canary

  annotations:
    nginx.ingress.kubernetes.io/canary: "true"
    nginx.ingress.kubernetes.io/canary-weight: "10"

spec:
  ingressClassName: nginx

  rules:
    - host: myapp.example.com

      http:
        paths:
          - path: /
            pathType: Prefix

            backend:
              service:
                name: my-app-canary
                port:
                  number: 80
```

### Understand the Configuration

| Annotation | Meaning |
|---|---|
| canary | Enables canary behavior |
| canary-weight | Percentage of traffic directed to canary |

The canary Ingress uses a separate Service, which points to the new version of the application.

**Important:** Canary traffic percentages are approximate routing weights, not guaranteed exact percentages for every short time interval.

---

# 16.10 Argo Rollouts - Progressive Delivery

## What Is Argo Rollouts?

Argo Rollouts is a Kubernetes progressive delivery controller.

It extends normal Kubernetes deployment capabilities with advanced release strategies.

It supports:

- Canary deployment
- Blue-Green deployment
- Automated promotion
- Rollback
- Analysis using metrics

**Difference:**

- ArgoCD manages GitOps synchronization.
- Argo Rollouts manages progressive application releases.

They can work together.

## Install Argo Rollouts

Argo Rollouts requires its controller and CRDs.

Follow the installation instructions for a pinned release:

https://argo-rollouts.readthedocs.io/en/stable/installation/

After installation, check:

```bash
kubectl get pods -n argo-rollouts
```

## Example Canary Rollout

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout

metadata:
  name: my-app

spec:
  replicas: 5

  selector:
    matchLabels:
      app: my-app

  template:
    metadata:
      labels:
        app: my-app

    spec:
      containers:
        - name: app
          image: nginx:1.27

          ports:
            - containerPort: 80

  strategy:
    canary:
      steps:
        - setWeight: 20

        - pause:
            duration: 5m

        - setWeight: 50

        - pause:
            duration: 5m

        - setWeight: 80

        - pause:
            duration: 5m
```

### Understand the Canary Steps

| Step | Meaning |
|---|---|
| setWeight: 20 | Set canary traffic weight to 20% |
| pause: 5m | Wait for five minutes |
| setWeight: 50 | Increase canary traffic to 50% |
| setWeight: 80 | Increase canary traffic to 80% |

The Rollout requires suitable traffic routing integration for weighted traffic splitting. A basic Rollout without a traffic router may use replica scaling to approximate the requested canary weight.

For production, integrate a supported traffic router and configure analysis checks before promotion.

### Useful Argo Rollouts Commands

Check Rollouts:

```bash
kubectl get rollouts
```

Check status:

```bash
kubectl argo rollouts get rollout my-app
```

Watch rollout:

```bash
kubectl argo rollouts get rollout my-app --watch
```

Promote rollout:

```bash
kubectl argo rollouts promote my-app
```

Abort rollout:

```bash
kubectl argo rollouts abort my-app
```

The commands above use the Argo Rollouts kubectl plugin.

---

# 16.11 Rollback in Kubernetes

## What Is Rollback?

Rollback means returning to a previously working application version.

Imagine:

- Version 1 works correctly.
- You deploy version 2.
- Version 2 has a bug.
- You want to return to version 1.

Kubernetes Deployment supports rollout history and rollback.

### Check Deployment History

```bash
kubectl rollout history deployment/my-app
```

### View a Specific Revision

```bash
kubectl rollout history deployment/my-app --revision=2
```

### Rollback to Previous Version

```bash
kubectl rollout undo deployment/my-app
```

### Rollback to Specific Revision

```bash
kubectl rollout undo deployment/my-app --to-revision=2
```

### Check Rollout Status

```bash
kubectl rollout status deployment/my-app
```

**Important:** In a GitOps-managed application, manually changing the live cluster may be reversed by ArgoCD if the desired state in Git still points to the faulty version.

For a GitOps rollback, update the image or manifest in Git to the previous known-good version and let ArgoCD synchronize it.

---

# 16.12 Important CI/CD Security Best Practices

CI/CD pipelines need access to source code, container registries, and sometimes Kubernetes clusters.

If credentials are exposed, attackers may gain access to infrastructure.

Follow these practices:

### 1. Never Store Secrets in Git

Avoid:

```yaml
password: mypassword123
```

Use:

- GitHub Actions Secrets
- Jenkins Credentials
- AWS Secrets Manager
- External Secrets Operator

### 2. Use Least Privilege

Give Jenkins or other CI tools only the permissions they require.

For example, a pipeline that only deploys into the `production` namespace should not automatically receive full cluster-admin permissions.

### 3. Scan Docker Images

Use tools such as:

- Trivy
- Snyk
- Docker Scout

### 4. Use Immutable Image Tags

Prefer:

```text
my-app:commit-sha
```

Avoid relying on a mutable `latest` tag for production releases.

### 5. Protect Production Deployments

Use:

- Branch protection
- Pull request reviews
- Manual approval where required
- Deployment permissions
- Audit logs

### 6. Secure Kubernetes Access

Use short-lived credentials and workload identity where possible.

For AWS EKS, IAM Roles for Service Accounts or EKS Pod Identity can help workloads access AWS services without storing long-lived AWS access keys.

---

# 16.13 Common CI/CD Problems

| Problem | Possible Reason |
|---|---|
| Docker build failed | Incorrect Dockerfile or missing dependencies |
| Docker push denied | Incorrect registry credentials or permissions |
| ImagePullBackOff | Incorrect image name, tag, or registry authentication |
| Jenkins cannot connect to Kubernetes | Incorrect kubeconfig or RBAC permissions |
| GitHub Actions workflow not running | Incorrect workflow location or trigger configuration |
| ArgoCD OutOfSync | Git configuration differs from live cluster |
| ArgoCD cannot access repository | Repository authentication problem |
| Deployment stuck | Pods failing readiness checks or insufficient resources |
| Rollout failed | New application version is unhealthy |
| Canary traffic not splitting | Missing or incorrect traffic router configuration |

### Useful Troubleshooting Commands

Check Pods:

```bash
kubectl get pods -A
```

Check Deployments:

```bash
kubectl get deployments -A
```

Check rollout:

```bash
kubectl rollout status deployment/my-app
```

Check Deployment details:

```bash
kubectl describe deployment my-app
```

Check Pod logs:

```bash
kubectl logs my-pod
```

Check Kubernetes events:

```bash
kubectl get events --sort-by=.metadata.creationTimestamp
```

Check ArgoCD applications:

```bash
kubectl get applications -n argocd
```

---

# 16.14 Real-World DevOps Project Example

Suppose you have a Java Spring Boot application running on AWS EKS.

You want to automate everything using:

- GitHub
- Jenkins
- Docker
- Amazon ECR
- Terraform
- Kubernetes
- Helm
- ArgoCD
- Prometheus
- Grafana

### Project Architecture

```text
                  Developer
                      |
                      v
                 GitHub Repo
                      |
                      v
                    Jenkins
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
        Build        Test      Trivy Scan
          |
          v
      Docker Image
          |
          v
       Amazon ECR
          |
          v
    Update Image Tag
    in GitOps Repository
          |
          v
        ArgoCD
          |
          v
       AWS EKS
          |
          v
     Kubernetes Pods
          |
          v
       Application
          |
          +-------------------+
          |                   |
          v                   v
      Prometheus             Loki
          |                   |
          v                   v
        Grafana             Grafana
          |                   |
          +---------+---------+
                    |
                    v
             Monitoring UI
```

### Responsibility of Each Tool

| Tool | Responsibility |
|---|---|
| Git | Version control |
| GitHub | Stores source code and configuration |
| Jenkins | Builds and tests application |
| Docker | Packages application |
| Amazon ECR | Stores Docker images |
| Terraform | Creates AWS infrastructure |
| EKS | Managed Kubernetes cluster |
| Helm | Packages Kubernetes applications |
| ArgoCD | GitOps deployment |
| Prometheus | Collects metrics |
| Grafana | Displays dashboards |
| Loki | Stores and queries logs |
| Trivy | Scans vulnerabilities |

### What Happens When a Developer Pushes Code?

1. Developer pushes code to GitHub.
2. Jenkins pipeline starts.
3. Jenkins builds the Java application.
4. Jenkins runs unit tests.
5. Jenkins creates a Docker image.
6. Trivy scans the image.
7. Jenkins pushes the image to Amazon ECR.
8. Jenkins updates the image tag in the GitOps repository.
9. ArgoCD detects the change.
10. ArgoCD synchronizes the new configuration to EKS.
11. Kubernetes creates new Pods.
12. Prometheus monitors application and cluster metrics.
13. Loki collects application logs.
14. Grafana displays monitoring dashboards.

This is a common production-style DevOps workflow.

---

# 16.15 Important Interview Questions

### Q1. What is CI/CD?

CI/CD automates application building, testing, and deployment.

### Q2. What is the difference between CI and CD?

CI focuses on integrating and testing code changes. CD prepares or automatically deploys successful changes.

### Q3. What is Jenkins?

Jenkins is an automation server used to build CI/CD pipelines.

### Q4. What is a Jenkinsfile?

Jenkinsfile defines the pipeline stages and steps using pipeline syntax.

### Q5. What is a Jenkins Agent?

An agent is a machine that executes Jenkins pipeline tasks.

### Q6. What is GitOps?

GitOps is an approach where Git stores the desired state of infrastructure and applications, and an agent reconciles the cluster with that state.

### Q7. What is ArgoCD?

ArgoCD is a GitOps continuous delivery tool for Kubernetes.

### Q8. What is the difference between Jenkins and ArgoCD?

Jenkins commonly builds and tests applications, while ArgoCD synchronizes Kubernetes resources from Git.

### Q9. What is drift in GitOps?

Drift occurs when the actual Kubernetes state differs from the desired state stored in Git.

### Q10. What is self-healing in ArgoCD?

Self-healing allows ArgoCD to correct differences between the live cluster and Git configuration.

### Q11. What is pruning in ArgoCD?

Pruning removes managed Kubernetes resources that have been deleted from Git when pruning is enabled.

### Q12. What is Rolling Update?

Rolling Update gradually replaces old Pods with new Pods.

### Q13. What is Blue-Green deployment?

It uses two separate environments and switches traffic from the old environment to the new one after validation.

### Q14. What is Canary deployment?

Canary deployment gradually sends a portion of traffic to a new application version.

### Q15. What is Argo Rollouts?

Argo Rollouts is a progressive delivery controller that supports advanced deployment strategies such as canary and blue-green.

### Q16. What is the difference between ArgoCD and Argo Rollouts?

ArgoCD handles GitOps synchronization. Argo Rollouts handles progressive application releases.

### Q17. What is ImagePullBackOff?

It means Kubernetes cannot successfully pull the required container image. Common causes include incorrect image names, missing tags, or registry authentication problems.

### Q18. How do you rollback a Kubernetes Deployment?

Use:

```bash
kubectl rollout undo deployment/my-app
```

### Q19. Why should we avoid using the latest image tag in production?

Because it is mutable and does not reliably identify a specific application version.

### Q20. Can Jenkins and ArgoCD work together?

Yes. Jenkins can build and push images, update the GitOps repository, and ArgoCD can deploy the updated configuration to Kubernetes.

---

# 16.16 Quick Revision

| Concept | Remember |
|---|---|
| CI | Build and test code |
| CD | Prepare or deploy application changes |
| Jenkins | CI/CD automation server |
| GitHub Actions | GitHub automation platform |
| Jenkinsfile | Jenkins pipeline definition |
| Docker | Packages application into an image |
| ECR | AWS container image registry |
| Push-based deployment | CI pushes changes to Kubernetes |
| Pull-based deployment | GitOps agent pulls desired configuration |
| GitOps | Git is the source of truth |
| ArgoCD | GitOps deployment tool |
| Self-heal | Corrects configuration drift |
| Prune | Removes resources deleted from Git |
| Rolling Update | Gradually replaces Pods |
| Blue-Green | Switches between two environments |
| Canary | Gradually releases a new version |
| A/B Testing | Routes user groups to different versions |
| Argo Rollouts | Progressive delivery |
| Rollback | Return to a previous version |

---

# 16.17 Practical Hands-On Tasks

Try these tasks to understand CI/CD practically.

- [ ] Create a GitHub repository for a sample application.
- [ ] Create a Dockerfile.
- [ ] Build and run the Docker image locally.
- [ ] Push the image to Docker Hub or Amazon ECR.
- [ ] Create a GitHub Actions workflow.
- [ ] Build and push an image automatically.
- [ ] Install Jenkins.
- [ ] Create a Jenkins pipeline using a Jenkinsfile.
- [ ] Add application testing to the pipeline.
- [ ] Add Trivy image scanning.
- [ ] Configure Jenkins credentials.
- [ ] Deploy an application to Kubernetes.
- [ ] Install ArgoCD on Kubernetes.
- [ ] Create a GitOps repository.
- [ ] Create an ArgoCD Application.
- [ ] Connect ArgoCD to your Git repository.
- [ ] Enable automated synchronization.
- [ ] Test self-healing.
- [ ] Test pruning in a non-production namespace.
- [ ] Perform a Rolling Update.
- [ ] Practice Blue-Green deployment.
- [ ] Practice Canary deployment.
- [ ] Install Argo Rollouts.
- [ ] Practice rollback after a failed deployment.

---

**Previous:** [← Module 15: Monitoring, Logging & Observability](./15-monitoring-logging.md) | **Next:** [Module 17: Production Best Practices →](./17-production-best-practices.md)

