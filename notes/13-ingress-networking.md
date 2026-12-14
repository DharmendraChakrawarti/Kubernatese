
# Module 13: Ingress & Advanced Networking

> **Level:** Advanced  
> **Objective:** Learn how to expose Kubernetes applications to the internet using Ingress, load balancers, HTTPS, Gateway API, and Service Mesh.

---

# 13.1 What is Ingress?

## What is Ingress?

Ingress is a Kubernetes resource that manages external HTTP and HTTPS access to applications running inside a Kubernetes cluster.

In simple words:

**Ingress acts like a traffic manager. It receives incoming HTTP/HTTPS requests and forwards them to the correct Kubernetes Service.**

Imagine you have three applications:

- Frontend
- Backend API
- Admin application

You want users to access all three applications using one external entry point.

Instead of creating a separate LoadBalancer for every application, you can use Ingress.

### Traffic Flow

```text
                  INTERNET
                      |
                      |
                Load Balancer
                      |
                      |
               Ingress Controller
                      |
          +-----------+-----------+
          |           |           |
        /web         /api       /admin
          |           |           |
          v           v           v
      Web Service  API Service  Admin Service
          |           |           |
          v           v           v
        Pods        Pods        Pods
```

### Example URLs

```text
https://myapp.com/web
https://myapp.com/api
https://myapp.com/admin
```

All requests enter through the same external entry point.

Ingress decides which Service should receive each request.

---

# 13.2 Ingress vs LoadBalancer Service

Both can expose Kubernetes applications externally, but they work differently.

| Feature | LoadBalancer Service | Ingress |
|---|---|---|
| Main purpose | Expose a Service externally | Manage HTTP/HTTPS routing |
| Protocol | Commonly TCP/UDP | HTTP/HTTPS |
| External load balancer | Usually one per Service | Can share an entry point across Services |
| Path-based routing | No built-in HTTP path routing | Yes |
| Host-based routing | No built-in HTTP host routing | Yes |
| TLS termination | Depends on LB configuration | Supported by Ingress controllers |
| HTTP routing rules | Limited | Advanced |

### LoadBalancer Example

Suppose you create three Services:

```text
Frontend Service  --> LoadBalancer 1
Backend Service   --> LoadBalancer 2
Admin Service     --> LoadBalancer 3
```

Each Service can get its own external load balancer.

This may increase infrastructure costs.

### Ingress Example

```text
                 One Load Balancer
                         |
                         v
                 Ingress Controller
                         |
             +-----------+-----------+
             |           |           |
             v           v           v
          Frontend     Backend      Admin
          Service      Service      Service
```

You can route multiple applications through one entry point.

**Important:** Ingress itself does not create a load balancer in every environment. The Ingress Controller and its infrastructure determine how external traffic reaches it.

---

# 13.3 What is an Ingress Controller?

An Ingress resource contains routing rules.

But Kubernetes needs something to read those rules and actually handle incoming traffic.

That component is called an **Ingress Controller**.

Think of it this way:

- Ingress = Instructions.
- Ingress Controller = Component that follows those instructions.

Without a suitable Ingress Controller, creating an Ingress resource alone will not expose your application.

## Popular Ingress Controllers

| Controller | Description |
|---|---|
| NGINX Ingress | Popular HTTP reverse proxy and Ingress implementation |
| Traefik | Dynamic routing and automatic service discovery |
| HAProxy | High-performance proxy and load balancer |
| AWS Load Balancer Controller | Integrates Kubernetes with AWS ALB and NLB |
| Contour | Envoy-based Ingress controller |
| Istio Gateway | Handles traffic entering an Istio service mesh |

**Important AWS distinction:**

AWS Load Balancer Controller is commonly used to create:

- ALB for HTTP/HTTPS application routing.
- NLB for network-level load balancing, often through Service configurations.

An ALB created by AWS Load Balancer Controller is not the same thing as an NGINX Ingress Controller.

## Install NGINX Ingress Controller

For learning purposes, the following command uses the Kubernetes community ingress-nginx controller manifest.

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.9.0/deploy/static/provider/cloud/deploy.yaml
```

Check the Pods:

```bash
kubectl get pods -n ingress-nginx
```

Check Services:

```bash
kubectl get svc -n ingress-nginx
```

Check Ingress Classes:

```bash
kubectl get ingressclass
```

**Production note:** This is an older example version. Use a currently maintained controller and follow its official installation instructions for production. Check compatibility with your Kubernetes version.

---

# 13.4 Creating an Ingress Resource

Let's understand Ingress using a practical example.

Assume you already have:

- A frontend Service named `web-service`.
- A backend Service named `api-service`.

Both Services are in the same namespace as the Ingress.

## 13.4.1 Simple Ingress

Create `simple-ingress.yaml`.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress

metadata:
  name: simple-ingress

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
                name: web-service
                port:
                  number: 80
```

