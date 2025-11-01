# Linkerd_DNS_resolution_optimisation

## Optimizing DNS Resolution in Linkerd Service Communication on Kubernetes
![](../pic/dns_service_call_process.svg)

In a standard Kubernetes + Linkerd environment, inter-service communication typically follows this flow (using `hello-world-call` invoking `hello-world-service` as an example):

1. `hello-world-call` initiates a request to `hello-world-service` (e.g., `http://hello-world-service`).
2. The application process queries CoreDNS to resolve `hello-world-service` to a ClusterIP (e.g., `10.96.0.10`).
3. The application sends a TCP/HTTP request to that ClusterIP.
4. The request is intercepted by the co-located `linkerd-proxy` in the same Pod (via iptables-based transparent redirection).
5. `linkerd-proxy` performs a second resolution of the destination:
    - **For in-cluster services**: It bypasses the ClusterIP and fetches the latest Endpoints directly from the Kubernetes API Server to connect directly to target Pods.
    - **For external services**: It falls back to DNS (e.g., CoreDNS or an upstream resolver) to obtain the actual IP.
6. `linkerd-proxy` establishes a connection to the final resolved destination.

📌 **Problem Identification**: DNS resolution occurs twice—once by the application (to ClusterIP) and again by `linkerd-proxy` (to the real backend). The first resolution is redundant in Linkerd's data plane, as traffic never actually traverses the Service's ClusterIP.

---

## Optimization Idea: Defer DNS Resolution to the Proxy Layer
To eliminate redundant resolution, consider the following approach:

> On the application's initial DNS query, return a **“virtual address”** (e.g., `192.0.2.1` or another reserved IP). Use iptables to transparently redirect traffic destined for this address to the `linkerd-proxy`. Upon receiving the connection, the proxy performs real service discovery or DNS resolution and forwards the request to the true backend.
>

### Potential Benefits
+ ✅ **Improved initial resolution performance**: Eliminates wait time for CoreDNS responses, reducing latency—especially beneficial in large-scale or high-load clusters.
+ ✅ **Unified egress control**: All outbound traffic (including external domains) must pass through `linkerd-proxy`, enabling consistent enforcement of access control, auditing, rate limiting, and security policies.

### Potential Drawbacks and Challenges
1. **Reduced Observability**  
    - Application logs and monitoring alerts will show the “virtual address” instead of the real backend IP or service name, complicating troubleshooting.
2. **Complexity of Transparent HTTPS Proxying**  
    - **SNI dependency**: For TLS traffic, `linkerd-proxy` must extract the Server Name Indication (SNI) from the TLS ClientHello to identify the target domain.
    - **TLS 1.3 ECH (Encrypted Client Hello)**: If ECH is enabled, SNI is encrypted, making it impossible for the proxy to determine the destination → transparent proxying fails.  
■ _Note_: Since DNS is intercepted, clients cannot retrieve ECH public keys via DNS (e.g., HTTPS SVCB/HTTPSSVC records), so ECH is effectively non-functional in this model today.
    - **Non-standard proxy behavior**: Traditional HTTPS relies on `HTTP CONNECT`, which most non-browser clients (e.g., gRPC, database drivers) do not support. Transparent MITM proxying would require dynamic certificate generation, increasing complexity and trust management overhead.
3. **Loss of Semantic DNS Capabilities**  
    - Some use cases depend on context-aware DNS (e.g., returning different IPs based on client region, VPC, or tenant).
    - Linkerd currently does not implement policy-driven DNS resolution, though similar routing can be approximated using `HTTPRoute` and custom headers (e.g., `l5d-dst-override`).
    - For HTTPS traffic, only the domain (via SNI) is visible—path, headers, or other business semantics cannot influence routing decisions.
4. **Reduced Configuration Flexibility**  
    - Services that should bypass proxying require explicit exception rules (e.g., `skip-dns-resolve-uid-owner`), increasing operational complexity.

---

## Validate the feasibility of HTTP proxying with "DNS resolution deferred to the proxy layer" using curl, CoreDNS, and Nginx.
![](../pic/dns_search_http.svg)

To validate the feasibility of “deferring DNS resolution to the proxy layer,” the following local simulation can be performed:

