
# Module 12: RBAC, Security & Policies

> **Level:** Advanced  
> **Objective:** Learn how to secure a Kubernetes cluster using RBAC, ServiceAccounts, Pod Security Standards, Security Contexts, Network Policies, and OPA Gatekeeper.

---

# 12.1 Authentication in Kubernetes

## What is Authentication?

Authentication means **verifying who you are**.

Before someone can access the Kubernetes API Server, Kubernetes needs to identify that person or application.

For example:

- A DevOps engineer wants to access the cluster.
- A Jenkins pipeline wants to deploy an application.
- A Pod wants to communicate with the Kubernetes API Server.

Kubernetes needs to identify each of them.

### Authentication Methods

| Method | Meaning | Example |
|---|---|---|
| X.509 Client Certificates | Identity using certificates | Admin accessing a kubeadm cluster |
| Bearer Tokens | Identity using tokens | ServiceAccount |
| OIDC | Login using an external identity provider | Microsoft Entra ID, Google, Okta |
| Webhook | External service verifies identity | Custom authentication service |

### Simple Example

Imagine you are logging into your company's application.

1. You enter your username and password.
2. The application verifies your identity.
3. It identifies who you are.

This is authentication.

**Important:** Authentication answers:

- Who are you?

Authorization answers:

- What are you allowed to do?

---

# 12.2 RBAC (Role-Based Access Control)

## What is RBAC?

RBAC controls **who can perform which actions on Kubernetes resources**.

For example:

Imagine your Kubernetes cluster has three teams:

- Developers
- DevOps
- Monitoring

You want:

- Developers to view Pods and Deployments.
- DevOps to create and delete resources.
- Monitoring to view metrics-related resources.

You should not give everyone full cluster administrator access.

This is where RBAC is useful.

## RBAC has four main components

### 1. Subject

The person or application that needs permission.

Examples:

- User
- Group
- ServiceAccount

### 2. Role

Defines which actions are allowed on resources inside a namespace.

### 3. ClusterRole

Defines permissions that can be used across the cluster.

It can grant access to cluster-scoped resources or namespaced resources across namespaces when bound appropriately.

### 4. RoleBinding / ClusterRoleBinding

Connects a subject to a Role or ClusterRole.

### Understand the flow

```text
User / Group / ServiceAccount
              |
              v
        RoleBinding
              |
              v
            Role
              |
              v
       Kubernetes API
              |
              v
       Allowed Actions
```

Remember:

- Role = Permissions inside a namespace.
- ClusterRole = Reusable permissions at cluster level.
- RoleBinding = Gives permissions within a namespace.
- ClusterRoleBinding = Gives permissions across the cluster.

---

## 12.2.1 Role

A Role defines permissions inside one namespace.

### Example: Allow developers to view Pods

Create a file named `pod-reader-role.yaml`.

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role

metadata:
  name: pod-reader
  namespace: dev

rules:
  - apiGroups: [""]
    resources:
      - pods
      - pods/log
    verbs:
      - get
      - list
      - watch

  - apiGroups: ["apps"]
    resources:
      - deployments
    verbs:
      - get
      - list
```

### Explanation

| Field | Meaning |
|---|---|
| kind: Role | Creates a namespace-level Role |
| name: pod-reader | Name of the Role |
| namespace: dev | Role belongs to dev namespace |
| apiGroups: [""] | Core Kubernetes API group |
| resources | Resources the user can access |
| verbs | Actions the user can perform |

### What does `apiGroups: [""]` mean?

Kubernetes resources belong to different API groups.

Examples:

| Resource | API Group |
|---|---|
| Pods | Core group: `""` |
| Services | Core group: `""` |
| ConfigMaps | Core group: `""` |
| Deployments | `apps` |
| Jobs | `batch` |
| Ingress | `networking.k8s.io` |

### Create the Role

```bash
kubectl apply -f pod-reader-role.yaml
```

Check it:

```bash
kubectl get roles -n dev
```

Describe it:

```bash
kubectl describe role pod-reader -n dev
```

---

## 12.2.2 ClusterRole

A ClusterRole defines permissions that can be used across namespaces or for cluster-scoped resources.

Example: Allow the operations team to view Nodes.

Create `node-reader-role.yaml`.

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole

metadata:
  name: node-reader

rules:
  - apiGroups: [""]
    resources:
      - nodes
      - persistentvolumes
      - namespaces
    verbs:
      - get
      - list
      - watch
```