Apply:

```bash
kubectl apply -f simple-ingress.yaml
```

Check:

```bash
kubectl get ingress
```

Describe:

```bash
kubectl describe ingress simple-ingress
```

### Explanation

| Field | Meaning |
|---|---|
| kind: Ingress | Creates an Ingress resource |
| ingressClassName | Selects the Ingress Controller class |
| host | Domain name used to access the application |
| path | URL path to match |
| pathType | Defines how the path is matched |
| service.name | Destination Service |
| service.port | Destination Service port |

When a user opens:

```text
http://myapp.example.com/
```

The Ingress Controller forwards the request to:

```text
web-service:80
```

**Important:** The Ingress and its backend Service must normally exist in the same namespace.

---

# 13.5 Path-Based Routing

## What is Path-Based Routing?

Path-based routing sends requests to different Services depending on the URL path.

Example:

```text
https://myapp.example.com/web  --> web-service
https://myapp.example.com/api  --> api-service
https://myapp.example.com/admin --> admin-service
```

Create `path-ingress.yaml`.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress

metadata:
  name: path-ingress

spec:
  ingressClassName: nginx

  rules:
    - host: myapp.example.com

      http:
        paths:
          - path: /api
            pathType: Prefix

            backend:
              service:
                name: api-service
                port:
                  number: 8080

          - path: /web
            pathType: Prefix

            backend:
              service:
                name: web-service
                port:
                  number: 80

          - path: /admin
            pathType: Prefix

            backend:
              service:
                name: admin-service
                port:
                  number: 80
```

Apply:

```bash
kubectl apply -f path-ingress.yaml
```

### Understand the routing

```text
                 myapp.example.com
                         |
                         v
                  Ingress Controller
                         |
          +--------------+--------------+
          |              |              |
        /api            /web          /admin
          |              |              |
          v              v              v
     API Service     Web Service   Admin Service
```

### Important: Does Ingress remove the path?

No, not automatically.

For example:

```text
/api/users
```

may reach your backend as:

```text
/api/users
```

If you want to remove or rewrite the path, you need controller-specific configuration.

---

# 13.6 Host-Based Routing (Virtual Hosting)

## What is Host-Based Routing?

Host-based routing sends traffic to different Services depending on the domain name.

Example:

```text
api.example.com  --> api-service
web.example.com  --> web-service
admin.example.com --> admin-service
```

Create `host-ingress.yaml`.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress

metadata:
  name: host-ingress

spec:
  ingressClassName: nginx

  rules:
    - host: api.example.com

      http:
        paths:
          - path: /
            pathType: Prefix

            backend:
              service:
                name: api-service
                port:
                  number: 8080

    - host: web.example.com

      http:
        paths:
          - path: /
            pathType: Prefix

            backend:
              service:
                name: web-service
                port:
                  number: 80
```

Apply:

```bash
kubectl apply -f host-ingress.yaml
```

### Understand the flow

```text
                 INGRESS CONTROLLER
                         |
              +----------+----------+
              |                     |
              v                     v
        api.example.com       web.example.com
              |                     |
              v                     v
         API Service          Web Service
              |                     |
              v                     v
             Pods                  Pods
```

This is useful when hosting multiple applications using different domains.

---

# 13.7 TLS / HTTPS Configuration

## What is TLS?

TLS stands for Transport Layer Security.

It encrypts communication between the client and server.

For example:

```text
HTTP  = http://example.com
HTTPS = https://example.com
```

HTTPS uses TLS to protect data during transmission.

Without HTTPS, sensitive information can be exposed while travelling across an untrusted network.

## How TLS Works with Ingress

```text
             USER / BROWSER
                    |
                    |
               HTTPS Request
                    |
                    v
            Ingress Controller
                    |
             TLS Termination
                    |
                    v
                Service
                    |
                    v
                  Pods
```

The Ingress Controller can use a TLS certificate to terminate HTTPS traffic.

## Step 1: Create a TLS Secret

You need:

- Certificate file: `tls.crt`
- Private key file: `tls.key`

