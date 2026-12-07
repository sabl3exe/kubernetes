# Kubernetes Webserver Infrastructure Lab — Oracle Cloud, Tailscale and K3s

Hands-on infrastructure lab deployed on Oracle Cloud Infrastructure (OCI), using Tailscale for private access, K3s for Kubernetes orchestration, Traefik for ingress routing, and NGINX as a web workload. The focus is **deploying fundamental infrastructure and applying basic, demonstrable hardening measures**, with documented configuration and verification.

> **Current documented state (2026-12-07):** Existing private Tailscale administration remains in place. Public application access was added at **`kube.sabl3.dev`** via Cloudflare Access and Tunnel to Traefik → NGINX. Email authentication and Independent MFA were validated through NGINX; a custom WAF block was attributed to its rule in Cloudflare Security Events. [Cloudflare deployment record](docs/07-cloudflare/README.md). Ingress and egress workload microsegmentation are now deployed and validated for the tested NGINX paths. [Microsegmentation milestone](docs/08-workload-microsegmentation/README.md).

## Verified foundational security measures

- Implemented and validated NGINX ingress and default-deny egress NetworkPolicies, preserving authorized application delivery and restricting tested direct pod, API, DNS and external connections. [Workload microsegmentation](docs/08-workload-microsegmentation/README.md).

- Enforced Cloudflare Independent MFA for the tested application flow; verified incorrect-code rejection and successful authentication through NGINX. [MFA implementation and validation](docs/07-cloudflare/independent-mfa.md).

- Added Cloudflare application delivery with Access authentication, an outbound Tunnel, managed WAF, and a validated custom sensitive-path block at `kube.sabl3.dev`. [Cloudflare deployment and evidence](docs/07-cloudflare/README.md).
- Installed and enabled Linux auditd with Ansible; confirmed seven security-focused file/directory watch rules loaded in the kernel and inspected local log-rotation settings. [Auditd hardening record](docs/05-security/ubuntu-auditd-hardening.md).
- Automated Ubuntu unattended-upgrade configuration and APT timer enablement with Ansible; prevented unattended OS reboots on the single-node K3s host. [Patch-management record](docs/05-security/ubuntu-automatic-updates.md).
- Automated four OpenSSH authentication controls using an Ansible playbook; the configuration update, syntax-check handler, SSH reload, and fresh non-root SSH login succeeded. [Ansible SSH hardening](ansible/README.md).
- Disabled unused Ubuntu `rpcbind.socket` and `rpcbind.service` after inspecting systemd dependencies, NFS mounts, and registered RPC programs; confirmed no TCP/UDP port 111 listeners remained. [Host hardening record](docs/05-security/ubuntu-rpcbind-hardening.md).
- Disabled direct root SSH login using an OpenSSH configuration drop-in; verified `permitrootlogin no` and a successful fresh non-root SSH connection. [Ubuntu SSH hardening](docs/05-security/ubuntu-ssh-hardening.md).
- Replaced the unrestricted Tailscale general access grant with a rule for two authorized tailnet devices to reach the cloud server on TCP 22 and 443; verified HTTPS availability and a failed TCP 6443 test over Tailscale. [Access-control record](docs/01-tailscale/access-control-hardening.md).
- Migrated administration from temporary public SSH bootstrap to private SSH access over Tailscale.
- Configured outbound access through an OCI NAT Gateway and removed the bootstrap Internet Gateway (as recorded in the migration tests).
- Terminated client HTTPS at Traefik using a trusted certificate stored as a Kubernetes TLS Secret, with restricted certificate key-file permissions on the VM.
- Kept credential material and identifying infrastructure details out of the documented manifests and published evidence wherever verified.


## Current topology

```mermaid
flowchart LR
  Browser[Internet browser] --> CF[Cloudflare edge: Access + MFA / WAF]
  CF --> Tunnel[Cloudflare Tunnel connector]
  Tunnel -->|127.0.0.1:80| Traefik[Traefik / OCI K3s]
  Admin[Approved admin devices] -->|Private Tailscale SSH| VM[OCI Ubuntu VM]
  VM --> Traefik
  Traefik -->|HTTP TCP 8080 allowed| N[NGINX Pod: ingress and egress policies]
  VM -->|Egress| NAT[OCI NAT Gateway]
  NAT --> Internet((Internet))
```

