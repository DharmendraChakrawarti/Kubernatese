
# Module 14: Helm — Kubernetes Package Manager

> **Level:** Advanced  
> **Objective:** Learn how to package Kubernetes applications, create Helm charts, customize deployments, manage releases, and deploy applications using Helm.

---

# 14.1 What is Helm?

## What is Helm?

Helm is a package manager for Kubernetes.

In simple words, Helm helps you install, configure, upgrade, and manage applications inside a Kubernetes cluster.

Imagine you want to deploy an application.

Normally, you may need multiple YAML files:

- Deployment
- Service
- ConfigMap
- Secret
- Ingress
- HPA

You need to manage and apply all these files separately.

Helm makes this easier by packaging these Kubernetes resources into one reusable package called a **Chart**.

### Real-world example

Suppose you want to deploy NGINX.

Without Helm:

```bash
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl apply -f configmap.yaml
kubectl apply -f ingress.yaml
```

With Helm:

```bash
helm install my-nginx ./my-chart
```

Helm can create all the required Kubernetes resources from the chart.

## Helm vs Linux Package Managers

| Linux | Kubernetes |
|---|---|
| apt | Helm |
| yum | Helm |
| Package | Helm Chart |
| Installed package | Helm Release |
| Package repository | Helm Repository |

### Four Important Helm Concepts

| Concept | Meaning |
|---|---|
| Chart | Package containing Kubernetes templates and configuration |
| Release | An installed instance of a Chart |
| Repository | Location where Helm Charts are stored |
| Values | Configuration used to customize a Chart |

### Understand with an example

Imagine you have a Helm Chart called `nginx`.

You install it three times:

```bash
helm install nginx-dev ./nginx
helm install nginx-test ./nginx
helm install nginx-prod ./nginx
```

Here:

- `nginx` = Chart
- `nginx-dev` = Release 1
- `nginx-test` = Release 2
- `nginx-prod` = Release 3

The same chart can deploy different configurations in different environments.

---

# 14.2 How Helm Works

Helm uses templates and values to generate Kubernetes YAML manifests.

### Helm Architecture

```text
             HELM CHART
                 |
                 |
           Chart Templates
                 |
                 v
             values.yaml
                 |
                 v
           Helm Template Engine
                 |
                 v
        Kubernetes YAML Manifests
                 |
                 v
           Kubernetes API Server
                 |
                 v
         Kubernetes Resources
                 |
          +------+------+
          |      |      |
          v      v      v
       Deploy  Service  ConfigMap
          |
          v
         Pods
```

### Important workflow

1. You create or download a Helm Chart.
2. You configure `values.yaml`.
3. Helm processes the templates.
4. Helm generates Kubernetes YAML manifests.
5. Helm sends the resources to the Kubernetes API Server.
6. Kubernetes creates the required resources.

**Important:** Helm does not replace Kubernetes. It helps manage the Kubernetes resources that Kubernetes itself creates and maintains.

---

# 14.3 Installing Helm

Helm 3 is commonly used.

## Linux Installation

You can install Helm using the official installation script:

```bash
curl -fsSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```

## macOS

```bash
brew install helm
```

## Windows

```bash
choco install kubernetes-helm
```

## Verify Installation

```bash
helm version
```

Check available commands:

```bash
helm help
```

Check Kubernetes connection:

```bash
kubectl get nodes
```

**Important:** Helm uses your Kubernetes configuration, normally through the same kubeconfig used by kubectl.

---

# 14.4 Helm Repository Management

## What is a Helm Repository?

A Helm Repository is a location that stores Helm Charts.

You can download charts from repositories instead of creating everything yourself.

For example, you can find charts for:

- NGINX
- Prometheus
- Grafana
- Redis
- PostgreSQL
- Jenkins

### Add a Repository

Add the Prometheus Community repository:

```bash
helm repo add prometheus https://prometheus-community.github.io/helm-charts
```

Add the ingress-nginx repository:

```bash
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
```

### Update Repositories

```bash
helm repo update
```

This refreshes the chart information from configured repositories.

### List Repositories

```bash
helm repo list
```

### Remove Repository

```bash
helm repo remove prometheus
```