Create the Secret:

```bash
kubectl create secret tls tls-secret \
  --cert=tls.crt \
  --key=tls.key
```

Check:

```bash
kubectl get secrets
```

## Step 2: Create Ingress with TLS

Create `tls-ingress.yaml`.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress

metadata:
  name: tls-ingress

spec:
  ingressClassName: nginx

  tls:
    - hosts:
        - myapp.example.com
      secretName: tls-secret

  rules:
    - host: myapp.example.com

      http:
        paths:
          - path: /
            pathType: Prefix

            backend:
              service:
                name: web-service
                port:
                  number: 80
```

Apply:

```bash
kubectl apply -f tls-ingress.yaml
```

Now the Ingress Controller can use the certificate stored in `tls-secret` for HTTPS.

**Important:**

- The TLS Secret must be in the same namespace as the Ingress.
- The certificate must be valid for the configured domain.
- DNS must point to the external address of the Ingress Controller.
- The controller must support TLS termination.

---

# 13.8 Default Backend

## What is a Default Backend?

A default backend handles requests that do not match any configured host or path rule.

Example:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress

metadata:
  name: default-backend-ingress

spec:
  ingressClassName: nginx

  defaultBackend:
    service:
      name: default-service
      port:
        number: 80
```

If a request does not match a configured rule, the controller can send it to the default backend.

**Note:** Default backend behavior can depend on the Ingress Controller. Some controllers have their own default backend configuration.

---

# 13.9 Ingress Path Types

Kubernetes supports three path types.

| Path Type | Meaning | Example |
|---|---|---|
| Prefix | Matches a URL path prefix | `/api` matches `/api/users` |
| Exact | Matches the exact path | `/api` matches `/api` only |
| ImplementationSpecific | Depends on the controller | Controller-specific matching |

### Prefix Example

```yaml
path: /api
pathType: Prefix
```

Matches:

```text
/api
/api/users
/api/v1
/api/orders
```

Does not match:

```text
/apix
```

### Exact Example

```yaml
path: /api
pathType: Exact
```

Matches:

```text
/api
```

Does not match:

```text
/api/users
/api/v1
```

---

# 13.10 NGINX Ingress Annotations

## What are Annotations?

Annotations provide additional configuration to an Ingress Controller.

Different controllers support different annotations.

For NGINX Ingress, annotations can control:

- URL rewriting.
- Rate limiting.
- CORS.
- Request body size.
- Timeouts.
- HTTPS redirects.
- Authentication.

### Common NGINX Annotations

| Annotation | Purpose |
|---|---|
| rewrite-target | Rewrites request paths |
| limit-rps | Limits requests per second |
| enable-cors | Enables CORS |
| proxy-body-size | Sets maximum request body size |
| proxy-read-timeout | Sets backend response timeout |
| ssl-redirect | Redirects HTTP to HTTPS |
| auth-type | Enables authentication |
| auth-secret | References authentication Secret |
| affinity | Enables session affinity |

### Example

```yaml
metadata:
  name: my-ingress

  annotations:
    nginx.ingress.kubernetes.io/limit-rps: "10"

    nginx.ingress.kubernetes.io/proxy-body-size: "50m"

    nginx.ingress.kubernetes.io/proxy-read-timeout: "300"

    nginx.ingress.kubernetes.io/ssl-redirect: "true"
```

### What is Rate Limiting?

Rate limiting controls how many requests a client can send during a given period.

Example:

```text
Maximum 10 requests per second
```

This can help protect an application from excessive traffic.

### What is CORS?

CORS stands for Cross-Origin Resource Sharing.

It controls whether a browser allows a web application from one origin to access resources from another origin.

Example:

```text
Frontend: https://frontend.example.com
Backend:  https://api.example.com
```

These are different origins, so the backend may need an appropriate CORS configuration.

### Important

Annotations are controller-specific.

An NGINX annotation may not work with Traefik or AWS ALB.

Also, the NGINX community ingress-nginx project and F5 NGINX Ingress Controller are different products. Always use documentation for the controller you installed.

---

# 13.11 URL Rewriting

## What is URL Rewriting?

URL rewriting changes the request path before forwarding it to the backend.

Example:

The user requests:

```text
https://myapp.example.com/api/users
```

But your backend expects:

```text
/users
```

You can configure rewriting.

### Example: NGINX Rewrite

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress

