
# Module 09: ConfigMaps & Secrets

**Level:** Intermediate  
**Objective:** Learn how to manage application configuration and sensitive information in Kubernetes.

---

# 9.1 What are ConfigMaps?

A ConfigMap is a Kubernetes object used to store **non-sensitive configuration data**.

For example, suppose you have a Java Spring Boot application running inside a Kubernetes Pod.

Your application needs:
- Application environment (production or development)
- Log level (info, debug, error)
- Database hostname
- Application port

You could directly write these values inside your application or Docker image.

But this creates a problem.

If you want to change the database hostname, you may need to rebuild the Docker image.

**Solution: ConfigMap**

A ConfigMap stores configuration separately from your application.

Your application can read these values from the ConfigMap without rebuilding its Docker image.

### Real-world example

Imagine your application has these configurations:

```text
APP_ENV=production
LOG_LEVEL=info
MAX_CONNECTIONS=100
```

Instead of writing these values inside your application, Kubernetes stores them in a ConfigMap.

Your Pod can then access these values.

## 9.1.1 Creating a ConfigMap

There are three common ways to create a ConfigMap.

### Method 1: Using literal values

```bash
kubectl create configmap app-config \
  --from-literal=APP_ENV=production \
  --from-literal=LOG_LEVEL=info \
  --from-literal=MAX_CONNECTIONS=100
```

Explanation:

- `kubectl create configmap`: Creates a ConfigMap.
- `app-config`: Name of the ConfigMap.
- `--from-literal`: Adds a key-value pair.

### Method 2: Creating from a file

Suppose you have a file called `nginx.conf`.

```bash
kubectl create configmap nginx-config \
  --from-file=nginx.conf
```

Kubernetes reads the file and stores its contents inside the ConfigMap.

You can also create a ConfigMap from an entire directory:

```bash
kubectl create configmap app-config \
  --from-file=config-dir/
```

### Method 3: Creating from an environment file

Create a file called `app.env`.

```env
APP_ENV=production
LOG_LEVEL=info
MAX_CONNECTIONS=100
```

Now create the ConfigMap:

```bash
kubectl create configmap app-config \
  --from-env-file=app.env
```

Kubernetes reads the environment variables and stores them as key-value pairs.

## 9.1.2 Creating a ConfigMap using YAML

You can also create a ConfigMap using a YAML manifest.

File: `configmap.yaml`

```yaml
apiVersion: v1
kind: ConfigMap

metadata:
  name: app-config

data:
  APP_ENV: "production"
  LOG_LEVEL: "info"
  MAX_CONNECTIONS: "100"
```

Explanation:

- `apiVersion: v1`: Kubernetes API version.
- `kind: ConfigMap`: Specifies the resource type.
- `metadata.name`: Name of the ConfigMap.
- `data`: Contains configuration key-value pairs.

Create the ConfigMap:

```bash
kubectl apply -f configmap.yaml
```

Check the ConfigMap:

```bash
kubectl get configmaps
```

See its complete configuration:

```bash
kubectl describe configmap app-config
```

---

## 9.1.3 How to use ConfigMaps inside Pods

Creating a ConfigMap is not enough.

Your application must access it.

There are three common methods.

### Method 1: Using a single environment variable

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: config-pod

spec:
  containers:
    - name: app
      image: nginx

      env:
        - name: APP_ENV
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: APP_ENV
```

Explanation:

- `env`: Defines an environment variable.
- `name: APP_ENV`: Environment variable name inside the container.
- `configMapKeyRef`: Tells Kubernetes to read a value from a ConfigMap.
- `name: app-config`: ConfigMap name.
- `key: APP_ENV`: Key whose value we want.

Inside the container, you can access it using:

```bash
echo $APP_ENV
```

Output:

```text
production
```

### Method 2: Load all ConfigMap values as environment variables

Instead of defining every environment variable separately, use `envFrom`.

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: config-pod

spec:
  containers:
    - name: app
      image: nginx

      envFrom:
        - configMapRef:
            name: app-config
```

Now all keys from `app-config` become environment variables inside the container.

For example:

```bash
echo $APP_ENV
echo $LOG_LEVEL
echo $MAX_CONNECTIONS
```

### Method 3: Mount ConfigMap as a Volume

Sometimes an application needs a configuration file instead of environment variables.

For example:
- Nginx needs `nginx.conf`.
- Applications may need `application.properties`.
- Other applications may need `config.json`.

You can mount a ConfigMap as a volume.

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: nginx-pod

spec:
  containers:
    - name: nginx
      image: nginx

      volumeMounts:
        - name: config-volume
          mountPath: /etc/nginx/custom

  volumes:
    - name: config-volume
      configMap:
        name: nginx-config