Apply:

```bash
kubectl apply -f node-reader-role.yaml
```

Check:

```bash
kubectl get clusterroles
```

**Important difference:**

A Role is always namespace-scoped.

A ClusterRole is cluster-scoped, but it can also describe permissions for namespaced resources.

---

## 12.2.3 RoleBinding

A RoleBinding connects a Role or ClusterRole to a user, group, or ServiceAccount.

Example:

Give the developers group permission to view Pods in the `dev` namespace.

Create `pod-reader-binding.yaml`.

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding

metadata:
  name: pod-reader-binding
  namespace: dev

subjects:
  - kind: Group
    name: developers
    apiGroup: rbac.authorization.k8s.io

  - kind: User
    name: jane
    apiGroup: rbac.authorization.k8s.io

  - kind: ServiceAccount
    name: app-sa
    namespace: dev

roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

Apply:

```bash
kubectl apply -f pod-reader-binding.yaml
```

### Understand this example

The RoleBinding connects:

- User: jane
- Group: developers
- ServiceAccount: app-sa

To:

- Role: pod-reader

All three subjects receive the permissions defined in that Role within the `dev` namespace.

**Important:** A RoleBinding can also reference a ClusterRole. In that case, the permissions are still limited to the RoleBinding's namespace.

---

## 12.2.4 ClusterRoleBinding

ClusterRoleBinding gives ClusterRole permissions across the cluster.

Example:

Allow the operations team to view Nodes everywhere in the cluster.

Create `node-reader-binding.yaml`.

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding

metadata:
  name: node-reader-binding

subjects:
  - kind: Group
    name: ops-team
    apiGroup: rbac.authorization.k8s.io

roleRef:
  kind: ClusterRole
  name: node-reader
  apiGroup: rbac.authorization.k8s.io
```

Apply:

```bash
kubectl apply -f node-reader-binding.yaml
```

Now the `ops-team` group gets the permissions defined in `node-reader` across the cluster.

---

## 12.2.5 RBAC Verbs

Verbs define what actions a subject can perform.

| Verb | Meaning |
|---|---|
| get | Read one resource |
| list | List resources |
| watch | Watch resource changes |
| create | Create resources |
| update | Update an entire resource |
| patch | Partially update a resource |
| delete | Delete a resource |
| deletecollection | Delete multiple resources |

### Example

```yaml
verbs:
  - get
  - list
  - watch
```

This means the user can view resources but cannot create, update, or delete them.

### Important security concept

Avoid giving users unnecessary permissions.

For example:

```yaml
verbs: ["*"]
resources: ["*"]
```

This grants very broad permissions.

Use the **Principle of Least Privilege**:

Give users and applications only the permissions they actually need.

---

## 12.2.6 RBAC Commands

Check whether your current identity can create Pods:

```bash
kubectl auth can-i create pods
```

Check permissions in a namespace:

```bash
kubectl auth can-i delete deployments -n dev
```

Check all permissions:

```bash
kubectl auth can-i '*' '*'
```

Check permissions as another user:

```bash
kubectl auth can-i list pods --as=jane -n dev
```

Check permissions as a ServiceAccount:

```bash
kubectl auth can-i list pods \
  --as=system:serviceaccount:dev:app-sa \
  -n dev