metadata:
  name: api-ingress

  annotations:
    nginx.ingress.kubernetes.io/use-regex: "true"
    nginx.ingress.kubernetes.io/rewrite-target: /$2

spec:
  ingressClassName: nginx

  rules:
    - host: myapp.example.com

      http:
        paths:
          - path: /api(/|$)(.*)
            pathType: ImplementationSpecific

            backend:
              service:
                name: api-service
                port:
                  number: 8080
```

### Understand the rewrite

| Incoming Request | Backend Receives |
|---|---|
| `/api` | `/` |
| `/api/users` | `/users` |
| `/api/orders` | `/orders` |

This example uses NGINX-specific regex and rewrite behavior.

Do not copy these annotations to other Ingress Controllers.

---

# 13.12 cert-manager (Automatic TLS Certificates)

## What is cert-manager?

cert-manager is a Kubernetes tool that automatically manages TLS certificates.

It can:

- Request certificates.
- Renew certificates.
- Store certificates in Kubernetes Secrets.
- Integrate with certificate authorities such as Let's Encrypt.

Without cert-manager, you may need to manually manage certificates.

## What is Let's Encrypt?

Let's Encrypt is a certificate authority that provides free TLS certificates.

cert-manager can communicate with Let's Encrypt and request certificates automatically.

### Certificate Flow

```text
          Kubernetes Ingress
                  |
                  v
             cert-manager
                  |
                  v
             Let's Encrypt
                  |
           Domain Validation
                  |
                  v
          TLS Certificate
                  |
                  v
          Kubernetes Secret
                  |
                  v
          Ingress Controller
                  |
                  v
             HTTPS Enabled
```

## Step 1: Install cert-manager

For a learning setup, use the official installation instructions from:

https://cert-manager.io/docs/installation/

Make sure the installed version is compatible with your Kubernetes version.

## Step 2: Create ClusterIssuer

Create `cluster-issuer.yaml`.

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer

metadata:
  name: letsencrypt-prod

spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory

    email: admin@example.com

    privateKeySecretRef:
      name: letsencrypt-prod-key

    solvers:
      - http01:
          ingress:
            ingressClassName: nginx
```

Apply:

```bash
kubectl apply -f cluster-issuer.yaml
```

### Explanation

| Field | Meaning |
|---|---|
| ClusterIssuer | Defines a cluster-wide certificate issuer |
| acme | Uses the ACME certificate protocol |
| server | Let's Encrypt production endpoint |
| email | Contact email |
| privateKeySecretRef | Stores ACME account private key |
| http01 | Uses HTTP-based domain validation |
| ingressClassName | Selects the Ingress Controller for validation |

## Step 3: Create Ingress with Automatic TLS

Create `cert-ingress.yaml`.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress

metadata:
  name: cert-ingress

  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod

spec:
  ingressClassName: nginx

  tls:
    - hosts:
        - myapp.example.com

      secretName: myapp-tls

  rules:
    - host: myapp.example.com

      http:
        paths:
          - path: /
            pathType: Prefix

            backend:
              service:
                name: web-service
                port:
                  number: 80
```

Apply:

```bash
kubectl apply -f cert-ingress.yaml
```

cert-manager detects the annotation and requests a certificate.

After successful validation, the certificate is stored in:

```text
Secret: myapp-tls
```

Check certificates:

```bash
kubectl get certificates
```

Check certificate requests:

```bash
kubectl get certificaterequests
```

Check challenges:

```bash
kubectl get challenges
```

**Important requirements for HTTP-01 validation:**

- The domain must resolve to the Ingress Controller's reachable external address.
- Port 80 must be reachable from the internet.
- The Ingress Controller must be configured correctly.
- The domain must be under your control.

For production, use the production Let's Encrypt endpoint only after testing your configuration with the staging environment.

---

# 13.13 Gateway API (Modern Kubernetes Networking)

## What is Gateway API?

Gateway API is a newer Kubernetes networking API designed to provide more flexible traffic management than traditional Ingress.

It supports more advanced routing and separates infrastructure responsibilities from application routing.

Ingress is still widely used, but Gateway API is increasingly important for modern Kubernetes networking.

### Ingress vs Gateway API

| Feature | Ingress | Gateway API |
|---|---|---|
| Basic HTTP routing | Yes | Yes |
| Host routing | Yes | Yes |
| Path routing | Yes | Yes |
| Advanced routing | Limited | More expressive |
| Infrastructure/application separation | Limited | Better role separation |
| TCP/UDP routing | Not through standard Ingress rules | Supported through additional route types |
| Extensibility | Limited | Designed to be extensible |

## Important Gateway API Components

### 1. GatewayClass

Defines the controller implementation that manages Gateways.

### 2. Gateway

Defines the network entry point and listeners.

### 3. HTTPRoute

Defines HTTP routing rules.

### Understand the flow

```text
              Internet
                  |
                  v
             GatewayClass
                  |
                  v
               Gateway
                  |
                  v
              HTTPRoute
                  |
                  v
              Service
                  |
                  v
                Pods