### Search for Charts

Search for NGINX in your configured repositories:

```bash
helm search repo nginx
```

Search for Prometheus:

```bash
helm search repo prometheus
```

Search across Artifact Hub:

```bash
helm search hub wordpress
```

Artifact Hub is a website where you can discover Helm Charts from different publishers.

Website:

https://artifacthub.io/

**Remember:**

- `helm repo add` = Add a chart repository.
- `helm repo update` = Refresh repository information.
- `helm search repo` = Search configured repositories.
- `helm search hub` = Search Artifact Hub.

---

# 14.5 Installing Helm Charts

Let's understand how to install an application using Helm.

## Basic Installation

```bash
helm install my-release prometheus-community/prometheus
```

Explanation:

| Part | Meaning |
|---|---|
| helm install | Install a chart |
| my-release | Name of the release |
| prometheus-community/prometheus | Chart name |

Helm installs the chart using its default configuration.

## Install in a Specific Namespace

```bash
helm install my-release prometheus-community/prometheus \
  --namespace monitoring \
  --create-namespace
```

This creates the `monitoring` namespace if it does not already exist.

## Install with a Custom Values File

```bash
helm install my-release prometheus-community/prometheus \
  --namespace monitoring \
  --create-namespace \
  --values values.yaml
```

The `values.yaml` file contains your custom configuration.

## Install with --set

You can override individual values directly from the command line.

Example:

```bash
helm install my-nginx bitnami/nginx \
  --set replicaCount=3
```

Another example:

```bash
helm install my-nginx bitnami/nginx \
  --set service.type=LoadBalancer
```

**Note:** Chart values are different for different charts. Always check the chart's documentation before using a particular value.

## Dry Run

Dry run helps you preview what Helm intends to install.

```bash
helm install my-release prometheus-community/prometheus \
  --dry-run \
  --debug
```

It helps identify template and configuration problems before installation.

## Generate Kubernetes YAML Without Installing

```bash
helm template my-release prometheus-community/prometheus
```

Save the generated manifests:

```bash
helm template my-release prometheus-community/prometheus > manifests.yaml
```

This generates Kubernetes YAML locally without installing the resources into the cluster.

---

# 14.6 Managing Helm Releases

## What is a Release?

A Release is an installed instance of a Helm Chart.

For example:

```bash
helm install nginx-dev ./my-chart
```

Here, `nginx-dev` is the release name.

Helm maintains information about the release and its revisions.

## List Releases

List releases in the current namespace:

```bash
helm list
```

List releases in all namespaces:

```bash
helm list -A
```

## Check Release Status

```bash
helm status nginx-dev
```

This displays information about the installed release.

## View Release Values

```bash
helm get values nginx-dev
```

View all computed values, including defaults:

```bash
helm get values nginx-dev --all
```

## View Generated Kubernetes Manifests

```bash
helm get manifest nginx-dev
```

This displays the manifests associated with the release.

## View All Release Information

```bash
helm get all nginx-dev
```

---

# 14.7 Upgrade, Rollback and Uninstall

## Upgrade a Release

Suppose you installed NGINX with two replicas.

Now you want five replicas.

You can upgrade the release:

```bash
helm upgrade nginx-dev ./my-chart \
  --set replicaCount=5
```

Helm applies the updated configuration.

## Upgrade Using a Values File

```bash
helm upgrade nginx-dev ./my-chart \
  --values values.yaml
```

## Install or Upgrade

One of the most commonly used Helm commands is:

```bash
helm upgrade --install nginx-dev ./my-chart \
  --namespace dev \
  --create-namespace \
  --values values.yaml
```

What does this do?

- If the release does not exist, Helm installs it.
- If the release already exists, Helm upgrades it.

This is very useful in Jenkins and CI/CD pipelines.

## Check Release History

```bash
helm history nginx-dev
```

Example:

```text
REVISION    STATUS       DESCRIPTION
1           superseded   Install complete
2           superseded   Upgrade complete
3           deployed     Upgrade complete
```

Each successful upgrade normally creates a new release revision.

## Rollback

Suppose the latest deployment has a problem.

You can roll back to revision 1:

```bash
helm rollback nginx-dev 1
```