```

Check all permissions of a user:

```bash
kubectl auth can-i --list --as=jane -n dev
```

**Note:** Impersonation requires your own identity to have the necessary impersonation permissions.

---

# 12.3 ServiceAccounts

## What is a ServiceAccount?

A ServiceAccount provides an identity for an application or Pod running inside Kubernetes.

Think about this situation:

You have a Pod that needs to read information about other Pods through the Kubernetes API.

How will Kubernetes identify this Pod?

It uses a ServiceAccount.

### User vs ServiceAccount

| User | ServiceAccount |
|---|---|
| Usually represents a human or external identity | Represents an application or workload |
| Used by administrators and developers | Used by Pods |
| Often authenticated through certificates or OIDC | Commonly authenticated using ServiceAccount tokens |

## Create a ServiceAccount

Create `service-account.yaml`.

```yaml
apiVersion: v1
kind: ServiceAccount

metadata:
  name: app-sa
  namespace: dev

automountServiceAccountToken: false
```

Apply:

```bash
kubectl apply -f service-account.yaml
```

Check:

```bash
kubectl get serviceaccounts -n dev
```

### What does automountServiceAccountToken mean?

By default, Kubernetes can automatically mount a ServiceAccount token into a Pod.

This token allows the Pod to authenticate with the Kubernetes API Server.

If you set:

```yaml
automountServiceAccountToken: false
```

Kubernetes does not automatically mount the token into Pods using that ServiceAccount.

This is useful when an application does not need Kubernetes API access.

## Use ServiceAccount in a Pod

Create `app-pod.yaml`.

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: app-pod
  namespace: dev

spec:
  serviceAccountName: app-sa

  containers:
    - name: nginx
      image: nginx:latest
```

Apply:

```bash
kubectl apply -f app-pod.yaml
```

**Important:** The ServiceAccount's `automountServiceAccountToken: false` setting prevents automatic mounting here. Setting `true` at Pod level can override that setting.

## Generate a ServiceAccount Token

```bash
kubectl create token app-sa -n dev
```

Generate a token with a requested duration:

```bash
kubectl create token app-sa -n dev --duration=1h
```

This command generates a time-limited token. It does not create a permanent token Secret.

### Real-world example

Imagine a Jenkins deployment pipeline that needs to deploy applications to Kubernetes.

You can:

1. Create a ServiceAccount for Jenkins.
2. Create a Role with only the required deployment permissions.
3. Create a RoleBinding connecting the ServiceAccount to that Role.
4. Configure Jenkins to authenticate using an appropriate token or identity integration.

Avoid using the cluster-admin account for application deployments.

---

# 12.4 Pod Security Standards (PSS)

## What are Pod Security Standards?

Pod Security Standards define security rules that Kubernetes Pods should follow.

They help prevent insecure containers from running inside your cluster.

For example:

- Running containers as root.
- Using privileged containers.
- Accessing the host filesystem unnecessarily.
- Using dangerous Linux capabilities.

### What was PodSecurityPolicy?

PodSecurityPolicy (PSP) was an older Kubernetes security mechanism.

It was deprecated and removed in Kubernetes 1.25.

Pod Security Admission (PSA) is the built-in replacement mechanism used to enforce Pod Security Standards.

## Three Pod Security Levels

| Level | Meaning | Usage |
|---|---|---|
| Privileged | No restrictions from the standard | Special system workloads |
| Baseline | Prevents known privilege escalation risks | General workloads |
| Restricted | Applies strong security requirements | Production applications |

### 1. Privileged

Allows almost all configurations.

Use only when required by trusted system-level workloads.

### 2. Baseline

Blocks many known risky configurations.

It provides basic protection without enforcing all Restricted requirements.

### 3. Restricted

The strictest standard.

It requires workloads to follow stronger security practices, such as:

- Running as non-root.
- Disabling privilege escalation.
- Using an approved seccomp profile.
- Dropping unnecessary Linux capabilities.

For production applications, Restricted is a good security target, but test application compatibility first.

## Enforcement Modes

Kubernetes supports three modes:

| Mode | Meaning |
|---|---|
| enforce | Reject Pods that violate the selected level |
| audit | Allow Pods but record violations in audit logs |
| warn | Allow Pods but show warnings to users |

## Apply Pod Security Standards

Create `production-namespace.yaml`.