```

## Example Gateway API

The following example assumes:

- Gateway API CRDs are installed.
- A compatible Gateway Controller is installed.
- That controller supports the configured GatewayClass.

### Step 1: Gateway

Create `gateway.yaml`.

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway

metadata:
  name: my-gateway
  namespace: default

spec:
  gatewayClassName: nginx

  listeners:
    - name: http
      port: 80
      protocol: HTTP
      allowedRoutes:
        namespaces:
          from: Same
```

### Step 2: HTTPRoute

Create `http-route.yaml`.

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute

metadata:
  name: my-route
  namespace: default

spec:
  parentRefs:
    - name: my-gateway

  hostnames:
    - myapp.example.com

  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /api

      backendRefs:
        - name: api-service
          port: 8080
```

Apply:

```bash
kubectl apply -f gateway.yaml
kubectl apply -f http-route.yaml
```

Check:

```bash
kubectl get gateways
kubectl get httproutes
```

**Important:** `gatewayClassName: nginx` is only an example. It must match a GatewayClass actually installed in your cluster. Installing an Ingress Controller does not automatically mean it supports Gateway API.

---

# 13.14 Service Mesh

## What is a Service Mesh?

A Service Mesh manages communication between microservices.

Imagine your application has multiple services:

```text
Frontend
   |
   v
User Service
   |
   v
Order Service
   |
   v
Payment Service
```

These services communicate with each other over the network.

As the application grows, managing communication becomes difficult.

You may need:

- Secure communication.
- Traffic management.
- Monitoring.
- Retries.
- Load balancing.
- Circuit breaking.

A Service Mesh helps manage these requirements.

## How Does a Service Mesh Work?

Many service mesh architectures use proxies that handle traffic between applications.

These proxies can manage traffic without requiring every application to implement all networking features itself.

### Sidecar Architecture

```text
              Kubernetes Pod
        +-------------------------+
        |                         |
        |     Application         |
        |          |              |
        |          v              |
        |      Sidecar Proxy      |
        |                         |
        +-------------------------+
                    |
                    v
              Network Traffic
                    |
                    v
              Another Proxy
                    |
                    v
              Another Application
```

A sidecar proxy runs alongside the application container inside the same Pod.

Some newer service mesh architectures can also use ambient or node-level data planes instead of one sidecar per Pod.

## Popular Service Mesh Tools

| Tool | Description |
|---|---|
| Istio | Feature-rich service mesh with advanced traffic management and security |
| Linkerd | Lightweight Kubernetes-focused service mesh |
| Consul Connect | Service networking from HashiCorp |

## Important Service Mesh Features

### 1. mTLS

mTLS means Mutual TLS.

Both communicating services authenticate each other using certificates.

Example:

```text
Service A  <---- Encrypted + Authenticated ---->  Service B
```

It helps protect service-to-service communication.

### 2. Traffic Splitting

You can send traffic to different application versions.

Example:

```text
                User Traffic
                     |
             +-------+-------+
             |               |
             v               v
          Version 1        Version 2
             |               |
            90%             10%
```

This is useful for canary deployments.

### 3. Circuit Breaking

Circuit breaking prevents repeated requests to a failing service from causing additional failures.

For example:

If the payment service is unhealthy, the mesh can stop sending repeated requests according to its configured circuit-breaking policy.

### 4. Observability

A Service Mesh can provide:

- Request metrics.
- Service-to-service traffic visibility.
- Distributed tracing integration.
- Request latency information.
- Error rates.

### 5. Retries and Timeouts

A Service Mesh can configure retry behavior and request timeouts between services.

---

# 13.15 Ingress vs API Gateway vs Service Mesh

These three concepts are related but have different responsibilities.

| Feature | Ingress | API Gateway | Service Mesh |
|---|---|---|---|
| Main purpose | External HTTP/HTTPS routing | API management | Internal service communication |
| Traffic | Incoming traffic | Incoming API traffic | Service-to-service traffic |
| Authentication | Controller-dependent | Often supports advanced API authentication | Supports service identity and mTLS |
| Rate limiting | Controller-dependent | Common feature | Supported by some implementations |
| Traffic splitting | Controller-dependent | Product-dependent | Common feature |
| Observability | Basic/controller-dependent | API-level monitoring | Service-level observability |

### Simple Example

```text
                    INTERNET
                        |
                        v
                 API Gateway / Ingress
                        |
                        v
                     Frontend
                        |
                        v
                   User Service
                        |
                  Service Mesh
                        |
                        v
                   Order Service
                        |
                        v
                  Payment Service