1. **Application Initiates Request**  
Simulate an application (e.g., `curl`) accessing the target service: `http://hello-world-service.io`.
2. **DNS Returns a Virtual Address**  
Configure a custom CoreDNS instance to resolve `hello-world-service.io` to a predefined virtual IP—e.g., `192.0.2.1` (an address that maps to no real service).
3. **Application Connects to the Virtual Address**  
`curl` attempts to connect to `192.0.2.1:80` based on the DNS response.
4. **Traffic Redirected to Local Proxy**  
Use iptables or network policies to transparently redirect traffic destined for `192.0.2.1:80` to a local proxy port (e.g., `127.0.0.1:4140`), mimicking Linkerd's sidecar interception.
5. **Proxy Performs Real Resolution and Forwarding**  
The local proxy (e.g., Nginx) upon receiving the connection:
    - Resolves the real backend address for `hello-world-service.io` (via upstream DNS or static mapping),
    - Forwards the request to the actual service,
    - Subsequent behavior (e.g., mTLS, load balancing, telemetry) aligns with Linkerd's standard data plane.

```shell
docker pull ubuntu:25.04
docker run --cap-add=NET_ADMIN -it --name http ubuntu:25.04 /bin/bash

groupadd -g 2102 linkerd && useradd -u 2102 -g linkerd linkerd

apt update 
apt install nginx -y
apt install iptables -y
apt install curl -y
apt install dnsutils -y
apt install tcpdump -y
apt install -y wget

wget https://github.com/coredns/coredns/releases/download/v1.12.4/coredns_1.12.4_linux_amd64.tgz
tar -xf coredns_1.12.4_linux_amd64.tgz
mv coredns /bin
cat << EOF > /etc/coredns.conf
.:4153 {
  hosts {
    192.0.2.1 hello-world-service.io
  }
}
EOF
coredns -conf /etc/coredns.conf >/dev/null 2>&1 &
# test: dig @127.0.0.1 -p 4153 hello-world-service.io

sed -i 1s/^/#/ /etc/nginx/nginx.conf
sed -i "2i\user linkerd;" /etc/nginx/nginx.conf
echo '    server {
        listen       4140;
        location / {
            proxy_pass  https://linkerd.io/;
            
            proxy_ssl_server_name on;
            proxy_ssl_name linkerd.io;
            proxy_ssl_verify off;
            proxy_ssl_protocols TLSv1.2 TLSv1.3;
            proxy_ssl_ciphers HIGH:!aNULL:!MD5;
            proxy_set_header Host "linkerd.io";
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }
    }' > /etc/nginx/conf.d/linkerd.conf
nginx
# test: curl 127.0.0.1:4140

# PREROUTING
iptables -t nat -N PROXY_INIT_REDIRECT
iptables -t nat -A PROXY_INIT_REDIRECT -p tcp --match multiport --dports 22 -j RETURN
iptables -t nat -A PROXY_INIT_REDIRECT -p tcp -j REDIRECT --to-port 4143
iptables -t nat -A PREROUTING -j PROXY_INIT_REDIRECT

# OUTPUT
iptables -t nat -N PROXY_INIT_OUTPUT
iptables -t nat -A PROXY_INIT_OUTPUT -m owner --uid-owner 2102 -j RETURN
iptables -t nat -A PROXY_INIT_OUTPUT -p udp --dport 53 -j REDIRECT --to-port 4153
iptables -t nat -A PROXY_INIT_OUTPUT -p tcp -d 192.0.2.1 -j REDIRECT --to-port 4140
iptables -t nat -A PROXY_INIT_OUTPUT -o lo -j RETURN
# iptables -t nat -A PROXY_INIT_OUTPUT -p tcp --match multiport --dports <ports> -j RETURN
iptables -t nat -A PROXY_INIT_OUTPUT -p tcp -j REDIRECT --to-port 4140
iptables -t nat -A OUTPUT -j PROXY_INIT_OUTPUT

curl hello-world-service.io 
# now you can get linkerd.io response
```

## Validate the feasibility of HTTPS proxying with "DNS resolution deferred to the proxy layer" using curl, CoreDNS, and Envoy:
![](../pic/dns_search_https.svg)

1. **Initiate Request**: `curl` accesses `https://linkerd.io/`.
2. **Custom DNS Resolution**: Configure CoreDNS to resolve `linkerd.io` to a fixed virtual IP address, `192.0.2.1`.
3. **Traffic Redirection**: Use `iptables` (or an equivalent mechanism) on the local host to redirect traffic destined for `192.0.2.1:443` to `127.0.0.1:4140`, where Envoy is listening.
4. **SNI-Aware Proxying**: During the TLS handshake, Envoy uses the `tls_inspector` listener filter to extract the SNI (i.e., `linkerd.io`) and dynamically resolves its real IP address.
5. **Dynamic Forwarding**: Envoy establishes an HTTPS connection to the actual backend of `linkerd.io` and subsequently performs transparent TCP forwarding without inspecting or modifying application-layer content.

