# Phase 05 — Foundational Security Measures

This lab demonstrates fundamental security controls supporting a Kubernetes webserver deployed in Oracle Cloud Infrastructure.

## Verified measures

- Established private SSH administration over Tailscale.
- Disabled direct root SSH login using `PermitRootLogin no`; confirmed the effective setting and successful non-root SSH access. [Ubuntu SSH hardening](ubuntu-ssh-hardening.md).
- Later automated the OpenSSH authentication baseline (root login, password, keyboard-interactive and public-key settings) using Ansible; the update and SSH reload succeeded with a new non-root SSH login afterward. [Ansible deployment record](../../ansible/README.md).
- Automated Ubuntu unattended-upgrades configuration, ensured both APT timers are enabled and active, and disabled unattended OS reboots. [Ubuntu patch-management deployment](ubuntu-automatic-updates.md).
- Installed Linux `auditd` and configured seven narrow host configuration watches using Ansible; verified the rules in the kernel and inspected log rotation. [Ubuntu auditd deployment](ubuntu-auditd-hardening.md).
- Disabled unused `rpcbind` and its systemd socket after dependency review; confirmed TCP/UDP port 111 had no listeners. [Ubuntu rpcbind hardening](ubuntu-rpcbind-hardening.md).
- Applied a least-privilege Tailscale access grant for two authorized devices, the tagged cloud server, and TCP 22/443. [Policy change and validation](../01-tailscale/access-control-hardening.md).
- Migrated outbound connectivity to an OCI NAT Gateway and removed the initial Internet Gateway, as recorded in the network migration tests.
- Generated a certificate for the existing Tailscale hostname and verified root ownership and file permissions of `600`.
- Created a Kubernetes TLS Secret in the `webserver` namespace and configured Traefik HTTPS termination.
- Verified encrypted HTTPS and the NGINX response from a separate Windows Tailscale client.

## Cloudflare application security — December 2026

A Cloudflare Tunnel and self-hosted Access application now deliver the NGINX webserver at `kube.sabl3.dev`. The Managed Free Ruleset is enabled and the custom rule blocking selected sensitive-file paths was shown firing in Security Events. The private Tailscale administrative path remains separate. [Cloudflare deployment record](../07-cloudflare/README.md).

## Security architecture

Tailscale supplies the private networking overlay. OCI networking provides the outbound path through NAT. Kubernetes Services support application discovery, and Traefik handles ingress routing and HTTPS termination.

For commands and evidence, see [Phase 6 — HTTPS/TLS deployment](../06-https-tls/README.md).