```

Remember:

- Ingress exposes applications.
- API Gateway manages APIs and API-related policies.
- Service Mesh manages communication between services.

They can work together in the same architecture.

---

# 13.16 AWS EKS Networking Architecture

Since Kubernetes is commonly used with AWS, understand how Ingress works in EKS.

AWS provides the AWS Load Balancer Controller.

It watches Kubernetes resources and provisions AWS load balancers.

### Common AWS Components

| Component | Purpose |
|---|---|
| ALB | HTTP/HTTPS load balancing |
| NLB | Network-level load balancing |
| AWS Load Balancer Controller | Creates and manages AWS load balancers from Kubernetes resources |
| Target Group | Defines the backend targets receiving traffic |
| Route 53 | DNS management |
| ACM | Manages TLS certificates |

### EKS Traffic Flow Using ALB

```text
                 USER / BROWSER
                        |
                        v
                   Route 53 DNS
                        |
                        v
                  AWS Application
                  Load Balancer
                        |
                        v
                Target Group
                        |
                        v
                  EKS Cluster
                        |
                        v
                     Service
                        |
                        v
                       Pods
```

### What is AWS ALB?

ALB stands for Application Load Balancer.

It operates at Layer 7 of the OSI model.

It can route HTTP/HTTPS requests based on:

- Hostname.
- URL path.
- HTTP headers.
- Query strings.

### What is AWS NLB?

NLB stands for Network Load Balancer.

It operates at Layer 4.

It is designed for high-performance TCP, UDP, and related network traffic.

### AWS ALB vs NLB

| Feature | ALB | NLB |
|---|---|---|
| OSI Layer | Layer 7 | Layer 4 |
| Traffic | HTTP/HTTPS | TCP/UDP/TLS |
| Path-based routing | Yes | No |
| Host-based routing | Yes | No |
| Typical use | Web applications and APIs | Network-level traffic |

### Important EKS Note

The AWS Load Balancer Controller can use:

- Kubernetes Ingress resources to provision ALBs.
- Kubernetes Service resources of type LoadBalancer to provision NLBs, depending on configuration and annotations.

It can also use the Gateway API when the relevant controller version and features support it.

---

# 13.17 Important Troubleshooting Commands

### Check Ingress resources

```bash
kubectl get ingress -A
```

### Describe an Ingress

```bash
kubectl describe ingress my-ingress -n default
```

### Check Ingress Controller Pods

```bash
kubectl get pods -n ingress-nginx
```

### Check Ingress Controller Services

```bash
kubectl get svc -n ingress-nginx
```

### Check Ingress Controller logs

```bash
kubectl logs -n ingress-nginx deployment/ingress-nginx-controller
```

### Check Services

```bash
kubectl get svc -A
```

### Check Endpoints

```bash
kubectl get endpoints -A
```

### Check EndpointSlices

```bash
kubectl get endpointslices -A
```

### Check DNS resolution

```bash
nslookup myapp.example.com
```

### Test HTTP connectivity

```bash
curl -I http://myapp.example.com
```

### Test HTTPS connectivity

```bash
curl -I https://myapp.example.com
```

### Check Gateway API resources

```bash
kubectl get gatewayclass
kubectl get gateways -A
kubectl get httproutes -A
```

---

# 13.18 Common Ingress Problems

| Problem | Possible Reason |
|---|---|
| Ingress has no address | Controller or external load balancer is not ready |
| 404 Not Found | Host or path rule does not match |
| 502 Bad Gateway | Backend Service or application is unhealthy |
| 503 Service Unavailable | No healthy backend Pods or controller-specific backend issue |
| TLS certificate error | Invalid certificate or incorrect Secret |
| Domain not working | DNS record points to the wrong address |
| Ingress not working | Ingress Controller missing or incorrect class |
| Connection timeout | Firewall, security group, routing, or network issue |

### Debugging Steps

If your application is not accessible:

**Step 1:** Check Ingress.

```bash
kubectl get ingress -A
```

**Step 2:** Describe Ingress.

```bash
kubectl describe ingress my-ingress
```

**Step 3:** Check the Ingress Controller.

```bash
kubectl get pods -n ingress-nginx
```

**Step 4:** Check the backend Service.

```bash
kubectl get svc
```

**Step 5:** Check backend Pods.

```bash
kubectl get pods -o wide
```

**Step 6:** Check Service endpoints.

```bash
kubectl get endpoints
```

**Step 7:** Check controller logs.

```bash
kubectl logs -n ingress-nginx deployment/ingress-nginx-controller
```

**Step 8:** Check DNS and external connectivity.

```bash
nslookup myapp.example.com
curl -v https://myapp.example.com
```

---

# 13.19 Practical Hands-on Lab

## Objective

Expose two applications using one Ingress Controller.

### Architecture

```text
                  INTERNET
                      |
                      v
               Ingress Controller
                      |
             +--------+--------+
             |                 |
           /web              /api
             |                 |
             v                 v
        Web Service       API Service
             |                 |
             v                 v
          Web Pod           API Pod