Check history again:

```bash
helm history nginx-dev
```

**Important:** Rollback creates another revision. It does not simply erase the previous history.

Also, Helm rollback does not automatically reverse external changes such as database migrations or changes made outside Helm.

## Uninstall

```bash
helm uninstall nginx-dev
```

This removes the release's managed Kubernetes resources.

Keep release history:

```bash
helm uninstall nginx-dev --keep-history
```

**Important:** Resources such as PersistentVolumes or PersistentVolumeClaims may have separate retention and deletion behavior. Always understand the chart's storage configuration before uninstalling production applications.

---

# 14.8 Creating Your Own Helm Chart

Now let's create a custom Helm Chart.

This is an important skill for DevOps engineers.

## Step 1: Create a Chart

```bash
helm create my-chart
```

This creates a directory structure.

```text
my-chart/
│
├── Chart.yaml
├── values.yaml
├── charts/
│
├── templates/
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   ├── hpa.yaml
│   ├── serviceaccount.yaml
│   ├── _helpers.tpl
│   ├── NOTES.txt
│   │
│   └── tests/
│       └── test-connection.yaml
│
└── .helmignore
```

### Understand the files

| File/Directory | Purpose |
|---|---|
| Chart.yaml | Chart information and version |
| values.yaml | Default configuration |
| charts/ | Chart dependencies |
| templates/ | Kubernetes YAML templates |
| deployment.yaml | Deployment template |
| service.yaml | Service template |
| ingress.yaml | Ingress template |
| hpa.yaml | Autoscaling template |
| _helpers.tpl | Reusable template functions |
| NOTES.txt | Instructions shown after installation |
| .helmignore | Files excluded when packaging |

---

# 14.9 Chart.yaml

Chart.yaml contains information about your Helm Chart.

Example:

```yaml
apiVersion: v2

name: my-chart

description: My application Helm chart

type: application

version: 1.0.0

appVersion: "2.0.0"
```

### Explanation

| Field | Meaning |
|---|---|
| apiVersion | Helm chart format version |
| name | Chart name |
| description | Description of the chart |
| type | application or library |
| version | Version of the Helm Chart |
| appVersion | Version of the application |

### Important Difference

`version` and `appVersion` are different.

Example:

```yaml
version: 1.0.0
appVersion: "2.0.0"
```

This means:

- Chart version = 1.0.0
- Application version = 2.0.0

You can update the chart without changing the application version.

For example, you might change a Deployment template while keeping the same application image.

---

# 14.10 values.yaml

## What is values.yaml?

`values.yaml` contains the default configuration of your Helm Chart.

Instead of writing fixed values directly in Kubernetes YAML files, you define configurable values here.

Example:

```yaml
replicaCount: 3

image:
  repository: nginx
  tag: "1.27"
  pullPolicy: IfNotPresent

service:
  type: ClusterIP
  port: 80

ingress:
  enabled: false
  hostname: myapp.example.com

resources:
  requests:
    cpu: 100m
    memory: 128Mi

  limits:
    cpu: 500m
    memory: 256Mi

autoscaling:
  enabled: false
  minReplicas: 2
  maxReplicas: 10

env:
  APP_ENV: production
```

### Explanation

| Field | Meaning |
|---|---|
| replicaCount | Number of application Pods |
| image.repository | Container image repository |
| image.tag | Image version |
| image.pullPolicy | When Kubernetes should pull the image |
| service.type | Kubernetes Service type |
| service.port | Service port |
| ingress.enabled | Enables or disables Ingress |
| resources.requests | Minimum requested CPU and memory |
| resources.limits | Maximum CPU and memory limits |
| autoscaling.enabled | Enables or disables autoscaling |
| env | Environment variables |

### Why use values.yaml?

Imagine you have three environments:

- Development
- Testing
- Production

You can use the same chart with different configuration files.

Example:

```text
my-chart/
    |
    +-- values.yaml
    |
    +-- values-dev.yaml
    |
    +-- values-test.yaml
    |
    +-- values-prod.yaml
```

Install development:

```bash
helm upgrade --install my-app ./my-chart \
  -f values-dev.yaml \
  -n dev \
  --create-namespace
```

