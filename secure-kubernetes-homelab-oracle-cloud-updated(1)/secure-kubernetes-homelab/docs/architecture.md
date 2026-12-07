# Architecture and network migration decisions

## Current private administration model

```mermaid
flowchart LR
  Admin[Ubuntu admin workstation] <-->|Tailscale VPN + SSH| Server[OCI Ubuntu ARM64 VM]
  Server --> K3s[k3s single-node cluster]
  K3s --> Ingress[Traefik controller, running]
  Secret[webserver TLS Secret] --> Ingress
  Ingress -->|HTTP to backend, HTTPS tested from Windows| Web[NGINX Service and Pod]
  Server --> NAT[OCI NAT Gateway]
  NAT --> Internet((Internet: outbound only))
  Desktop[Windows desktop] -->|Private HTTPS over Tailscale verified| Ingress
```

The initial OCI connectivity path used a temporary **Internet Gateway** and key-based public SSH. The design was migrated to **Tailscale-based SSH** and **NAT for outbound connectivity**. The user subsequently confirmed successful remote access after the gateway transition and removal of the Internet Gateway. The NAT Gateway does not permit unsolicited inbound connections.

## Historical OCI build phase

The original VCN (`10.20.0.0/16`) and subnet (`10.20.1.0/24`) screenshots show a subnet labeled *Public Subnet* and temporary internet gateway route selections. These depict the **bootstrap/troubleshooting timeline**, not the intended current egress path. The ingress gateway route table and the subnet route table are separate concepts.

## Current Kubernetes state

- Ubuntu 26.04.1 LTS / ARM64 guest (observed).
- k3s v1.37.2+k3s1, one Ready control-plane node (observed).
- Traefik controller/pods and service running (observed).
- NGINX Service and pod running; Traefik-selected Ingress and HTTP 200 routing confirmed on 2026-11-10.
- Tailscale certificate for current `.ts.net` hostname **issued 2026-11-11** and stored with root-only access.
- `webserver/nginx-tailscale-tls` and `nginx-https-ingress` deployed and verified via kubectl on 2026-11-11; old HTTP Ingress retained.
- TLS 1.3 certificate chain/SAN validation and HTTP/2 200 from NGINX observed on 2026-11-12, **from OCI VM only**.
- **2026-11-12:** After the obsolete Tailscale Serve HTTPS proxy was reset, Windows directly connected via HTTPS over Tailscale, browser displayed **Connection Is Encrypted**, and Windows `curl.exe -vI` returned `HTTP/1.1 200 OK` from NGINX.

## Security boundaries

- Tailscale provides the private network transport, while SSH authentication and Kubernetes access controls serve distinct purposes.
- The OCI NAT Gateway supports outbound connectivity, and Tailscale provides the private management path.
- Review VNIC public IP, OCI security list/NSG rules, gateway attachments, firewall, Tailnet ACLs and any Tailscale Funnel/Serve configuration.
- Keep real authentication keys, private keys, full cloud OCIDs and account identity out of GitHub.

## Verified HTTPS deployment

Private HTTPS is demonstrated from Windows. [Phase 6](06-https-tls/README.md) documents the certificate, ingress routing, client verification, and resolution of the Tailscale Serve collision.

## Cloudflare application delivery added — December 1–2, 2026

The original administration and Tailscale connectivity model remains in place. A separate **public application path** was introduced for `kube.sabl3.dev`:

```text
Internet browser → Cloudflare proxy / Access / WAF → Cloudflare Tunnel
               → 127.0.0.1:80 on OCI VM → Traefik → NGINX
```

Cloudflare Access prompted for sign-in; a successful authorized login delivered NGINX. A custom WAF rule denied a `/.git/config` probe and the Cloudflare event details identified the rule responsible. See [Cloudflare application-security documentation](07-cloudflare/README.md).

**Design principle:** The Tailscale overlay remains the private administrative plane. The Cloudflare-proxied hostname is the application plane; Cloudflare does not receive SSH/K3s administrative interfaces via the documented Tunnel route. A local HTTP origin is used only between the host's `cloudflared` connector and the local Traefik endpoint. Tailscale requests do not traverse Cloudflare WAF.

This entry records the intended separation and observed successful tests; it is not a comprehensive OCI inbound network/security-list audit.

## Workload microsegmentation — December 7, 2026

NGINX now has a workload-scoped ingress policy authorizing Traefik in kube-system on TCP/8080 and a default-deny egress policy. Direct pod ingress and selected outbound paths were tested before and after enforcement. Protected Cloudflare application delivery remained functional. See [implementation and validation](08-workload-microsegmentation/README.md).