The NAT Gateway provides outbound connectivity, while Tailscale supplies the private administration overlay. Historical provisioning screenshots document the initial networking configuration.

## Milestones

| Phase | State | Evidence |
| --- | --- | --- |
| Local Windows ↔ Ubuntu Tailscale | Verified | Eight successful ICMP replies, machine status |
| OCI VCN, VM and initial SSH bootstrap | Completed (historical IGW path) | Earlier OCI and SSH screenshots |
| SSH over Tailscale to OCI VM | Verified | Tailnet ping and SSH login |
| NAT outbound path and removal of Internet Gateway | Reported/tested during migration | Cloud configuration screenshots and connection tests |
| k3s installation | Verified | Installer output |
| k3s single-node readiness | Verified | `kubectl get nodes -o wide` |
| Traefik controller and service | Verified running | `kubectl get pods -n kube-system`, `kubectl get svc traefik -n kube-system`, `kubectl get ingressclass` |
| NGINX Ingress resource | Verified, class `traefik` | 2026-11-10 Traefik-to-NGINX HTTP 200 |
| NGINX pod and Service | Verified Running / ClusterIP | 2026-11-09 all-pods and all-services inventory |
| HTTP access to NGINX via tailnet IP | Verified | 2026-11-09 `curl -I` returned HTTP 200 and NGINX server header |
| Traefik-to-NGINX routing | Verified | 2026-11-10 in-cluster curl to Traefik Service returned NGINX HTTP 200 |
| **Phase 6 — private HTTPS/TLS** | **Verified from Windows client** | TLS certificate, Kubernetes Secret, Traefik HTTPS Ingress, Windows browser encrypted and `curl.exe` HTTP 200; [evidence](docs/06-https-tls/README.md) |
| **Tailscale access-control hardening** | **Restricted grant applied and tested** | Wildcard grant removed; HTTPS works; TCP 6443 refused via Tailscale; [validation record](docs/01-tailscale/access-control-hardening.md) |
| **Ubuntu SSH hardening** | **Direct root SSH login disabled and verified** | Effective OpenSSH setting `permitrootlogin no`; new non-root SSH login succeeded; [record](docs/05-security/ubuntu-ssh-hardening.md) |
| **Ubuntu rpcbind hardening** | **Service disabled; port closure verified** | `rpcbind.service` and `rpcbind.socket` inactive/disabled; `ss` confirms no TCP/UDP 111 listeners; [record](docs/05-security/ubuntu-rpcbind-hardening.md) |
| **Ansible-managed SSH hardening** | **Deployed and remote login verified** | Four OpenSSH authentication settings applied; validation/reload handlers ran; new SSH session succeeded; [automation record](ansible/README.md) |
| **Ansible unattended-upgrades hardening** | **Applied successfully** | Daily updates and timers configured; unattended reboot prevention changed; recap `ok=4 changed=1 failed=0`; [record](docs/05-security/ubuntu-automatic-updates.md) |
| **Ansible auditd host auditing** | **Rules installed and active** | auditd deployed; seven active kernel watch rules; log rotation reviewed; [record](docs/05-security/ubuntu-auditd-hardening.md) |
| **Cloudflare Access + Tunnel + WAF** | **Application delivery & WAF block verified** | `kube.sabl3.dev` authenticated to NGINX; custom `/.git/config` block attributed in Security Events; [record](docs/07-cloudflare/README.md) |
| **Cloudflare Independent MFA** | **Positive and negative tests passed** | Invalid TOTP rejected; valid TOTP accepted; NGINX loaded; [record](docs/07-cloudflare/independent-mfa.md) |

| **Workload microsegmentation** | **Ingress and egress validated** | Before/after connectivity tests, EndpointSlice and packet capture, corrected port 8080; [record](docs/08-workload-microsegmentation/validation.md) |