Install production:

```bash
helm upgrade --install my-app ./my-chart \
  -f values-prod.yaml \
  -n production \
  --create-namespace
```

This is one of the biggest advantages of Helm.

---

# 14.11 Understanding Helm Templates

## What is a Template?

A template is a Kubernetes YAML file containing dynamic values.

Helm uses the Go template language to replace those values during deployment.

For example, a normal Kubernetes Deployment may contain:

```yaml
replicas: 3
```

But with Helm:

```yaml
replicas: {{ .Values.replicaCount }}
```

Helm reads the value from `values.yaml`.

If:

```yaml
replicaCount: 5
```

The generated Kubernetes YAML becomes:

```yaml
replicas: 5
```

This is called templating.

## Important Helm Template Objects

| Object | Meaning |
|---|---|
| .Values | Values from values.yaml and overrides |
| .Release.Name | Name of the release |
| .Release.Namespace | Release namespace |
| .Chart.Name | Chart name |
| .Chart.Version | Chart version |
| .Chart.AppVersion | Application version |
| .Capabilities | Information about Kubernetes capabilities |

### Example

```yaml
metadata:
  name: {{ .Release.Name }}
```

If you install:

```bash
helm install nginx-prod ./my-chart
```

The generated name becomes:

```yaml
metadata:
  name: nginx-prod
```

---

# 14.12 Helm Template Functions

Helm provides several functions to make templates reusable and flexible.

| Function | Purpose |
|---|---|
| quote | Adds quotation marks |
| upper | Converts text to uppercase |
| lower | Converts text to lowercase |
| default | Provides a fallback value |
| toYaml | Converts an object into YAML |
| nindent | Adds a newline and indentation |
| indent | Adds indentation |
| include | Includes a named template |
| required | Fails if a required value is missing |
| trim | Removes surrounding whitespace |

### 1. quote

```yaml
name: {{ .Values.appName | quote }}
```

If:

```yaml
appName: nginx
```

Output:

```yaml
name: "nginx"
```

### 2. upper

```yaml
name: {{ .Values.appName | upper }}
```

Output:

```yaml
name: NGINX
```

### 3. default

```yaml
replicas: {{ .Values.replicaCount | default 2 }}
```

If `replicaCount` is missing or empty, the default is used.

**Note:** Helm's `default` function also treats zero, false, empty strings, empty lists, and empty maps as empty values.

### 4. toYaml

```yaml
resources:
  {{- toYaml .Values.resources | nindent 2 }}
```

It converts the resources object into correctly formatted YAML.

### 5. required

```yaml
image: {{ required "Image repository is required" .Values.image.repository }}
```

If the image repository is missing or empty, Helm stops rendering and displays the error message.

### 6. include

```yaml
metadata:
  labels:
    {{- include "my-chart.labels" . | nindent 4 }}
```

It includes a reusable named template from `_helpers.tpl`.

---

# 14.13 Conditionals and Loops

Helm supports conditions and loops.

These are useful when you want to generate resources dynamically.

## 1. If Condition

Example:

```yaml
{{- if .Values.ingress.enabled }}

apiVersion: networking.k8s.io/v1
kind: Ingress

metadata:
  name: my-ingress

{{- end }}
```

If:

```yaml
ingress:
  enabled: true
```

Helm generates the Ingress resource.

If it is false, the resource is not generated.

## 2. If and Else

```yaml
{{- if .Values.service.enabled }}
type: ClusterIP
{{- else }}
type: NodePort
{{- end }}
```

## 3. Range Loop

Suppose your values.yaml contains:

```yaml
hosts:
  - api.example.com
  - web.example.com
  - admin.example.com
```

You can loop through the values:

```yaml
hosts:
{{- range .Values.hosts }}
  - {{ . | quote }}
{{- end }}
```

Output:

```yaml
hosts:
  - "api.example.com"
  - "web.example.com"
  - "admin.example.com"
```

## 4. With

The `with` statement changes the current template scope.

Example:

```yaml
{{- with .Values.nodeSelector }}
nodeSelector:
  {{- toYaml . | nindent 2 }}
{{- end }}
```

If nodeSelector contains values, Helm generates the section.