```yaml
apiVersion: v1
kind: Namespace

metadata:
  name: production

  labels:
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/enforce-version: latest

    pod-security.kubernetes.io/audit: restricted
    pod-security.kubernetes.io/audit-version: latest

    pod-security.kubernetes.io/warn: restricted
    pod-security.kubernetes.io/warn-version: latest
```

Apply:

```bash
kubectl apply -f production-namespace.yaml
```

Now Kubernetes checks Pods created in the `production` namespace against the Restricted standard.

### Test it

Try creating a Pod that runs as root or violates Restricted requirements.

Kubernetes should reject it when the enforce policy is active.

**Important:** The `latest` version follows the latest supported policy version. In production, consider pinning a specific Kubernetes policy version so that a cluster upgrade does not unexpectedly change policy behavior.

---

# 12.5 Security Context

## What is a Security Context?

A Security Context defines security settings for a Pod or an individual container.

It controls things like:

- Which Linux user runs the application.
- Whether the container can run as root.
- Whether the filesystem is read-only.
- Which Linux capabilities are allowed.
- Which seccomp profile is used.

There are two levels:

1. Pod-level Security Context.
2. Container-level Security Context.

## Example

Create `secure-pod.yaml`.

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: secure-app

spec:
  securityContext:
    runAsUser: 1000
    runAsGroup: 3000
    runAsNonRoot: true
    fsGroup: 2000

    seccompProfile:
      type: RuntimeDefault

  containers:
    - name: app
      image: nginxinc/nginx-unprivileged:latest

      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true

        capabilities:
          drop:
            - ALL
```

### Explanation

| Field | Meaning |
|---|---|
| runAsUser: 1000 | Run the process using Linux user ID 1000 |
| runAsGroup: 3000 | Use Linux group ID 3000 |
| runAsNonRoot: true | Prevent running as root |
| fsGroup: 2000 | Set the group ownership used for supported mounted volumes |
| seccompProfile | Controls allowed system calls |
| RuntimeDefault | Uses the container runtime's default seccomp profile |
| allowPrivilegeEscalation: false | Prevents gaining additional privileges |
| readOnlyRootFilesystem: true | Makes the container's root filesystem read-only |
| capabilities.drop: ALL | Removes all Linux capabilities |

### Why use readOnlyRootFilesystem?

If an attacker compromises your application, a read-only root filesystem makes it harder to modify files inside the container.

However, some applications need temporary writable directories.

You can provide a writable `emptyDir` volume for those locations.

Example:

```yaml
volumes:
  - name: tmp
    emptyDir: {}

containers:
  - name: app
    image: nginxinc/nginx-unprivileged:latest

    volumeMounts:
      - name: tmp
        mountPath: /tmp
```

**Important:** This is a separate Pod specification example. When using a read-only root filesystem, identify all directories your application needs to write to and mount suitable writable volumes.

Also, test the container image's user and filesystem requirements before applying these settings in production.

---

# 12.6 Network Policies

## What is a NetworkPolicy?

A NetworkPolicy controls network communication between Pods and other network endpoints.

For example:

Imagine your application has three components:

```text
Frontend
   |
   v
Backend
   |
   v
Database
```

You want:

- Frontend to communicate with Backend.
- Backend to communicate with Database.
- Frontend should NOT communicate directly with Database.

NetworkPolicies help enforce these rules.

### Default Deny Principle

A common security approach is:

1. Block traffic by default.
2. Allow only required communication.

Example:

```text
Frontend ---> Backend ---> Database

Frontend ---X---> Database
```

**Important:** NetworkPolicies work only if your Kubernetes networking plugin supports them.

Refer to Module 07 for detailed NetworkPolicy YAML examples.

---

# 12.7 Secrets Encryption at Rest

## What is Encryption at Rest?

Kubernetes Secrets store sensitive information such as:

- Database passwords.
- API keys.
- Application credentials.
- TLS private keys.

By default, Kubernetes Secret values are Base64 encoded.

Base64 is NOT encryption.

Anyone who can read the Secret can decode its Base64 value.

### What is Encryption at Rest?

Encryption at rest means encrypting sensitive data before it is stored in the cluster's persistent storage, such as etcd.

This helps protect Secret data if someone gains unauthorized access to the storage.

## Encryption Configuration

For a self-managed Kubernetes control plane, an EncryptionConfiguration can be configured for the API Server.

Example:

```yaml
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration

resources:
  - resources:
      - secrets

    providers:
      - aescbc:
          keys:
            - name: key1
              secret: <BASE64_ENCODED_32_BYTE_KEY>

      - identity: {}
```

### Explanation

| Field | Meaning |
|---|---|
| resources | Kubernetes resources to encrypt |
| secrets | Encrypt Kubernetes Secrets |
| aescbc | Encryption provider |
| keys | Encryption keys |
| identity | Reads data without encryption |

### Configure the API Server

The API Server must be configured with the encryption configuration file.

For a self-managed control plane, its arguments include:

```bash
--encryption-provider-config=/etc/kubernetes/enc/enc.yaml
```

The file must also be available inside the API Server environment.

### Important security points

- Generate encryption keys securely.
- Never commit encryption keys to GitHub.
- Protect the configuration file.
- Back up encryption keys securely.
- Plan key rotation.
- Re-encrypt existing data after enabling encryption.

The `identity` provider is included as a fallback in this example. New writes use the first provider, but older unencrypted data can still be read. Remove the fallback only after all existing data has been safely migrated and verified.

**Managed Kubernetes note:**

On services such as Amazon EKS and Azure AKS, control-plane configuration is managed by the cloud provider. Use the provider's supported encryption features instead of manually editing the API Server configuration.

---

# 12.8 OPA Gatekeeper (Policy Engine)

## What is OPA?

OPA stands for Open Policy Agent.

It is a policy engine that helps organizations define and enforce rules across applications and infrastructure.

OPA uses a policy language called Rego.

## What is Gatekeeper?

OPA Gatekeeper integrates OPA with Kubernetes.

It allows administrators to enforce custom rules when users create or update Kubernetes resources.

### Real-world example

Imagine your organization has a rule:

Every Kubernetes Namespace must contain these labels:

- team
- environment

If a developer creates a Namespace without these labels, Kubernetes should reject it.

Gatekeeper can enforce this rule.

## Two Important Gatekeeper Components

### 1. ConstraintTemplate

Defines:

- The policy logic.
- The Rego code.
- The parameters that the policy accepts.
- The custom Constraint resource type.

### 2. Constraint

Uses the ConstraintTemplate and provides the actual policy configuration.

Think of it this way:

```text
ConstraintTemplate
       |
       v
 Defines the policy
       |
       v
Constraint
       |
       v
 Supplies required values
       |
       v
Gatekeeper checks resources
       |
       v
Allow or Reject
```

## Example: Require Namespace Labels

### Step 1: ConstraintTemplate

Create `required-labels-template.yaml`.

```yaml
apiVersion: templates.gatekeeper.sh/v1
kind: ConstraintTemplate

metadata:
  name: k8srequiredlabels

spec:
  crd:
    spec:
      names:
        kind: K8sRequiredLabels

      validation:
        openAPIV3Schema:
          type: object
          properties:
            labels:
              type: array
              items:
                type: string

  targets:
    - target: admission.k8s.gatekeeper.sh

      rego: |
        package k8srequiredlabels

        violation[{"msg": msg}] {
          provided := {label | input.review.object.metadata.labels[label]}
          required := {label | label := input.parameters.labels[_]}
          missing := required - provided

          count(missing) > 0

          msg := sprintf("Missing labels: %v", [missing])
        }
```

### Step 2: Constraint

Create `required-labels-constraint.yaml`.

```yaml
apiVersion: constraints.gatekeeper.sh/v1beta1
kind: K8sRequiredLabels

metadata:
  name: require-team-label

spec:
  match:
    kinds:
      - apiGroups: [""]
        kinds:
          - Namespace

  parameters:
    labels:
      - team
      - environment