## Ansible automation

- [SSH authentication hardening playbook](ansible/playbooks/harden-ssh.yml)
- [Ubuntu unattended-upgrades playbook](ansible/playbooks/harden-updates.yaml)
- [Host auditd hardening playbook](ansible/playbooks/harden-auditd.yaml)
- [Sanitized inventory template](ansible/inventory.example.ini)
- [Deployment rationale and evidence](ansible/README.md)

## Reusable manifests

- [NGINX ingress NetworkPolicy](manifests/network-policies/nginx-ingress-policy.yaml) — permits selected Traefik pods on TCP/8080.
- [NGINX egress NetworkPolicy](manifests/network-policies/nginx-egress-policy.yaml) — default-deny new outbound connections for NGINX.

- [NGINX Ingress (Traefik)](manifests/nginx-ingress.yaml) — observed wildcard-host HTTP `/` routing to `nginx-service:80`.
- [HTTPS Ingress template](manifests/nginx-https-ingress.yaml.tpl) — requires variable expansion before applying; does not reveal hostname.
- [NGINX ClusterIP Service](manifests/nginx-service.yaml) — sanitized declarative YAML from the observed live Service; port 80 forwards to targetPort 8080, selecting `app: nginx`. This manifest records the observed Service configuration.

## Documentation

- [Zero Trust workload microsegmentation](docs/08-workload-microsegmentation/README.md)
- [Security validation matrix](docs/08-workload-microsegmentation/validation.md)
- [NetworkPolicy troubleshooting and remediation](docs/08-workload-microsegmentation/troubleshooting.md)

- [Architecture and migration decisions](docs/architecture.md)
- [Tailscale deployment](docs/01-tailscale/README.md)
- [Tailscale Zero Trust access-control hardening and validation](docs/01-tailscale/access-control-hardening.md)
- [Ubuntu SSH authentication hardening and evidence](docs/05-security/ubuntu-ssh-hardening.md)
- [Ansible SSH automation implementation](ansible/README.md)
- [Ubuntu automatic updates Ansible deployment](docs/05-security/ubuntu-automatic-updates.md)
- [Ubuntu auditd deployment and active-rule verification](docs/05-security/ubuntu-auditd-hardening.md)
- [Cloudflare Access, Tunnel and WAF deployment](docs/07-cloudflare/README.md)
- [Cloudflare Independent MFA implementation](docs/07-cloudflare/independent-mfa.md)
- [Cloudflare validation evidence register](docs/07-cloudflare/evidence.md)
- [Ubuntu rpcbind service hardening and redacted evidence](docs/05-security/ubuntu-rpcbind-hardening.md)
- [OCI network history and troubleshooting](docs/02-oracle-cloud/networking.md)
- [OCI SSH troubleshooting](docs/02-oracle-cloud/ssh-and-troubleshooting.md)
- [k3s installation and verification](docs/03-kubernetes/README.md)
- [Traefik and ingress status](docs/04-reverse-proxy/README.md)
- [Phase 5 — workload and Ingress verification](docs/04-reverse-proxy/phase-5-verification.md)
- [Phase 6 — HTTPS/TLS deployment, verification and security notes](docs/06-https-tls/README.md)
- [Evidence inventory and publication guidelines](screenshots/README.md)
- [Change history](CHANGELOG.md)

## Screenshot evidence

Previously committed proof remains under [screenshots/01-tailscale](screenshots/01-tailscale) and [screenshots/02-oracle-cloud](screenshots/02-oracle-cloud). Phase 6 redacted terminal/browser screenshots are committed under [screenshots/06-https-tls](screenshots/06-https-tls/README.md), with an inventory and links. See [the evidence index](screenshots/README.md).

**Publishing policy:** Private keys, credentials, authentication tokens and sensitive account details are excluded from published materials.

## Project outcome

The lab demonstrates a Kubernetes webserver hosted on OCI, private administrative access through Tailscale, and authenticated application access through Cloudflare Access and Tunnel with selected WAF protections. Configuration examples and sanitized verification notes accompany the deployment documentation.