If it is empty, the section is skipped.

---

# 14.14 Understanding _helpers.tpl

## What is _helpers.tpl?

`_helpers.tpl` contains reusable template definitions.

Instead of repeating labels and names in every YAML file, you can define them once and reuse them.

Example:

```yaml
{{- define "my-chart.name" -}}
{{- .Chart.Name | trunc 63 | trimSuffix "-" }}
{{- end }}

{{- define "my-chart.fullname" -}}
{{- printf "%s-%s" .Release.Name .Chart.Name | trunc 63 | trimSuffix "-" }}
{{- end }}

{{- define "my-chart.labels" -}}
app.kubernetes.io/name: {{ include "my-chart.name" . }}
app.kubernetes.io/instance: {{ .Release.Name }}
app.kubernetes.io/managed-by: {{ .Release.Service }}
helm.sh/chart: {{ printf "%s-%s" .Chart.Name .Chart.Version }}
{{- end }}

{{- define "my-chart.selectorLabels" -}}
app.kubernetes.io/name: {{ include "my-chart.name" . }}
app.kubernetes.io/instance: {{ .Release.Name }}
{{- end }}
```

### Explanation

| Function | Meaning |
|---|---|
| define | Defines a reusable template |
| include | Uses a defined template |
| printf | Formats a string |
| trunc | Limits string length |
| trimSuffix | Removes a suffix |

### Why is this useful?

Imagine you have:

- Deployment
- Service
- HPA

All three resources need the same application labels.

Instead of writing labels separately, you can use:

```yaml
{{- include "my-chart.labels" . | nindent 4 }}
```

This keeps your chart clean and consistent.

---

# 14.15 Complete Custom Helm Chart

Now let's create a simple working chart.

Our objective is to deploy NGINX using Helm.

## Step 1: Create the Directory

```bash
mkdir -p my-nginx-chart/templates
cd my-nginx-chart
```

## Step 2: Create Chart.yaml

Create `Chart.yaml`.

```yaml
apiVersion: v2

name: my-nginx-chart

description: Simple NGINX Helm Chart

type: application

version: 1.0.0

appVersion: "1.27"
```

## Step 3: Create values.yaml

```yaml
replicaCount: 2

image:
  repository: nginx
  tag: "1.27"
  pullPolicy: IfNotPresent

service:
  type: ClusterIP
  port: 80

resources:
  requests:
    cpu: 100m
    memory: 128Mi

  limits:
    cpu: 500m
    memory: 256Mi
```

## Step 4: Create Deployment Template

Create `templates/deployment.yaml`.

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: {{ .Release.Name }}-nginx

  labels:
    app: {{ .Release.Name }}-nginx

spec:
  replicas: {{ .Values.replicaCount }}

  selector:
    matchLabels:
      app: {{ .Release.Name }}-nginx

  template:
    metadata:
      labels:
        app: {{ .Release.Name }}-nginx

    spec:
      containers:
        - name: nginx

          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"

          imagePullPolicy: {{ .Values.image.pullPolicy }}

          ports:
            - containerPort: 80

          resources:
            {{- toYaml .Values.resources | nindent 12 }}
```

## Step 5: Create Service Template

Create `templates/service.yaml`.

```yaml
apiVersion: v1
kind: Service

metadata:
  name: {{ .Release.Name }}-service

spec:
  type: {{ .Values.service.type }}

  selector:
    app: {{ .Release.Name }}-nginx

  ports:
    - port: {{ .Values.service.port }}
      targetPort: 80
      protocol: TCP
```

## Step 6: Check Chart Structure

```text
my-nginx-chart/
│
├── Chart.yaml
│
├── values.yaml
│
└── templates/
    ├── deployment.yaml
    └── service.yaml
```

## Step 7: Validate the Chart

```bash
helm lint .
```

This checks the chart for common problems.

## Step 8: Preview Generated YAML

```bash
helm template nginx-release .
```

This generates the final Kubernetes manifests without installing them.

## Step 9: Install the Chart

```bash
helm install nginx-release . \
  --namespace dev \
  --create-namespace