```

Explanation:

1. Kubernetes finds the `nginx-config` ConfigMap.
2. It creates a volume from its data.
3. It mounts that volume inside the container.
4. The application can read the configuration files.

**Important:** When mounting a ConfigMap as a volume, each ConfigMap key normally becomes a file.

---

# 9.2 What are Secrets?

A Secret is a Kubernetes object used to store **sensitive information**.

For example:

- Database passwords
- API tokens
- SSH credentials
- TLS certificates
- Docker registry credentials

Imagine your application connects to an AWS RDS database.

It requires:

```text
DB_USERNAME=admin
DB_PASSWORD=MyPassword123
```

You should not store these credentials directly inside your application code or GitHub repository.

**Solution: Kubernetes Secret**

A Secret stores sensitive information separately from your application.

Your Pod can access the credentials when required.

### Important: Is Secret data encrypted?

By default, Kubernetes Secret data is Base64-encoded.

Base64 is an encoding mechanism, NOT encryption.

Anyone who can access the encoded value can decode it.

Example:

```bash
echo -n "admin" | base64
```

Output:

```text
YWRtaW4=
```

Decode it:

```bash
echo -n "YWRtaW4=" | base64 --decode
```

Output:

```text
admin
```

Therefore, Base64 does not provide real security.

---

## 9.2.1 Creating Secrets

There are different ways to create Kubernetes Secrets.

### Method 1: Using literal values

```bash
kubectl create secret generic db-credentials \
  --from-literal=username=admin \
  --from-literal=password='MyPassword123'
```

Explanation:

- `create secret`: Creates a Secret.
- `generic`: Creates a generic Secret (Opaque).
- `db-credentials`: Secret name.
- `--from-literal`: Adds a key-value pair.

Check the Secret:

```bash
kubectl get secrets
```

Describe it:

```bash
kubectl describe secret db-credentials
```

Note: The describe command does not display the actual Secret values.

### Method 2: Creating a Secret from a file

Suppose you have:

```text
server.crt
server.key
```

Create a Secret:

```bash
kubectl create secret generic tls-secret \
  --from-file=tls.crt=server.crt \
  --from-file=tls.key=server.key
```

Kubernetes reads the files and stores their contents in the Secret.

### Method 3: Creating a TLS Secret

Kubernetes provides a special command for TLS certificates.

```bash
kubectl create secret tls my-tls-secret \
  --cert=server.crt \
  --key=server.key
```

This creates a Secret of type:

```text
kubernetes.io/tls
```

It is commonly used for HTTPS configuration.

### Method 4: Creating a Docker Registry Secret

Suppose your private Docker image is stored in Docker Hub.

Kubernetes needs authentication to download the image.

Create a registry Secret:

```bash
kubectl create secret docker-registry regcred \
  --docker-server=https://index.docker.io/v1/ \
  --docker-username=myuser \
  --docker-password=mypassword
```

This Secret stores Docker registry authentication information.

---

## 9.2.2 Creating a Secret using YAML

File: `secret.yaml`

```yaml
apiVersion: v1
kind: Secret

metadata:
  name: db-credentials

type: Opaque

stringData:
  username: admin
  password: MyPassword123
```

Explanation:

- `kind: Secret`: Creates a Kubernetes Secret.
- `type: Opaque`: Generic Secret type.
- `stringData`: Allows you to provide plain-text values in the YAML file.

Kubernetes converts `stringData` values into the encoded Secret data when processing the manifest.

Create it:

```bash
kubectl apply -f secret.yaml
```

**Important:** Do not commit this file containing real passwords to GitHub.

For production, use a secure secret management solution.

---

## 9.2.3 Secret Types

Kubernetes supports different Secret types.

| Secret Type | Purpose |
|---|---|
| Opaque | General-purpose Secret |
| kubernetes.io/tls | Stores TLS certificates and private keys |
| kubernetes.io/dockerconfigjson | Stores Docker registry credentials |
| kubernetes.io/basic-auth | Stores username and password |
| kubernetes.io/ssh-auth | Stores SSH authentication data |
| kubernetes.io/service-account-token | Stores ServiceAccount token data |

**Most commonly used:** Opaque, TLS and Docker registry Secrets.

---

## 9.2.4 Using Secrets inside Pods

There are two common ways to access Secrets inside a Pod.

### Method 1: Using Environment Variables

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: secret-pod

spec:
  containers:
    - name: app
      image: nginx

      env:
        - name: DB_USERNAME
          valueFrom:
            secretKeyRef:
              name: db-credentials
              key: username

        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: db-credentials
              key: password
```

Explanation:

- `secretKeyRef`: Reads a particular key from a Secret.
- `name: db-credentials`: Secret name.
- `key: password`: Secret key.
- `DB_PASSWORD`: Environment variable inside the container.

