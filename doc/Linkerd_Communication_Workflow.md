# Linkerd_Communication_Workflow

## CRDs and Core Feature Implementation in Linkerd's Communication Workflow
```shell
Linkerd CRDs & Core Feature
├── ↔️ Service invoke
│   ├── HTTPRoute
│   ├── GRPCRoute (Defined by gateway.networking.k8s.io)
│   ├── HTTPLocalRateLimitPolicy
│   ├── ExternalWorkload
│   ├── [Retries](By K8s annotations on Service or HTTPRoute or GRPCRoute or ServiceProfile)
│   ├── [Timeouts](By K8s annotations on Service or HTTPRoute or GRPCRoute or ServiceProfile)
│   ├── [Load Balancing](The data obtained through the k8s API will convert the service IP to the pod IP.)
│   └── [Circuit Breaking](By K8s annotations on Service)
├── 🔐 Safety control
│   ├── [Default policies](By K8s annotations on cluster, namespace, and workload)
│   ├── Server
│   ├── ServerAuthorization(Will be deprecated in future)
│   ├── AuthorizationPolicy(Authorize traffic to a Server or an HTTPRoute by MeshTLSAuthentication or NetworkAuthentication)
│   ├── MeshTLSAuthentication(By mTLS identities or ServiceAccounts)
│   └── NetworkAuthentication(By Net)
├── 📊 Observability
│   ├── EgressNetwork
│   └── ServiceProfile
├── 🌐 Multi-cluster communication
│   └── Linke
└── ⚖️ Traffic management
    └── TrafficSplit (Defined by the Service Mesh Interface, implemented by Linkerd)

```

## Linkerd Communication Workflow: Single-Cluster and Multi-Cluster Scenarios
Linkerd provides **transparent, secure, and observable** service-to-service communication in Kubernetes environments. Its workflow can be categorized into two primary scenarios: **single-cluster communication** and **multi-cluster communication**, both requiring **zero application code changes**.

![](../pic/cluster_single_call.svg)

---