```

## Step 10: Verify Deployment

```bash
helm list -n dev
```

```bash
kubectl get pods -n dev
```

```bash
kubectl get deployments -n dev
```

```bash
kubectl get svc -n dev
```

## Step 11: Upgrade Replicas

Initially:

```yaml
replicaCount: 2
```

Now upgrade to five replicas:

```bash
helm upgrade nginx-release . \
  --namespace dev \
  --set replicaCount=5
```

Check:

```bash
kubectl get pods -n dev
```

You should see five NGINX Pods after the Deployment completes successfully.

## Step 12: Rollback

```bash
helm history nginx-release -n dev
```

Rollback to revision 1:

```bash
helm rollback nginx-release 1 -n dev
```

## Step 13: Uninstall

```bash
helm uninstall nginx-release -n dev
```

Congratulations! You have created and deployed your first custom Helm Chart.

---

# 14.16 Helm Dependencies

## What are Helm Dependencies?

Sometimes an application needs other applications or services to run.

For example:

Your application may require:

- PostgreSQL
- Redis
- RabbitMQ

Instead of managing each chart independently, you can define dependencies in Chart.yaml.

Example:

```yaml
apiVersion: v2

name: my-application

version: 1.0.0

appVersion: "1.0.0"

type: application

dependencies:
  - name: redis
    version: "20.0.0"
    repository: https://charts.bitnami.com/bitnami
    condition: redis.enabled
```

You can control whether Redis is enabled in values.yaml:

```yaml
redis:
  enabled: true
```

### Download Dependencies

```bash
helm dependency update
```

This downloads the required dependency charts.

### List Dependencies

```bash
helm dependency list
```

**Important:** Chart versions change over time. Use a version that actually exists in the repository and is compatible with your application.

---

# 14.17 Helm vs Kustomize

Both Helm and Kustomize help manage Kubernetes configurations.

But they use different approaches.

| Feature | Helm | Kustomize |
|---|---|---|
| Approach | Templates and values | Base and overlays |
| Package management | Yes | No built-in chart package system |
| Configuration | values.yaml | Patches and overlays |
| Reusability | Charts | Base configurations |
| Conditionals | Yes | No general template conditionals |
| Complexity | More features to learn | Usually simpler |
| Built into kubectl | No | Yes |

### Helm Example

You can change the number of replicas using:

```bash
helm upgrade my-app ./my-chart --set replicaCount=5
```

### Kustomize Example

You can create separate overlays:

```text
application/
│
├── base/
│   ├── deployment.yaml
│   └── service.yaml
│
└── overlays/
    ├── dev/
    │   └── kustomization.yaml
    │
    └── production/
        └── kustomization.yaml
```

Apply using:

```bash
kubectl apply -k overlays/production/
```

### When to use which?

Use Helm when:

- You need reusable application packages.
- You need complex configurable deployments.
- You want to manage chart releases and revisions.
- You want to distribute charts to other teams.

Use Kustomize when:

- You already have Kubernetes YAML files.
- You want environment-specific patches.
- You need simple configuration customization.

Both tools can also be used together in a GitOps workflow.

---

# 14.18 Helm Lint, Package and Publish

## 1. Helm Lint

Checks a chart for common errors.

```bash
helm lint my-nginx-chart/
```

## 2. Helm Template

Renders the templates locally.

```bash
helm template my-release my-nginx-chart/
```

## 3. Package a Chart

```bash
helm package my-nginx-chart/
```

This creates an archive:

```text
my-nginx-chart-1.0.0.tgz
```

## 4. Push to an OCI Registry

Helm supports storing charts in OCI-compatible container registries.

Example:

```bash
helm push my-nginx-chart-1.0.0.tgz \
  oci://registry.example.com/charts
```

The destination is the registry repository, not a URL ending in the chart archive name.

## 5. Install from OCI Registry

```bash
helm install my-release \
  oci://registry.example.com/charts/my-nginx-chart \
  --version 1.0.0