Inside the container:

```bash
echo $DB_USERNAME
echo $DB_PASSWORD
```

### Method 2: Mount Secret as a Volume

Sometimes applications need credentials as files.

You can mount a Secret as a volume.

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: secret-pod

spec:
  containers:
    - name: app
      image: nginx

      volumeMounts:
        - name: secret-volume
          mountPath: /etc/secrets
          readOnly: true

  volumes:
    - name: secret-volume
      secret:
        secretName: db-credentials
        defaultMode: 0400
```

Inside the container:

```bash
ls /etc/secrets
```

Output:

```text
password
username
```

Read the password:

```bash
cat /etc/secrets/password
```

Explanation:

- `secretName`: Name of the Secret.
- `mountPath`: Directory where Secret files are available.
- `readOnly: true`: Prevents the container from modifying the mounted files.
- `defaultMode: 0400`: Owner can read the files; group and others cannot.

### Method 3: Using imagePullSecrets

If your Docker image is stored in a private registry, Kubernetes needs credentials to pull it.

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: private-app

spec:
  imagePullSecrets:
    - name: regcred

  containers:
    - name: app
      image: myprivateuser/my-private-image:latest
```

Here, `regcred` is the Docker registry Secret.

Kubernetes uses it to authenticate with the registry when pulling the image.

---

# 9.3 ConfigMap vs Secret

Both ConfigMaps and Secrets store configuration data, but they serve different purposes.

| Feature | ConfigMap | Secret |
|---|---|---|
| Purpose | Non-sensitive data | Sensitive data |
| Example | App environment, log level | Password, API token |
| Default representation | Plain text | Base64 encoded |
| Size limit | 1 MiB | 1 MiB |
| Encryption at rest | Not provided by default | Not provided by default |
| Mounted as volume | Yes | Yes |
| Environment variables | Yes | Yes |

Remember:

**ConfigMap = Normal configuration**

**Secret = Sensitive configuration**

---

# 9.4 How to Secure Kubernetes Secrets

Kubernetes Secrets are not automatically secure just because they are called Secrets.

By default, their data is Base64-encoded and may be stored unencrypted in etcd.

etcd is the database Kubernetes uses to store cluster information.

Here are important ways to protect Secrets.

## 1. Enable Encryption at Rest

Encryption at rest means encrypting Secret data when it is stored in etcd.

Kubernetes supports API Server encryption configuration.

Example configuration:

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
              secret: <base64-encoded-32-byte-key>
      - identity: {}
```

Important:

- This is an illustrative configuration.
- Replace the placeholder with a securely generated encryption key.
- Configure the API Server with the appropriate encryption provider configuration.
- Existing Secrets must be rewritten to ensure they are encrypted with the new configuration.

For production, use a properly managed encryption key and follow your Kubernetes distribution's documentation.

## 2. Use RBAC

RBAC stands for Role-Based Access Control.

It controls who can access Kubernetes resources.

For example:

- Developer A can view Pods.
- Developer B can deploy applications.
- Only authorized administrators can access database Secrets.

Restrict access to Secrets using Kubernetes Roles and RoleBindings.

## 3. Use External Secret Managers

In production environments, organizations often use external secret management services.

Examples:

| Tool | Purpose |
|---|---|
| HashiCorp Vault | Securely store and manage secrets |
| AWS Secrets Manager | Manage application credentials on AWS |
| Azure Key Vault | Store passwords, keys and certificates |
| Google Secret Manager | Manage secrets on Google Cloud |

These tools help manage credentials securely outside application code.

## 4. Use Sealed Secrets

Sealed Secrets is useful in GitOps workflows.

Problem:

You want to store Kubernetes configuration in GitHub, but you cannot commit plain-text passwords.

Solution:

Sealed Secrets encrypts Secret data so that you can safely store the encrypted SealedSecret resource in Git.

Only the appropriate controller with the matching private key can decrypt it.

**Important:** Sealed Secrets does not replace RBAC or encryption at rest.

---

# 9.5 Hot Reloading: What Happens When Configuration Changes?

Suppose your application is running with:

```text
LOG_LEVEL=info
```

Now you change the ConfigMap:

```text
LOG_LEVEL=debug
```

Will your running application automatically receive the new value?

It depends on how you used the ConfigMap.

### Case 1: ConfigMap mounted as a Volume

Kubernetes updates the mounted files eventually after the ConfigMap changes.

The update is not necessarily immediate. It depends on the kubelet sync period and cache propagation.

### Case 2: ConfigMap used as Environment Variables

Environment variables do not automatically update when the ConfigMap changes.

You must restart the Pod to load the new values.

### Case 3: Secret mounted as a Volume

Mounted Secret files are also updated eventually.

However, the application must reload or reread the files to use the new values.

### How to restart a Deployment?

```bash
kubectl rollout restart deployment/my-app
```

Check the rollout:

```bash
kubectl rollout status deployment/my-app
```

**Important:** A ConfigMap or Secret mounted using `subPath` does not receive automatic updates.

---

# 9.6 Practical Kubernetes Commands

These commands are useful in daily DevOps work.

### ConfigMap commands

```bash
# List ConfigMaps
kubectl get configmaps