### I. Single-Cluster Communication Workflow
[https://linkerd.io/2.18/getting-started/](https://linkerd.io/2.18/getting-started/)

Linkerd usage within a single cluster consists of three phases: **control plane installation**, **service deployment (with automatic sidecar injection)**, and **secure inter-service communication**, enabling seamless integration of mTLS, traffic management, and observability.

#### 1. Control Plane Installation
The Linkerd control plane is deployed as a lightweight, highly available set of components in a dedicated namespace (e.g., `linkerd`), including:

+ **CRDs (Custom Resource Definitions)**  
Define extended resources such as `ServiceProfile`, `HTTPRoute`, `AuthorizationPolicy`, and `Server` to support advanced traffic policies.
+ **Core Control Components**  
    - `linkerd-proxy-injector`: A Mutating Admission Webhook responsible for automatic sidecar injection.  
    - `linkerd-identity`: Issues short-lived mTLS certificates to workloads based on the SPIFFE standard and handles automatic certificate rotation.  
    - `linkerd-destination`: Provides dynamic service discovery, load balancing, and policy distribution (e.g., routing rules, authorization policies).  
    - Supporting resources: ConfigMaps (configuration), Secrets (trust anchors), ServiceAccounts, and fine-grained RBAC policies.

> ✅ The control plane **does not handle application traffic**—it only provides policy and certificate services, resulting in minimal resource overhead.
>

---

#### 2. Service Deployment: Automatic Sidecar Injection
When users deploy applications via `kubectl` or Helm, Linkerd transparently enhances workloads if injection criteria are met:

##### Injection Trigger
+ Namespace or Pod template annotated with:  

    ```yaml
    linkerd.io/inject: enabled
    ```

##### Injection Process
1. During Pod creation, the Kubernetes API server invokes the `linkerd-proxy-injector` webhook.
2. The webhook receives the original Pod spec and returns a JSON Patch that dynamically injects the following:

    | Component | Purpose |
    | --- | --- |
    | `linkerd-init` (Init Container) | - Configures iptables rules to redirect all inbound/outbound traffic to `linkerd-proxy`   - Requires `NET_ADMIN` and `NET_RAW` capabilities (declared via SecurityContext) |
    | `linkerd-proxy` (Sidecar Container) | - Transparently handles all inbound/outbound traffic   - Requests short-lived mTLS certificates from `linkerd-identity` at startup and auto-rotates them |
    | **Environment Variables & Volumes** | - Mounts a short-lived ServiceAccount token (Audience=`identity.l5d.io`) for identity authentication<br/>- Sets `LINKERD2_PROXY_*` environment variables (e.g., control plane address, log level)<br/>- Mounts the TLS trust anchors (`trust-anchors`) |


> ✅ Injection occurs only at Pod instantiation time. The original Deployment/YAML remains unchanged, adhering to Kubernetes' declarative design principles.
>

---

#### 3. Service Invocation: Secure, Intelligent, and Observable
Example: `hello-world-call` invoking `hello-world-service` (with multi-version canary support):

##### Scenario Setup
+ `hello-world-service` runs three versions simultaneously: **v1 (stable)**, **v2 (canary A)**, and **v3 (canary B)**.
+ The Kubernetes Service selects only Pods with `version=v1`, ensuring non-canary traffic remains stable.
+ All Pods are labeled with `app=hello-world-service, version=vX` to enable metric collection by dimensions like **service + version** (e.g., via `kube-state-metrics`).

##### Invocation Flow
1. **Outbound Traffic Interception**  
`hello-world-call` sends an HTTP request → transparently captured by the co-located `linkerd-proxy` (outbound).
2. **Target Instance Selection**  
    - If a `TrafficSplit` or `HTTPRoute` exists:
        * Supports **traffic splitting by weight** (e.g., 90% v1, 5% v2, 5% v3)
        * Or **request-based routing** by header or path (currently static configuration)
        * **Dynamic Routing Rule**: Based on the request, extract a value (e.g., from a header), standardize it (e.g., convert to uppercase), and assign it to a named variable (e.g., `VERSION`). Then, in `backendRefs`, dynamically construct the target service name using variable interpolation, such as `hello-world-service-${VERSION}`. If the resulting service does not exist, fall back to a default service to handle the request. For example, extract the `version` field from the request header, name it `VERSION`, and use it to form the service name `hello-world-service-${VERSION}`.
    - Otherwise, resolves the Service's Endpoints directly.
3. **mTLS Establishment & Identity Authentication**  
    - Both `linkerd-proxy` instances exchange certificates using SPIFFE IDs (e.g., `spiffe://cluster.local/ns/default/sa/hello-world-service`).  
    - Certificates are issued by `linkerd-identity`, bound to Kubernetes ServiceAccounts, and short-lived (default: 24 hours).
4. **Fine-Grained Authorization**  
The destination `linkerd-proxy` (inbound) performs:
    - **Authentication**: via `MeshTLSAuthentication` (mTLS) or `NetworkAuthentication` (IP-based)
    - **Authorization**: enforced by `AuthorizationPolicy`, which binds:
        * A `Server` (defining port/protocol) + authentication method, **or**
        * An `HTTPRoute` (defining request matchers) + authentication method
    - Only authorized requests are forwarded to the application container.
5. **Request Delivery**  
After successful authentication, the inbound proxy forwards the request to the application process.

> ✅ End-to-end encryption, authentication, authorization, and telemetry are fully automated—**zero application awareness required**.
>

---

### II. Multi-Cluster Communication Workflow (Linkerd Multicluster)
![](../pic/cluster_multi_cluster.svg)

[https://linkerd.io/2.18/tasks/multicluster/](https://linkerd.io/2.18/tasks/multicluster/)

Linkerd's multi-cluster capability extends the single-cluster model to enable **cross-cluster service discovery and transparent invocation**, also structured into **installation**, **deployment**, and **invocation** phases.

#### 1. Installation Phase: Core Components and Permissions
##### Global Prerequisites
+ All clusters share the **same trust anchor** to ensure mutual mTLS trust.
+ Install Multicluster CRDs: `Link`.

##### Per-Cluster Deployment
+ `Link` **CR instance**: Declares connectivity to peer clusters.
+ `linkerd-gateway` **Deployment**:
    - Acts as the cross-cluster traffic entrypoint.
    - Injected with `linkerd-proxy` via `linkerd inject` to enable mTLS proxying.
    - Uses a `pause` container as the main process; actual functionality is handled by the sidecar.
+ `linkerd-service-mirror-remote-access` **ServiceAccount + ClusterRoleBinding**:
    - Grants **read-only access** to the cluster's API server for peer clusters (`get/list/watch services/endpoints`).
    - Binding name format: `linkerd-service-mirror-remote-access-<cluster-name>`.
+ `linkerd-local-service-mirror` **Deployment**:
    - Runs in the **local cluster** and watches for service changes in **remote clusters**.
    - Automatically creates mirrored Services and Endpoints locally.

##### Establishing Connections
+ Run: To generate connection configuration.

    ```bash
    linkerd multicluster link --cluster-name <name>
    ```

+ Clusters become mutually aware, forming a multi-cluster topology.

---

#### 2. Deployment Phase: Service Export and Mirroring
Example with **west** and **east** clusters:

1. **Export Services in East Cluster**  
    - Deploy `frontend` and `podinfo` (and their Services) in the `test` namespace.
    - Annotate services to be exported:  

        ```yaml
        mirror.linkerd.io/exported: "true"
        ```

2. **Automatic Synchronization in West Cluster**  
    - `linkerd-local-service-mirror` (in west) uses the `linkerd-service-mirror-remote-access` permissions from east to detect new services.
    - Automatically creates mirrored services in west's `test` namespace:
        * `frontend-east`
        * `podinfo-east`
    - **Endpoint resolution strategy**:
        * **Gateway mode**: Endpoints point to the public IP of east's `linkerd-gateway`.
        * **Pod-direct mode** (e.g., with cross-cluster CNI): Endpoints point directly to east's Pod IPs.
3. **Symmetric Mirroring**  
Services exported from west are similarly mirrored into east.
4. **Traffic Splitting (Optional)**  
Create a `TrafficSplit` in west to blend local and remote traffic:

    ```yaml
    spec:
    service: podinfo
    backends:
    - service: podinfo      # local instance, 50% weight
        weight: 50
    - service: podinfo-east # remote instance, 50% weight
        weight: 50
    ```

---

#### 3. Invocation Phase: Transparent Cross-Cluster Communication
1. **Initiate Call**  
A `frontend` Pod in the west cluster calls `podinfo`.
2. **Routing Decision**  
    - The `linkerd-proxy` in `frontend` intercepts the request.
    - Based on the `TrafficSplit` rule, it selects `podinfo-east` with 50% probability.
3. **Cross-Cluster Traffic Path**  
    - **Gateway Mode**:
        * Traffic is mTLS-encrypted → sent to east's `linkerd-gateway`.
        * Gateway decrypts and forwards to the `podinfo` Pod in east.
    - **Pod-Direct Mode**:
        * Traffic is mTLS-encrypted → sent directly (point-to-point) to the `podinfo` Pod in east.

> ✅ Cross-cluster calls are **fully transparent to applications**, reusing the same security and traffic management capabilities as single-cluster deployments.
>

---