```

If the registry requires authentication:

```bash
helm registry login registry.example.com
```

You will be prompted for credentials.

Never store registry passwords directly in your chart or Git repository.

---

# 14.19 Helm in Jenkins CI/CD Pipeline

Helm is commonly used in DevOps pipelines to deploy applications into Kubernetes.

Imagine you have:

- GitHub for source code.
- Jenkins for CI/CD.
- Docker for container images.
- ECR for image storage.
- EKS for Kubernetes.
- Helm for application deployment.

### Architecture

```text
              Developer
                  |
                  v
                GitHub
                  |
                  v
                Jenkins
                  |
          +-------+-------+
          |               |
          v               v
       Build App       Test Code
          |
          v
      Docker Build
          |
          v
       Docker Image
          |
          v
          ECR
          |
          v
       Jenkins Deploy
          |
          v
       Helm Upgrade
          |
          v
          EKS
          |
          v
       Kubernetes
          |
          v
          Pods Running
```

### Example Jenkins Deployment Command

```bash
helm upgrade --install student-app ./helm/student-app \
  --namespace production \
  --create-namespace \
  --set image.repository=123456789012.dkr.ecr.ap-south-1.amazonaws.com/student-app \
  --set image.tag=latest \
  --wait \
  --timeout 5m
```

### Explanation

| Option | Meaning |
|---|---|
| upgrade --install | Install or upgrade the release |
| student-app | Release name |
| ./helm/student-app | Location of Helm Chart |
| --namespace | Deployment namespace |
| --create-namespace | Create namespace if missing |
| --set | Override chart values |
| --wait | Wait for supported resources to become ready |
| --timeout | Maximum time to wait |

**Production recommendation:** Use a unique image tag, such as a Git commit SHA or build number, instead of repeatedly deploying `latest`.

Example:

```bash
--set image.tag=${BUILD_NUMBER}
```

The Kubernetes cluster must also have permission to pull the image from ECR.

---

# 14.20 Important Helm Commands — Quick Reference

| Command | Purpose |
|---|---|
| helm version | Check Helm version |
| helm repo add | Add repository |
| helm repo update | Update repositories |
| helm repo list | List repositories |
| helm search repo | Search local repositories |
| helm search hub | Search Artifact Hub |
| helm install | Install a chart |
| helm upgrade | Upgrade a release |
| helm upgrade --install | Install or upgrade |
| helm list -A | List releases in all namespaces |
| helm status | Check release status |
| helm get values | View release values |
| helm get manifest | View deployed manifests |
| helm history | View release history |
| helm rollback | Roll back a release |
| helm uninstall | Uninstall a release |
| helm create | Create a new chart |
| helm lint | Validate a chart |
| helm template | Generate Kubernetes YAML |
| helm package | Package a chart |
| helm dependency update | Download dependencies |
| helm push | Push chart to OCI registry |

---

# 14.21 Common Helm Problems

| Problem | Possible Reason |
|---|---|
| Chart not found | Repository missing or incorrect chart name |
| Release already exists | Release name is already used in that namespace |
| YAML parse error | Incorrect template syntax or indentation |
| Missing values | Required configuration is not provided |
| ImagePullBackOff | Image name, tag, or registry authentication issue |
| Pending Pods | Scheduling or resource problems |
| Upgrade failed | Invalid configuration or Kubernetes resource error |
| Rollback failed | Previous configuration or resources cannot be restored |
| Dependency missing | Dependencies were not downloaded |

### Useful Troubleshooting Commands

Check releases:

```bash
helm list -A
```

Check status:

```bash
helm status my-release -n production
```

Check release history:

```bash
helm history my-release -n production
```

Check rendered YAML:

```bash
helm template my-release ./my-chart
```

Validate the chart:

```bash
helm lint ./my-chart
```

Check Kubernetes resources:

```bash
kubectl get all -n production
```

Check events:

```bash
kubectl get events -n production --sort-by=.metadata.creationTimestamp
```

Check Pod logs:

```bash
kubectl logs POD_NAME -n production
```

---

# 14.22 Helm Security Best Practices

- [ ] Never store passwords directly in values.yaml.
- [ ] Do not commit Kubernetes Secrets or credentials to GitHub.
- [ ] Use an external secret manager where possible.
- [ ] Use trusted Helm repositories.
- [ ] Pin chart versions in production.
- [ ] Pin container image versions instead of using latest.
- [ ] Validate charts using helm lint.
- [ ] Review generated YAML using helm template.
- [ ] Use separate values files for dev, test, and production.
- [ ] Use RBAC to control who can deploy releases.
- [ ] Keep chart dependencies updated.
- [ ] Test upgrades and rollbacks before production deployment.

**Important:** Helm values files can contain sensitive information. Protect them appropriately and avoid exposing secrets in command-line arguments, CI logs, or Git history.

---

# 14.23 Important Interview Questions

### Q1. What is Helm?

Helm is a package manager for Kubernetes that helps install, configure, upgrade, and manage Kubernetes applications using Charts.

### Q2. What is a Helm Chart?

A Helm Chart is a package containing Kubernetes templates, configuration values, and metadata.

### Q3. What is a Helm Release?

A Release is an installed instance of a Helm Chart.

### Q4. What is values.yaml?

It contains the default configuration values used by Helm templates.

### Q5. What is Chart.yaml?

It contains chart metadata such as name, version, description, and application version.

### Q6. What is the difference between chart version and appVersion?

Chart version identifies the Helm Chart version.

appVersion identifies the application version packaged or deployed by the chart.

### Q7. What is the difference between helm install and helm upgrade?

`helm install` creates a new release.

`helm upgrade` updates an existing release.

### Q8. What does helm upgrade --install do?

It installs a release if it does not exist or upgrades it if it already exists.

### Q9. What is helm rollback?

It restores a previous release revision.

### Q10. What is _helpers.tpl?

It contains reusable named templates that can be included in other chart templates.

### Q11. What is helm lint?

It checks a Helm Chart for common errors and problems.

### Q12. What is helm template?

It renders Helm templates into Kubernetes YAML without installing them.

### Q13. What is helm package?

It packages a Helm Chart into a `.tgz` archive.

### Q14. What is the difference between Helm and Kustomize?

Helm uses templates and values to generate Kubernetes manifests.

Kustomize uses bases and overlays to customize existing Kubernetes YAML files.

### Q15. How do you deploy an application using Helm in Jenkins?

Jenkins builds and pushes the application image, then uses a command such as `helm upgrade --install` to deploy the application into Kubernetes.

### Q16. How do you deploy the same application in multiple environments?

Use the same chart with separate values files for development, testing, and production.

### Q17. How do you troubleshoot a failed Helm deployment?

Use:

```bash
helm status my-release
helm history my-release
helm get values my-release
helm get manifest my-release
kubectl get pods
kubectl describe pod POD_NAME
kubectl logs POD_NAME
```

---

# 14.24 Quick Revision

| Concept | Remember |
|---|---|
| Helm | Kubernetes package manager |
| Chart | Package of Kubernetes templates |
| Release | Installed chart instance |
| Repository | Stores Helm Charts |
| values.yaml | Default configuration |
| Chart.yaml | Chart metadata |
| templates/ | Kubernetes resource templates |
| _helpers.tpl | Reusable template definitions |
| helm install | Install chart |
| helm upgrade | Upgrade release |
| helm upgrade --install | Install or upgrade |
| helm rollback | Restore previous revision |
| helm uninstall | Remove release |
| helm lint | Validate chart |
| helm template | Generate YAML |
| helm package | Package chart |
| helm dependency update | Download dependencies |
| Helm + Jenkins | Automate Kubernetes deployments |
| Helm + EKS | Deploy applications to AWS Kubernetes |

---

# 14.25 What You Should Practise

Complete these tasks to understand Helm properly.

- [ ] Install Helm on Linux.
- [ ] Add a Helm repository.
- [ ] Install NGINX using Helm.
- [ ] Check the release using helm list.
- [ ] Change the replica count using --set.
- [ ] Upgrade the release using values.yaml.
- [ ] Roll back to an earlier revision.
- [ ] Create your own Helm Chart.
- [ ] Understand Chart.yaml and values.yaml.
- [ ] Create Deployment and Service templates.
- [ ] Use if, range, and with.
- [ ] Use _helpers.tpl.
- [ ] Package your chart.
- [ ] Deploy a chart using Jenkins.

---

**Previous:** Module 13 - Ingress & Advanced Networking

**Next:** Module 15 - Monitoring & Logging