```

### Step 1: Create Namespace

```bash
kubectl create namespace ingress-lab
```

### Step 2: Create Web Deployment

Create `web.yaml`.

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: web
  namespace: ingress-lab

spec:
  replicas: 2

  selector:
    matchLabels:
      app: web

  template:
    metadata:
      labels:
        app: web

    spec:
      containers:
        - name: web
          image: nginx:stable
          ports:
            - containerPort: 80
```

Apply:

```bash
kubectl apply -f web.yaml
```

### Step 3: Create Web Service

Create `web-service.yaml`.

```yaml
apiVersion: v1
kind: Service

metadata:
  name: web-service
  namespace: ingress-lab

spec:
  type: ClusterIP

  selector:
    app: web

  ports:
    - port: 80
      targetPort: 80
```

Apply:

```bash
kubectl apply -f web-service.yaml
```

### Step 4: Create API Deployment

Create `api.yaml`.

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: api
  namespace: ingress-lab

spec:
  replicas: 2

  selector:
    matchLabels:
      app: api

  template:
    metadata:
      labels:
        app: api

    spec:
      containers:
        - name: api
          image: hashicorp/http-echo:1.0.0
          args:
            - "-text=Hello from API"
          ports:
            - containerPort: 5678
```

Apply:

```bash
kubectl apply -f api.yaml
```

### Step 5: Create API Service

Create `api-service.yaml`.

```yaml
apiVersion: v1
kind: Service

metadata:
  name: api-service
  namespace: ingress-lab

spec:
  type: ClusterIP

  selector:
    app: api

  ports:
    - port: 8080
      targetPort: 5678
```

Apply:

```bash
kubectl apply -f api-service.yaml
```

### Step 6: Create Ingress

Create `ingress.yaml`.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress

metadata:
  name: lab-ingress
  namespace: ingress-lab

spec:
  ingressClassName: nginx

  rules:
    - host: lab.example.com

      http:
        paths:
          - path: /web
            pathType: Prefix

            backend:
              service:
                name: web-service
                port:
                  number: 80

          - path: /api
            pathType: Prefix

            backend:
              service:
                name: api-service
                port:
                  number: 8080
```

Apply:

```bash
kubectl apply -f ingress.yaml
```

### Step 7: Verify Everything

```bash
kubectl get pods -n ingress-lab
kubectl get svc -n ingress-lab
kubectl get ingress -n ingress-lab
```

### Step 8: Test the Application

Find the external address of your Ingress Controller:

```bash
kubectl get svc -n ingress-nginx
```

For testing, you can map the hostname to the controller's external IP using your local hosts file.

Then test:

```bash
curl -H "Host: lab.example.com" http://INGRESS_EXTERNAL_IP/web
```

```bash
curl -H "Host: lab.example.com" http://INGRESS_EXTERNAL_IP/api
```

Expected API response:

```text
Hello from API
```

The web path should return the NGINX welcome page, although its response may depend on the controller and backend configuration.

**Note:** This lab assumes an NGINX Ingress Controller is installed and accessible. If you use a different controller, the `ingressClassName` must match its IngressClass.

---

# 13.20 Important Interview Questions

### Q1. What is Ingress in Kubernetes?