```shell
docker pull ubuntu:25.04
docker run --cap-add=NET_ADMIN -it --name https ubuntu:25.04 /bin/bash

groupadd -g 2102 linkerd && useradd -u 2102 -g linkerd linkerd

apt update
apt install -y wget
apt install -y gpg
wget -O- https://apt.envoyproxy.io/signing.key | gpg --dearmor -o /etc/apt/keyrings/envoy-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/envoy-keyring.gpg] https://apt.envoyproxy.io jammy main" | tee /etc/apt/sources.list.d/envoy.list
apt update
apt install -y envoy
apt install -y iptables 
apt install -y curl 
apt install -y dnsutils 
apt install -y tcpdump
wget https://github.com/coredns/coredns/releases/download/v1.12.4/coredns_1.12.4_linux_amd64.tgz
tar -xf coredns_1.12.4_linux_amd64.tgz
mv coredns /bin
chmod o+x /bin/coredns
cat << EOF > /etc/coredns.conf
.:4153 {
  hosts {
    192.0.2.1 linkerd.io
  }
}
EOF
coredns -conf /etc/coredns.conf >/dev/null 2>&1 &
# test: dig @127.0.0.1 -p 4153 linkerd.io

# https://www.envoyproxy.io/docs/envoy/latest/configuration/listeners/network_filters/sni_dynamic_forward_proxy_filter
cat << EOF > /etc/envoy.yaml
admin:
  address:
    socket_address:
      protocol: TCP
      address: 127.0.0.1
      port_value: 9901
static_resources:
  listeners:
  - name: listener_0
    address:
      socket_address:
        protocol: TCP
        address: 0.0.0.0
        port_value: 4140
    listener_filters:
    - name: envoy.filters.listener.tls_inspector
      typed_config:
        "@type": type.googleapis.com/envoy.extensions.filters.listener.tls_inspector.v3.TlsInspector
    filter_chains:
    - filters:
      - name: envoy.filters.network.sni_dynamic_forward_proxy
        typed_config:
          "@type": type.googleapis.com/envoy.extensions.filters.network.sni_dynamic_forward_proxy.v3.FilterConfig
          port_value: 443
          dns_cache_config:
            name: dynamic_forward_proxy_cache_config
            dns_lookup_family: V4_ONLY
      - name: envoy.tcp_proxy
        typed_config:
          "@type": type.googleapis.com/envoy.extensions.filters.network.tcp_proxy.v3.TcpProxy
          stat_prefix: tcp
          cluster: dynamic_forward_proxy_cluster
  clusters:
  - name: dynamic_forward_proxy_cluster
    lb_policy: CLUSTER_PROVIDED
    cluster_type:
      name: envoy.clusters.dynamic_forward_proxy
      typed_config:
        "@type": type.googleapis.com/envoy.extensions.clusters.dynamic_forward_proxy.v3.ClusterConfig
        dns_cache_config:
          name: dynamic_forward_proxy_cache_config
          dns_lookup_family: V4_ONLY
EOF
runuser -l linkerd -c "envoy -c /etc/envoy.yaml" >/dev/null 2>&1 &

# PREROUTING
iptables -t nat -N PROXY_INIT_REDIRECT
iptables -t nat -A PROXY_INIT_REDIRECT -p tcp --match multiport --dports 22 -j RETURN
iptables -t nat -A PROXY_INIT_REDIRECT -p tcp -j REDIRECT --to-port 4143
iptables -t nat -A PREROUTING -j PROXY_INIT_REDIRECT

# OUTPUT
iptables -t nat -N PROXY_INIT_OUTPUT
iptables -t nat -A PROXY_INIT_OUTPUT -m owner --uid-owner 2102 -j RETURN
iptables -t nat -A PROXY_INIT_OUTPUT -p udp --dport 53 -j REDIRECT --to-port 4153
iptables -t nat -A PROXY_INIT_OUTPUT -p tcp -d 192.0.2.1 -j REDIRECT --to-port 4140
iptables -t nat -A PROXY_INIT_OUTPUT -o lo -j RETURN
# iptables -t nat -A PROXY_INIT_OUTPUT -p tcp --match multiport --dports <ports> -j RETURN
iptables -t nat -A PROXY_INIT_OUTPUT -p tcp -j REDIRECT --to-port 4140
iptables -t nat -A OUTPUT -j PROXY_INIT_OUTPUT

curl https://linkerd.io/ 
# now you can get linkerd.io response
```