```

### Step 3: Apply the policy

First, install Gatekeeper in your cluster using its official installation instructions.

Then apply the template:

```bash
kubectl apply -f required-labels-template.yaml
```

Wait until the custom Constraint type is available:

```bash
kubectl get crd k8srequiredlabels.constraints.gatekeeper.sh
```

Apply the Constraint:

```bash
kubectl apply -f required-labels-constraint.yaml
```

### Step 4: Test the policy

Try creating a Namespace without the required labels.

```yaml
apiVersion: v1
kind: Namespace

metadata:
  name: test-namespace
```

Apply:

```bash
kubectl apply -f test-namespace.yaml
```

Gatekeeper should reject it because the required labels are missing.

Now try:

```yaml
apiVersion: v1
kind: Namespace

metadata:
  name: test-namespace

  labels:
    team: devops
    environment: testing
```

This Namespace satisfies the required-label policy.

**Important:** Gatekeeper must be installed and its admission webhook must be working for these admission checks to happen.

---

# 12.9 Kubernetes Security Best Practices

Use this checklist when securing a production cluster.

## Access Control

- [ ] Enable and use RBAC.
- [ ] Follow the Principle of Least Privilege.
- [ ] Avoid giving unnecessary cluster-admin permissions.
- [ ] Use separate ServiceAccounts for applications.
- [ ] Disable automatic token mounting when not required.
- [ ] Regularly review RoleBindings and ClusterRoleBindings.

## Container Security

- [ ] Avoid running containers as root.
- [ ] Set `runAsNonRoot: true` where possible.
- [ ] Set `allowPrivilegeEscalation: false`.
- [ ] Use `readOnlyRootFilesystem: true` where possible.
- [ ] Drop unnecessary Linux capabilities.
- [ ] Use seccomp profiles.
- [ ] Prefer trusted and minimal container images.

## Cluster Security

- [ ] Enable Pod Security Standards.
- [ ] Use NetworkPolicies.
- [ ] Encrypt Secrets at rest.
- [ ] Enable Kubernetes audit logging.
- [ ] Regularly update Kubernetes and node components.
- [ ] Secure etcd and API Server access.

## DevSecOps Security

- [ ] Scan images using Trivy or Snyk.
- [ ] Scan source code for vulnerabilities.
- [ ] Avoid storing credentials in GitHub.
- [ ] Use external secret managers such as HashiCorp Vault or AWS Secrets Manager.
- [ ] Rotate credentials and certificates.
- [ ] Enforce policies using OPA Gatekeeper or Kyverno.

---

# 12.10 Important Kubernetes Security Tools

| Tool | Purpose |
|---|---|
| RBAC | Controls access to Kubernetes resources |
| ServiceAccount | Provides identity to Pods |
| Pod Security Standards | Defines security requirements for Pods |
| Security Context | Controls container and Pod security settings |
| NetworkPolicy | Controls network traffic |
| OPA Gatekeeper | Enforces custom Kubernetes policies |
| Kyverno | Kubernetes-native policy engine |
| Trivy | Scans container images and configurations |
| HashiCorp Vault | Manages sensitive credentials |
| AWS Secrets Manager | Stores and manages secrets |
| Falco | Detects suspicious runtime behavior |

---

# 12.11 Practical DevOps Scenario

## Scenario: Secure a Production Kubernetes Cluster

Imagine you are a DevOps engineer managing an EKS cluster.

Your company has three teams:

- Developers
- DevOps
- Monitoring

You need to secure the cluster.

### Step 1: Create Namespaces

```bash
kubectl create namespace dev
kubectl create namespace production
kubectl create namespace monitoring
```

### Step 2: Configure RBAC

- Developers can view resources in the dev namespace.
- DevOps can manage application deployments.
- Monitoring can read the resources required by monitoring tools.

### Step 3: Configure ServiceAccounts

Create dedicated ServiceAccounts for applications and monitoring components.

Give them only the permissions they require.

### Step 4: Apply Pod Security Standards

Apply the Restricted policy to production workloads after testing compatibility.

### Step 5: Configure Security Context

Run application containers as non-root users.

Disable privilege escalation and drop unnecessary capabilities.

### Step 6: Configure NetworkPolicies

Allow only required communication:

```text
Frontend ---> Backend ---> Database
```

Block unnecessary traffic.

### Step 7: Secure Secrets

Use AWS Secrets Manager or another approved secrets manager.

Configure encryption and access permissions.

### Step 8: Add Policy Enforcement

Use Gatekeeper or Kyverno to enforce organizational rules, such as:

- Every workload must have required labels.
- Privileged containers are not allowed.
- Only approved container registries can be used.

### Step 9: Monitor Security

Use audit logs and runtime security tools to detect suspicious activity.

---

# 12.12 Important Interview Questions

### Q1. What is RBAC in Kubernetes?

RBAC stands for Role-Based Access Control.

It controls which users, groups, and ServiceAccounts can perform actions on Kubernetes resources.

### Q2. What is the difference between Role and ClusterRole?

Role provides permissions within a namespace.

ClusterRole defines reusable permissions that can cover cluster-scoped resources or namespaced resources across namespaces.

### Q3. What is the difference between RoleBinding and ClusterRoleBinding?

RoleBinding grants permissions within a particular namespace.

ClusterRoleBinding grants the referenced ClusterRole permissions across the cluster.

### Q4. What is a ServiceAccount?

A ServiceAccount provides an identity to applications and Pods running inside Kubernetes.

### Q5. What is the difference between Authentication and Authorization?

Authentication verifies identity.

Authorization checks what actions that identity is allowed to perform.

### Q6. What are Pod Security Standards?

They define security requirements for Kubernetes Pods.

The three levels are Privileged, Baseline, and Restricted.

### Q7. What replaced PodSecurityPolicy?

PodSecurityPolicy was removed in Kubernetes 1.25.

Pod Security Admission provides built-in enforcement of Pod Security Standards.

### Q8. What is Security Context?

Security Context defines security settings for Pods and containers, such as user IDs, Linux capabilities, filesystem permissions, and seccomp profiles.

### Q9. What is the difference between Pod-level and Container-level Security Context?

Pod-level settings apply to the Pod and are inherited by containers where applicable.

Container-level settings apply to an individual container and can override supported Pod-level settings.

### Q10. Is Base64 encryption?

No.

Base64 is an encoding format. It does not protect sensitive information.

### Q11. What is Encryption at Rest?

It means encrypting stored data, such as Kubernetes Secrets in etcd, so that unauthorized access to the storage does not expose the original data.

### Q12. What is OPA Gatekeeper?

OPA Gatekeeper is a Kubernetes policy enforcement solution.

It uses Rego policies to validate Kubernetes resources.

### Q13. What is the difference between OPA Gatekeeper and RBAC?

RBAC controls who can perform actions.

Gatekeeper checks whether resources follow defined policies.

### Q14. What is the Principle of Least Privilege?

Give users and applications only the permissions they need to perform their tasks.

### Q15. What is the purpose of NetworkPolicy?

NetworkPolicy controls which Pods and network endpoints can communicate with each other, when supported by the network plugin.

---

# 12.13 Quick Revision

| Concept | Remember |
|---|---|
| Authentication | Who are you? |
| Authorization | What can you do? |
| RBAC | Controls access to resources |
| Role | Permissions in one namespace |
| ClusterRole | Reusable cluster-level permissions |
| RoleBinding | Connects subjects to permissions in one namespace |
| ClusterRoleBinding | Grants permissions across the cluster |
| ServiceAccount | Identity for Pods |
| Pod Security Standards | Pod security levels |
| Privileged | Least restrictive |
| Baseline | Basic security |
| Restricted | Strong security |
| Security Context | Controls Pod/container security |
| NetworkPolicy | Controls network traffic |
| Encryption at Rest | Protects stored data |
| OPA Gatekeeper | Enforces custom policies |
| Rego | OPA policy language |
| Least Privilege | Give only required permissions |

---

**Previous:** Module 11 - Scheduling & Node Management

**Next:** Module 13 - Ingress & Networking

