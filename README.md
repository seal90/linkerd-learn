Based on Linkerd's official documentation, I have analyzed Linkerd Traffic Interception via iptables and Linkerd Communication Workflow, using actual running Kubernetes objects as reference. The findings are compiled in the document below.

I would greatly appreciate your review of the workflow I've documented to verify its accuracy. Please feel free to point out any inaccuracies or gaps.

During this analysis, I identified two potential optimization opportunities for further discussion:

1. Dynamic Routing Rules

    Extract field values (e.g., version) from request context—such as headers or query parameters—normalize them (e.g., convert to uppercase), and assign them to named variables (e.g., VERSION). These variables can then be interpolated in backendRefs to dynamically construct the target service name (e.g., hello-world-service-${VERSION}). If the resolved service does not exist, the request automatically falls back to a predefined default backend, ensuring it is always handled.
    
    This pattern is already partially reflected in Linkerd's Target Instance Selection phase and could enable advanced use cases like canary releases or version-based routing.

2. Deferring DNS Resolution to the Linkerd Proxy

    Instead of resolving the destination at the application layer, the initial DNS query from the application could return a placeholder (e.g., 192.0.2.1), while the actual target address is resolved by the linkerd-proxy using the original hostname at request time. This decouples the application from service discovery logic. However, it introduces complexity in HTTPS scenarios—particularly around SNI handling and certificate validation.

    I did not find explicit documentation in Linkerd's official resources regarding “double DNS lookups” or such deferred resolution strategies.To the Linkerd team: Have you evaluated DNS optimization approaches like this? What are the key design trade-offs involved?

# [Linkerd_Traffic_Interception_via_iptables](doc/Linkerd_Traffic_Interception_via_iptables.md)

# [Linkerd_Communication_Workflow](doc/Linkerd_Communication_Workflow.md)

# [Linkerd_DNS_resolution_optimisation](doc/Linkerd_DNS_resolution_optimisation.md)