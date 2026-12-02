# Cloudflare Zero Trust Application Delivery & WAF — Kubernetes Webserver

**Implemented:** December 1–2, 2026  
**Domain:** `sabl3.dev`  
**Published application:** `kube.sabl3.dev`  
**Origin:** Existing OCI Ubuntu VM, single-node K3s, Traefik Ingress, NGINX  
**Scope:** Cloudflare application delivery and edge-level HTTP security; Tailscale administration remains private.

## Independent MFA — December 2, 2026

Cloudflare Independent MFA was added to the application access flow. A browser challenge, rejection of an intentionally incorrect authenticator code, successful verification and subsequent NGINX delivery were demonstrated. See [implementation and validation](independent-mfa.md).

## Executive summary

Extended the original **Tailscale-only Kubernetes webserver** to support controlled web delivery through Cloudflare without intentionally exposing an OCI origin listener directly to the Internet. A named Cloudflare Tunnel connector runs on the OCI Ubuntu server and sends outbound traffic to Cloudflare. The `kube.sabl3.dev` hostname is mapped to a local HTTP origin at `http://127.0.0.1:80`.

Cloudflare Access applies an identity-based authorization policy to the published hostname. The zone's Cloudflare Managed Free Ruleset and bot controls are enabled. A custom WAF rule blocks HTTP requests targeting specific potentially sensitive configuration paths. A deliberately selected `/.git/config` request produced a Cloudflare block page and a Security Event explicitly attributing the block to that custom rule.

**The private Tailscale administrative path was retained.** It is not published through Cloudflare, nor does using Cloudflare imply that Tailscale traffic traverses Cloudflare's WAF.

## Architectural intent: Separate administration and application traffic

```mermaid
flowchart TB
    User[Internet browser] -->|HTTPS kube.sabl3.dev| Edge[Cloudflare edge / proxied DNS]
    Edge --> Access[Cloudflare Access: identity policy + MFA]
    Edge --> WAF[Managed & custom WAF / bot controls]
    Access -. edge security processing .-> WAF
    WAF --> Tunnel[Cloudflare Tunnel: outbound connector]
    Tunnel -->|HTTP to 127.0.0.1:80| Traefik[Traefik on OCI / K3s]
    Traefik --> Service[NGINX ClusterIP Service]
    Service --> Pod[NGINX Pod]
    Admin[Authorized admin laptop / desktop] -->|Tailscale private SSH| VM[OCI Ubuntu VM]
    VM --> K3s[K3s administration]
    VM -. hosts .-> Tunnel
    VM -. hosts .-> Traefik
```

This is a **conceptual security-flow diagram**. It depicts the roles of Cloudflare Access and the WAF, not a claim about the exact order of every Cloudflare request-processing phase.

| Plane / surface | Entry point | Control | Intent |
| --- | --- | --- | --- |
| Public application | `https://kube.sabl3.dev` | Cloudflare proxy, Access, WAF and Tunnel | Authenticated, inspected web access |
| Private administration | Tailnet IP / private Tailscale hostname | Tailscale network policy + SSH key authentication | Restricted server administration |
| OCI service origin | `http://127.0.0.1:80` from connector on same host | Host-local HTTP listener / K3s Traefik | Backend for published application |

**Important boundary:** WAF and Access protect requests that use the Cloudflare-proxied application route. They do **not** automatically protect direct Tailscale-to-application requests. The intended OCI design does not require opening inbound Internet ports for the tunnel, but this milestone did not perform a new complete external-exposure audit.

## Components and observed configuration

| Component | Observed configuration | Evidence |
| --- | --- | --- |
| Domain | `sabl3.dev`, Cloudflare DNS and registration Active | Cloudflare zone overview screenshot |
| Tunnel | `sabl3-k3s-webserver`; Cloudflare dashboard reported connector connected | Tunnel connection screenshot |
| Tunnel application route | Hostname `kube.sabl3.dev` published to `http://127.0.0.1:80` | Routes screenshot |
| Cloudflare Access application | Self-hosted app `kube` protecting `kube.sabl3.dev` | Applications dashboard screenshot |
| Access policy | `Kubernetes Authorized Users` — Allow policy; one rule shown | Policy/application screenshots |
| Managed WAF | Cloudflare Managed Free Ruleset enabled; UI listed 44 rules | WAF ruleset screenshots |
| Custom WAF | `Block Sensitive Configuration Files`, action **Block**, status **Active** in setup | Rule configuration screenshot and Security Event |
| Additional bot controls | AI Labyrinth and Bot Fight Mode toggles enabled | Cloudflare Security Settings screenshot |

