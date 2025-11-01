# Linkerd_Traffic_Interception_via_iptables

## Different Pod Communication
[https://linkerd.io/2.18/reference/iptables/](https://linkerd.io/2.18/reference/iptables/)

![](../pic/iptables_different_pord.svg)

`hello-world-call` → `hello-world-service` via Linkerd

### [hello-world-call Request Package]
+ **[hello-world-call]** Generate request package  
    - Packet: `src=10.244.0.1:9003 → dst=10.96.0.2:8080`  
    - _Assuming the source (ephemeral) port is 9003._
+ **[1]** — (The package passes through here.)
+ **[OUTPUT]** Target address redirected to `127.0.0.1:4140`  
    - Applied iptables rule:  
		```bash
		iptables -t nat -A PROXY_INIT_OUTPUT -p tcp -j REDIRECT --to-port 4140
		```
	- Resulting packet (DNAT): `src=10.244.0.1:9003 → dst=127.0.0.1:4140`  
    - **Tip**: IPVS hooks at `NF_IP_PRI_NAT_DST + 1`, so IPVS **does not interfere** here.

		```c
		# https://github.com/torvalds/linux/blob/master/net/netfilter/ipvs/ip_vs_core.c
		static const struct nf_hook_ops ip_vs_ops4[] = {
			/* After packet filtering, change source only for VS/NAT */
			{
				.hook		= ip_vs_out_hook,
				.pf		= NFPROTO_IPV4,
				.hooknum	= NF_INET_LOCAL_IN,
				.priority	= NF_IP_PRI_NAT_SRC - 2,
			},
			/* After packet filtering, forward packet through VS/DR, VS/TUN,
			* or VS/NAT(change destination), so that filtering rules can be
			* applied to IPVS. */
			{
				.hook		= ip_vs_in_hook,
				.pf		= NFPROTO_IPV4,
				.hooknum	= NF_INET_LOCAL_IN,
				.priority	= NF_IP_PRI_NAT_SRC - 1,
			},
			/* Before ip_vs_in, change source only for VS/NAT */
			{
				.hook		= ip_vs_out_hook,
				.pf		= NFPROTO_IPV4,
				.hooknum	= NF_INET_LOCAL_OUT,
				.priority	= NF_IP_PRI_NAT_DST + 1,
			},
			/* After mangle, schedule and forward local requests */
			{
				.hook		= ip_vs_in_hook,
				.pf		= NFPROTO_IPV4,
				.hooknum	= NF_INET_LOCAL_OUT,
				.priority	= NF_IP_PRI_NAT_DST + 2,
			},
			/* After packet filtering (but before ip_vs_out_icmp), catch icmp
			* destined for 0.0.0.0/0, which is for incoming IPVS connections */
			{
				.hook		= ip_vs_forward_icmp,
				.pf		= NFPROTO_IPV4,
				.hooknum	= NF_INET_FORWARD,
				.priority	= 99,
			},
			/* After packet filtering, change source only for VS/NAT */
			{
				.hook		= ip_vs_out_hook,
				.pf		= NFPROTO_IPV4,
				.hooknum	= NF_INET_FORWARD,
				.priority	= 100,
			},
		};

		# https://github.com/torvalds/linux/blob/master/include/uapi/linux/netfilter_ipv4.h
		enum nf_ip_hook_priorities {
			NF_IP_PRI_FIRST = INT_MIN,
			NF_IP_PRI_RAW_BEFORE_DEFRAG = -450,
			NF_IP_PRI_CONNTRACK_DEFRAG = -400,
			NF_IP_PRI_RAW = -300,
			NF_IP_PRI_SELINUX_FIRST = -225,
			NF_IP_PRI_CONNTRACK = -200,
			NF_IP_PRI_MANGLE = -150,
			NF_IP_PRI_NAT_DST = -100,
			NF_IP_PRI_FILTER = 0,
			NF_IP_PRI_SECURITY = 50,
			NF_IP_PRI_NAT_SRC = 100,
			NF_IP_PRI_SELINUX_LAST = 225,
			NF_IP_PRI_CONNTRACK_HELPER = 300,
			NF_IP_PRI_CONNTRACK_CONFIRM = INT_MAX,
			NF_IP_PRI_LAST = INT_MAX,
		};
		```

+ **[2]** — (The package passes through here.)
+ **[POSTROUTING]** — (The package passes through here.)
+ **[3]** — Go to **INPUT**  
	- **Tip**: Destination is a local address (`127.0.0.1` or pod IP) → **bypasses PREROUTING**.
+ **[INPUT]** — (The package passes through here.)
+ **[4]** — (The package passes through here.)

---

### [hello-world-call's Linkerd Request Package]
+ **[Linkerd outbound]** Linkerd generates new outbound packet after service discovery  
    - Resolved target: `10.244.0.2:8080`  
    - New packet: `src=10.244.0.1:19003 → dst=10.244.0.2:8080`  
    - _Assuming proxy outbound port is 19003._
+ **[5]** — (The package passes through here.)
+ **[OUTPUT]** Do nothing  
    - Rule:  

		```bash
		iptables -t nat -A PROXY_INIT_OUTPUT -m owner --uid-owner 2102 -j RETURN
		```

    - Traffic from proxy (UID 2102) **excluded from NAT**.
+ **[6]** — (The package passes through here.)
+ **[POSTROUTING]** — (The package passes through here.)
+ **[7]** — (The package passes through here.)
+ **[PREROUTING]** Target address redirected to `127.0.0.1:4143`  
    - Applied rule:  

		```bash
		iptables -t nat -A PROXY_INIT_REDIRECT -p tcp -j REDIRECT --to-port 4143
		```

    - DNAT: `dst=127.0.0.1:4143`
+ **[8]** — (The package passes through here.)
+ **[INPUT]** — (The package passes through here.)
+ **[9]** —(The package passes through here.)

---

### [hello-world-service's Linkerd Request Package]
+ **[Linkerd inbound]** Linkerd forwards request to local application  
    - Packet: `src=10.244.0.2:29003 → dst=10.244.0.2:8080`  
    - _Assuming inbound proxy source port is 29003._
+ **[10]** — (The package passes through here.)
+ **[OUTPUT]** Do nothing  
    - Applied rule:

		```bash
		iptables -t nat -A PROXY_INIT_OUTPUT -m owner --uid-owner 2102 -j RETURN
		```

+ **[11]** — (The package passes through here.)
+ **[POSTROUTING]** — (The package passes through here.)
+ **[12]** — Go to **INPUT**  
    - **Tip**: Local destination → **PREROUTING skipped**.
+ **[INPUT]** — (The package passes through here.)
+ **[13]** — (The package passes through here.)

---

### [hello-world-service Response Package]
+ **[hello-world-service]** Generate response packet  
    - Packet: `src=10.244.0.2:8080 → dst=10.244.0.2:29003`
+ **[14]** — (The package passes through here.)
+ **[OUTPUT]** Do nothing  
    - **Tip**: Connection is **ESTABLISHED** → NAT rules (e.g., `iptables -t nat -A PROXY_INIT_OUTPUT -p tcp -j REDIRECT --to-port 4140`) **do not apply**.  
    - **Tip**: Both endpoints are local → traffic uses `lo` interface.
+ **[15]** — (The package passes through here.)
+ **[POSTROUTING]** — (The package passes through here.)
+ **[16]** — Go to **INPUT**  
    - **Tip**: Local address → **PREROUTING bypassed**.
+ **[INPUT]** — (The package passes through here.)
+ **[17]** — (The package passes through here.)

---

### [hello-world-service's Linkerd Response Package]
+ **[Linkerd inbound]** Forward response toward caller  
    - Packet: `src=10.244.0.2:8080 → dst=10.244.0.1:19003`
+ **[18]** — (The package passes through here.)
+ **[OUTPUT]** Do nothing  
    - **Tip**: Connection is **ESTABLISHED** → NAT rules **do not apply**. 
+ **[19]** — (The package passes through here.)
+ **[POSTROUTING]** — (The package passes through here.)
+ **[20]** — (The package passes through here.)
+ **[PREROUTING]** Do nothing  
    - **Tip**: Connection is **ESTABLISHED** → ` iptables -t nat -A PROXY_INIT_REDIRECT -p tcp -j REDIRECT --to-port 4143` **not applied**.
+ **[21]** — (The package passes through here.)
+ **[INPUT]** — (The package passes through here.)
+ **[22]** — (The package passes through here.)

---

### [hello-world-call's Linkerd Response Package]
+ **[Linkerd outbound]** Send response to original application  
    - Packet: `src=127.0.0.1:4140 → dst=10.244.0.1:9003`
+ **[23]** — (The package passes through here.)
+ **[OUTPUT]** Do nothing  
    - **Tip**: Connection is **ESTABLISHED** → NAT rules **do not apply**. 
+ **[24]** — (The package passes through here.)
+ **[POSTROUTING]** — (The package passes through here.)
+ **[25]** — **SNAT applied**, then go to **INPUT**  
    - Final packet: `src=10.96.0.2:8080 → dst=10.244.0.1:9003`  
    - **Tip**: Local destination → **PREROUTING skipped**.
+ **[INPUT]** — (The package passes through here.)
+ **[26]** — (The package passes through here.)
+ **[hello-world-call]** — Call completed successfully.

---

## Intra-Pod (Same-Pod) Communication
In typical Kubernetes deployments, a Pod hosts a single service instance. When analyzing communication within the same Pod, we assume the workload calls its own service (e.g., via the service's ClusterIP or localhost).

When multiple services are deployed within a single Pod for communication, Linkerd may only partially support—or even completely fail to provide—service mesh capabilities (such as traffic management and observability). Therefore, **deploying multiple services in a single Pod is not recommended.**

---

### Loopback Communication: 
![](../pic/iptables_same_loopback.svg)

`hello-world-call` → `hello-world-call` via `127.0.0.1`

#### **[hello-world-call Request Package]**
+ **[hello-world-call]** Generate request packet  
    - Packet: `src=127.0.0.1:9003 → dst=127.0.0.1:8080`  
    - _Assuming the source (ephemeral) port is 9003._
+ **[1]** — (The package passes through here.)
+ **[OUTPUT]** Do nothing  
    - iptables rule explicitly skips loopback traffic:  

		```bash
		iptables -t nat -A PROXY_INIT_OUTPUT -o lo -j RETURN
		```

    - No redirection or NAT applied.
+ **[2]** — (The package passes through here.)
+ **[POSTROUTING]** — (The package passes through here.)
+ **[3]** — Go to **INPUT**  
    - **Tip**: Traffic uses loopback (`127.0.0.1`) → **bypasses PREROUTING** entirely.
+ **[INPUT]** — (The package passes through here.)
+ **[4]** — (The package passes through here.)

---

#### **[hello-world-call Response Package]**
+ **[hello-world-call]** Generate response packet  
    - Packet: `src=127.0.0.1:8080 → dst=127.0.0.1:9003`
+ **[5]** — (The package passes through here.)
+ **[OUTPUT]** Do nothing  
    - **Tip**: Connection is **ESTABLISHED** → no NAT rules match; proxy interception skipped.
+ **[6]** — (The package passes through here.)
+ **[POSTROUTING]** — (The package passes through here.)
+ **[7]** — Go to **INPUT**  
    - **Tip**: Loopback traffic → **PREROUTING not involved**.
+ **[INPUT]** — (The package passes through here.)
+ **[8]** — (The package passes through here.)
+ **[hello-world-call]** — End of loopback communication.

---

### **ClusterIP Communication:**
![](../pic/iptables_same_cluster_ip.svg)

`hello-world-call` → `hello-world-call` via ClusterIP `10.96.0.1`

---

#### **[hello-world-call Request Package]**
+ **[hello-world-call]** Generate request packet  
    - Packet: `src=10.244.0.1:9003 → dst=10.96.0.1:8080`  
    - _Assuming ephemeral source port is 9003._
+ **[1]** — (The package passes through here.)
+ **[OUTPUT]** Target address redirected to `127.0.0.1:4140`  
    - Applied iptables rule:  

		```bash
		iptables -t nat -A PROXY_INIT_OUTPUT -p tcp -j REDIRECT --to-port 4140
		```

    - DNAT result: `src=10.244.0.1:9003 → dst=127.0.0.1:4140`  
+ **[2]** — (The package passes through here.)
+ **[POSTROUTING]** — (The package passes through here.)
+ **[3]** — Go to **INPUT**  
    - **Tip**: Destination is local (`127.0.0.1`) → **PREROUTING is bypassed**.
+ **[INPUT]** — (The package passes through here.)
+ **[4]** — (The package passes through here.)

---

#### **[hello-world-call's Linkerd Request Package]**
+ **[Linkerd outbound]** Linkerd resolves service and forwards to local endpoint  
    - Service discovery resolves `10.96.0.1:8080` → `10.244.0.1:8080` (self)  
    - New packet: `src=10.244.0.1:19003 → dst=10.244.0.1:8080`  
    - _Assuming proxy outbound port is 19003._
+ **[5]** — (The package passes through here.)
+ **[OUTPUT]** Do nothing  
    - Rule:  

		```bash
		iptables -t nat -A PROXY_INIT_OUTPUT -m owner --uid-owner 2102 -j RETURN
		```

    - Traffic from proxy (UID 2102) **excluded from NAT**.
+ **[6]** — (The package passes through here.)
+ **[POSTROUTING]** — (The package passes through here.)
+ **[7]** — (The package passes through here.)
+ **[INPUT]** — (The package passes through here.)
+ **[8]** — (The package passes through here.)

---

#### **[hello-world-call Response Package]**
+ **[hello-world-call]** Generate response packet  
    - Packet: `src=10.244.0.1:8080 → dst=10.244.0.1:19003`
+ **[9]** — (The package passes through here.)
+ **[OUTPUT]** Do nothing  
    - **Tip**: Connection is **ESTABLISHED** → NAT rules (e.g., `REDIRECT --to-port 4140`) **do not apply**.
+ **[10]** — (The package passes through here.)
+ **[POSTROUTING]** — (The package passes through here.)
+ **[11]** — Go to **INPUT**  
    - **Tip**: Local destination → **PREROUTING skipped**.
+ **[INPUT]** — (The package passes through here.)
+ **[12]** — (The package passes through here.)

---

#### **[hello-world-call's Linkerd Response Package]**
+ **[Linkerd outbound]** Proxy sends response back to original caller  
    - Packet: `src=127.0.0.1:4140 → dst=10.244.0.1:9003`
+ **[13]** — (The package passes through here.)
+ **[OUTPUT]** Do nothing  
    - **Tip**: Connection is **ESTABLISHED** → NAT rules **do not apply**.
+ **[14]** — (The package passes through here.)
+ **[POSTROUTING]** — (The package passes through here.)
+ **[15]** — **SNAT applied**, then go to **INPUT**  
    - Final packet: `src=10.96.0.1:8080 → dst=10.244.0.1:9003`  
    - **Tip**: Local destination → **PREROUTING bypassed**.
+ **[INPUT]** — (The package passes through here.)
+ **[16]** — (The package passes through here.)
+ **[hello-world-call]** — End of ClusterIP self-call.

---