Ingress is a Kubernetes resource that manages external HTTP and HTTPS access to Services using host-based and path-based routing.

### Q2. What is an Ingress Controller?

It is the component that watches Ingress resources and implements their routing rules.

### Q3. Does Ingress work without an Ingress Controller?

No. An Ingress resource alone does not implement traffic routing.

### Q4. What is the difference between Ingress and LoadBalancer Service?

LoadBalancer Service exposes a Service externally.

Ingress provides HTTP/HTTPS routing using hostnames, paths, and other controller-specific features.

### Q5. What is path-based routing?

It routes traffic to different backend Services based on the URL path.

Example:

```text
/app  --> frontend-service
/api  --> backend-service
```

### Q6. What is host-based routing?

It routes traffic based on the requested hostname.

Example:

```text
api.example.com --> api-service
web.example.com --> web-service
```

### Q7. What is TLS termination?

TLS termination means decrypting HTTPS traffic at a proxy or load balancer before forwarding it to the backend.

### Q8. What is cert-manager?

cert-manager automates the process of requesting, storing, and renewing TLS certificates in Kubernetes.

### Q9. What is Let's Encrypt?

Let's Encrypt is a certificate authority that provides free TLS certificates.

### Q10. What is Gateway API?

Gateway API is a Kubernetes networking API that provides more expressive traffic routing and better separation of infrastructure and application responsibilities.

### Q11. What is a Service Mesh?

A Service Mesh manages communication between microservices and provides features such as mTLS, traffic management, retries, and observability.

### Q12. What is mTLS?

Mutual TLS means both communicating services authenticate each other using certificates.

### Q13. What is a Sidecar Proxy?

A Sidecar Proxy is a proxy container running alongside an application container in the same Pod.

It can manage incoming and outgoing network traffic.

### Q14. What is the difference between ALB and NLB?

ALB works at Layer 7 and supports HTTP/HTTPS routing.

NLB works at Layer 4 and handles network traffic such as TCP and UDP.

### Q15. How does Ingress work in AWS EKS?

The AWS Load Balancer Controller watches Kubernetes Ingress resources and can create an AWS Application Load Balancer.

The ALB forwards traffic to configured targets associated with the Kubernetes application.

### Q16. What is the difference between Ingress and API Gateway?

Ingress provides Kubernetes application routing.

An API Gateway offers additional API management features such as authentication, throttling, API keys, and API-level policies, depending on the product.

---

# 13.21 Quick Revision

| Concept | Remember |
|---|---|
| Ingress | Manages external HTTP/HTTPS routing |
| Ingress Controller | Implements Ingress rules |
| LoadBalancer | Exposes a Service externally |
| Path-Based Routing | Routes based on URL path |
| Host-Based Routing | Routes based on domain |
| TLS | Encrypts communication |
| TLS Secret | Stores certificate and private key |
| Default Backend | Handles unmatched requests |
| Prefix | Matches URL path prefixes |
| Exact | Matches exact URL paths |
| Annotations | Controller-specific configuration |
| cert-manager | Automates certificate management |
| Let's Encrypt | Free certificate authority |
| Gateway API | Modern Kubernetes traffic management API |
| GatewayClass | Defines Gateway controller implementation |
| Gateway | Defines listeners and entry point |
| HTTPRoute | Defines HTTP routing rules |
| Service Mesh | Manages service-to-service communication |
| mTLS | Mutual authentication and encryption |
| Sidecar Proxy | Proxy alongside an application container |
| ALB | AWS Layer 7 load balancer |
| NLB | AWS Layer 4 load balancer |
| Route 53 | AWS DNS service |
| ACM | AWS Certificate Manager |

---

# 13.22 Important Things to Remember

1. Ingress is a Kubernetes resource, not a standalone traffic-handling application.
2. An Ingress Controller is required to implement Ingress rules.
3. Ingress normally routes HTTP/HTTPS traffic to Services.
4. LoadBalancer Service and Ingress solve different problems.
5. TLS certificates can be managed manually or with cert-manager.
6. Gateway API provides more advanced and extensible routing capabilities.
7. Service Mesh mainly manages internal service-to-service communication.
8. In AWS EKS, AWS Load Balancer Controller can provision ALBs and NLBs depending on the Kubernetes resource and configuration.
9. Always check DNS, Services, Pods, endpoints, and controller logs when troubleshooting traffic.

---

**Previous:** Module 12 - RBAC, Security & Policies

**Next:** Module 14 - Helm