**Access identity scope:** The configured policy is described by the operator as restricting admission to their approved email address; the screenshot of the saved policy shows one rule but does not display the selector's final value. We therefore do **not** publish an email address or claim an independent audit of the selector.

**Connector-side Access token validation:** The route overview shows “3 customized” settings, without revealing which ones. The `Protect with Access` setting, team name and application AUD were discussed during setup but **not independently confirmed enabled in the evidence**. They are intentionally omitted from the “verified” column.

## Local origin and end-to-end checks

Before publishing the route, the operator executed this command on the OCI Ubuntu server:

```bash
curl -I --max-time 5 -H 'Host: kube.sabl3.dev' http://127.0.0.1:80/
```

The captured response included:

```http
HTTP/1.1 200 OK
Content-Length: 896
Content-Type: text/html
Server: nginx/1.30.6
```

This confirms that the host-local endpoint served the NGINX response when supplied the new hostname. It does **not** prove the existence of a dedicated hostname-only Traefik Ingress rule; an existing hostless HTTP Ingress may have handled it.

The following additional checks were shown with browser screenshots:

- An unauthenticated visit to `kube.sabl3.dev` displayed the **Cloudflare Access** sign-in page.
- After successful login, the **NGINX welcome page** loaded through the published hostname.
- A later request to `https://kube.sabl3.dev/.git/config` displayed a **Cloudflare block page**.

Those observations establish the intended positive authentication/application path and an observed denied WAF request. A separate attempt using an identity *not* included in the Access Allow policy was **not** captured.

## WAF policy

The actual screenshot of the rule editor showed this expression (case-sensitive), configured for **Block**:

```text
http.request.uri.path eq "/.env"
or http.request.uri.path eq "/.git"
or starts_with(http.request.uri.path, "/.git/")
```

| Test URI path | Expected match | Rationale |
| --- | --- | --- |
| `/.env` | Yes | Prevent inadvertent disclosure of a common application configuration file |
| `/.git` | Yes | Deny the Git metadata directory root |
| `/.git/config` | Yes | Deny files below the Git metadata directory |
| `/` | No | Normal application root should not match |
| `/other/.env` | No | Rule only covers `/.env` at site root |
| `/.GIT/config` | No | The observed rule is case-sensitive |

This is **preventive hardening**. No exposed `.env` or `.git` directory was identified on this Kubernetes application. The rule applies to proxied HTTP requests within the Cloudflare zone; it does not inspect arbitrary files on Ubuntu or the Kubernetes containers.

A case-insensitive variant was discussed, but the screenshot does **not** prove it was deployed. The sample in this repository therefore matches the version actually shown in the rule editor. See [WAF rule reference](waf-custom-rule.txt).

### Independent block attribution

A December 2, 2026 Cloudflare Security Event showed a blocked request at **08:58:48 CST**. Expanded event details stated:

```text
Matched service: Custom rules
Action taken: Block
Rule: Block Sensitive Configuration Files
```

Combined with the request to `/.git/config` and the Cloudflare block page, this is direct evidence that the custom rule blocked the test. The Cloudflare Ray ID, raw ruleset IDs and rule UUID were omitted from the public record.

## Managed WAF and bot features

The Cloudflare dashboard showed the **Managed Free Ruleset** enabled and listed 44 available signatures. The first page included examples covering Log4j, Shellshock and WordPress issues. These rule entries do **not** imply that NGINX runs WordPress or Log4j.

The Security Settings screenshot also showed **AI Labyrinth** and **Bot Fight Mode** enabled. Their effectiveness was not separately tested. Bot Fight Mode may affect future automated clients, so it should be reassessed when adding API or monitoring workflows.

## Evidence register and follow-ups

See [the detailed evidence register](evidence.md) for the observed screenshots and their evidentiary limits. The public repo includes sanitized observations and diagrams; original images were not committed because some include Cloudflare team domain, event identifiers, and other deployment-specific metadata.

The milestone is **complete for this lab's current scope**: the protected hostname is reachable following Access sign-in, and the custom WAF rule denied an intentionally matched request.

**Useful future checks (not claimed complete):** test an unauthorized email identity, verify the tunnel connector's `Protect with Access` setting and AUD, check that normal application traffic continues after the WAF deployment, review the OCI origin exposure, and plan hostname-specific Traefik rules as the application portfolio grows.

## Scope across sabl3.dev

The WAF is intended as a **shared zone-level control** for `sabl3.dev` and future *proxied* web hostnames. It does not mean all future subdomains are automatically published behind this tunnel, authenticated via the `kube` policy, or inspected if they are DNS-only.

The `labs.sabl3.dev` name remains reserved for future labs and was not published during this milestone. The original Tailscale management path stays separate by design.