# Describe a ConfigMap
kubectl describe configmap app-config

# View ConfigMap YAML
kubectl get configmap app-config -o yaml

# Delete ConfigMap
kubectl delete configmap app-config
```

### Secret commands

```bash
# List Secrets
kubectl get secrets

# Describe Secret
kubectl describe secret db-credentials

# View Secret YAML (contains encoded values)
kubectl get secret db-credentials -o yaml

# Decode a Secret value
kubectl get secret db-credentials \
  -o jsonpath='{.data.password}' | base64 --decode

# Delete Secret
kubectl delete secret db-credentials
```

**Security warning:** Avoid displaying or decoding real production passwords in shared terminals, logs or screenshots.

---

# 9.7 Real-World DevOps Scenario

Imagine you are deploying a Java Spring Boot application on AWS EKS.

Your application needs:

- Database hostname
- Database username
- Database password
- Application environment
- Log level

You can separate these values as follows:

**ConfigMap:**

```text
APP_ENV=production
LOG_LEVEL=info
DB_HOST=mydb.example.amazonaws.com
```

**Secret:**

```text
DB_USERNAME=admin
DB_PASSWORD=MySecurePassword
```

**Application Pod:**

The Pod gets normal configuration from the ConfigMap and sensitive credentials from the Secret.

Your Java application reads these values through environment variables.

This approach provides:

1. Separation of configuration from application code.
2. No need to rebuild Docker images for configuration changes.
3. Better management of sensitive credentials.
4. Easier deployment across development, testing and production environments.

In AWS production environments, you can also integrate AWS Secrets Manager with EKS using the Secrets Store CSI Driver or External Secrets Operator.

---

# 9.8 Interview Questions

**Q1. What is a ConfigMap in Kubernetes?**

A ConfigMap stores non-sensitive configuration data as key-value pairs. Pods can access this information through environment variables or mounted volumes.

**Q2. What is a Secret in Kubernetes?**

A Secret stores sensitive information such as passwords, tokens and certificates.

**Q3. What is the difference between ConfigMap and Secret?**

ConfigMap is used for normal configuration, while Secret is used for sensitive information. Secret data is Base64-encoded by default, but Base64 is not encryption.

**Q4. Is Kubernetes Secret encrypted by default?**

No. Secret data is not encrypted at rest by default in etcd. Encryption at rest must be configured.

**Q5. What is Base64 encoding?**

Base64 converts data into a different text representation. It is encoding, not encryption.

**Q6. How can you use ConfigMaps inside a Pod?**

Using:
- `configMapKeyRef`
- `configMapRef`
- ConfigMap volume mounts

**Q7. How can you use Secrets inside a Pod?**

Using:
- `secretKeyRef`
- `secret` volume mounts
- `imagePullSecrets` for private image registries

**Q8. What happens when a ConfigMap changes?**

Mounted ConfigMap files are eventually updated, but environment variables are not updated automatically. The application may need to reload its configuration or the Pod may need restarting.

**Q9. What is RBAC?**

RBAC stands for Role-Based Access Control. It controls which users or service accounts can access Kubernetes resources.

**Q10. Can we store passwords in ConfigMaps?**

Technically yes, but it is not recommended. Sensitive information should be stored in Secrets or an appropriate external secret manager.

---

# 9.9 Quick Revision

| Concept | Remember |
|---|---|
| ConfigMap | Stores normal configuration |
| Secret | Stores sensitive information |
| Base64 | Encoding, not encryption |
| Opaque | Generic Secret type |
| env | Loads individual environment variables |
| envFrom | Loads all keys as environment variables |
| configMapKeyRef | Reads one ConfigMap key |
| secretKeyRef | Reads one Secret key |
| volumeMounts | Mounts configuration or credentials as files |
| imagePullSecrets | Authenticates private image pulls |
| RBAC | Controls resource access |
| etcd | Stores Kubernetes cluster data |
| Encryption at Rest | Encrypts data stored in etcd |
| Sealed Secrets | Encrypts Kubernetes Secrets for GitOps |
| rollout restart | Restarts Pods managed by a Deployment |

---

**Previous:** Module 08 - Storage & Volumes

**Next:** Module 10 - Namespaces & Resources

