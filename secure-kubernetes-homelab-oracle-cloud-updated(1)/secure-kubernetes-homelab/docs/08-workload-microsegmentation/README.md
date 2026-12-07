# Zero Trust workload microsegmentation

**Implemented and tested:** December 7, 2026.

## Objective

Extend the existing private OCI networking, Tailscale administrative ACLs, Cloudflare WAF, Access and MFA architecture into the Kubernetes workload network. Apply least privilege to NGINX without disrupting authenticated application delivery. This milestone focuses on network authorization, not cryptographic workload identity.

## Architecture

```mermaid
flowchart TD
  U[Authorized browser] --> C[Cloudflare Access MFA and WAF]
  C --> T[Outbound-initiated tunnel / host connector]
  T --> R[Traefik in kube-system]
  R -->|TCP 8080 allowed| N[NGINX in webserver]
  P[Unapproved test pod] -. direct connection denied .-> N
  N -. new connections denied .-> A[Kubernetes API / DNS / other pods / Internet]
  M[Approved management computers] -->|Tailscale ACLs and SSH| H[OCI Ubuntu host]
```

The Service exposes TCP 80 and forwards to workload port 8080. Traefik-to-NGINX HTTP is the observed backend protocol. The diagram shows logical security boundaries rather than packet-level routing or universal isolation guarantees.

## Discovery and dependency mapping

Read-only inventory established running CoreDNS, Traefik, ServiceLB, metrics-server, local-path-provisioner and NGINX workloads on the single-node K3s cluster. NGINX resides in the webserver namespace. No NetworkPolicy objects were initially present. Stable selectors were verified: NGINX uses `app=nginx`; Traefik uses `app.kubernetes.io/name=traefik` in `kube-system`. Namespace metadata labels were inspected. Kube-router iptables chains were present; no disable-network-policy setting was found in the inspected configuration locations. Functional tests subsequently established enforcement.

```bash
sudo k3s kubectl get pods -A -o wide
sudo k3s kubectl get svc -A
sudo k3s kubectl get netpol -A
sudo k3s kubectl get pods -n webserver --show-labels
sudo k3s kubectl get pods -n kube-system -l app.kubernetes.io/name=traefik --show-labels
sudo k3s kubectl get namespaces --show-labels
sudo k3s kubectl get ingress -A
sudo iptables-save | grep KUBE-ROUTER | head -20
sudo k3s kubectl get endpointslices -n webserver -l kubernetes.io/service-name=nginx-service -o wide
```

## Policy implementation

- [Ingress manifest](../../manifests/network-policies/nginx-ingress-policy.yaml): selects NGINX and permits TCP/8080 from pods matching both the Traefik label and kube-system namespace.
- [Egress manifest](../../manifests/network-policies/nginx-egress-policy.yaml): selects NGINX and provides no new egress allowances.

The policies are workload-scoped, not cluster-wide. Allowed ingress response traffic remains permitted. Kubernetes NetworkPolicies are additive; label-based matching is a network authorization mechanism.

Validate and apply from the lab root:

```bash
sudo k3s kubectl apply --dry-run=server -f manifests/network-policies/nginx-ingress-policy.yaml
sudo k3s kubectl apply -f manifests/network-policies/nginx-ingress-policy.yaml
sudo k3s kubectl apply --dry-run=server -f manifests/network-policies/nginx-egress-policy.yaml
sudo k3s kubectl apply -f manifests/network-policies/nginx-egress-policy.yaml
sudo k3s kubectl get netpol -n webserver
```

Apply incrementally and test application availability after each change. Server-side dry runs validate API acceptance, not functional enforcement.

## Validation and evidence

See [validation record](validation.md) for the before/after tests and [troubleshooting record](troubleshooting.md) for the port mismatch investigation and controlled rollback.

The tested direct pod ingress path and NGINX-initiated API, Traefik, DNS and external connectivity were restricted while the operator confirmed the protected Cloudflare application remained available. The milestone is scoped to the observed traffic paths; it is not a claim of universal isolation or complete Zero Trust certification.

## References

- [Kubernetes Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)
- [K3s networking services](https://docs.k3s.io/networking/networking-services)
- [NIST SP 800-207](https://csrc.nist.gov/pubs/sp/800/207/final)
