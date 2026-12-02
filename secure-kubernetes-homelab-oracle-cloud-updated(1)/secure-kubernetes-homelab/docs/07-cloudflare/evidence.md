# Cloudflare Deployment — Evidence Register

**Source:** Screenshots and command output supplied by the lab operator, December 1–2, 2026.  
**Publication:** This is a sanitized written evidence register, **not** a claim that the original screenshot image files are committed.

| ID | Date | Original evidence shown | Result supported | Important limit |
| --- | --- | --- | --- | --- |
| CF-01 | Dec 1 | Cloudflare `sabl3.dev` overview | DNS setup Full; registration Active | No public web application tested in this screenshot |
| CF-02 | Dec 1 | Tunnel setup screen / connection state | Named tunnel created; connector reported connected | Cloudflare Tunnel credential must stay private |
| CF-03 | Dec 1 | Access policy editor / policy list | `Kubernetes Authorized Users` Allow policy saved | Final email selector not displayed |
| CF-04 | Dec 1 | Access Applications list | Self-hosted `kube` application mapped to `kube.sabl3.dev` and linked to policy | Does not prove unauthorized user denial |
| CF-05 | Dec 1 | `curl -I -H 'Host: kube.sabl3.dev' http://127.0.0.1:80/` | HTTP 200; `Server: nginx/1.30.6` | Could be routed by an existing hostless Ingress |
| CF-06 | Dec 1 | Tunnel Routes page | `kube.sabl3.dev` published to `http://127.0.0.1:80` | “3 customized” settings do not prove connector Access token validation |
| CF-07 | Dec 1 | Browser Cloudflare Access sign-in screen | Auth required for ordinary access | Sign-in screen alone does not prove admission policy |
| CF-08 | Dec 1 | Browser NGINX welcome page after login | Successful authorized end-to-end delivery | Does not independently test unauthorized identity |
| CF-09 | Dec 1 | Managed Free Ruleset UI, first 10 of 44 displayed | Ruleset active; Log4j, Shellshock, WordPress examples visible | Not all individual rule actions audited |
| CF-10 | Dec 2 | Custom WAF rule editor | Rule `Block Sensitive Configuration Files` configured to Block; expression validated | Rule shown was case-sensitive |
| CF-11 | Dec 2 | Browser request to `/.git/config` | Cloudflare block page presented | Browser page alone cannot identify matching rule |
| CF-12 | Dec 2 | Security Events sampled log and expanded details | Event at 08:58:48 CST; `Custom rules` / `Block` / `Block Sensitive Configuration Files` | Sampling may not include every request |
| CF-13 | Dec 2 | Security Settings filtered for bot traffic | AI Labyrinth and Bot Fight Mode toggled on | Feature behavior was not separately evaluated |

## Sanitized extracts

```text
LOCAL ORIGIN TEST:
HTTP/1.1 200 OK
Server: nginx/1.30.6

TUNNEL ROUTE:
kube.sabl3.dev -> http://127.0.0.1:80

ACCESS:
Application: kube
Destination: kube.sabl3.dev
Policy: Kubernetes Authorized Users (Allow)

CUSTOM WAF:
Name: Block Sensitive Configuration Files
Action: Block

SECURITY EVENT:
Time: 2026-12-02 08:58:48 CST
Matched service: Custom rules
Action: Block
Rule: Block Sensitive Configuration Files
```

**Redaction guidance for future screenshot uploads:** remove tunnel token and installation commands containing credentials, Cloudflare team subdomain, account email, Ray ID, request IP, tunnel ID, rule/ruleset UUIDs, and any other account-specific metadata. Keep rule names, statuses, timestamps (when not sensitive), tested paths and outcome visible.

Do not store login cookies, Access JWTs, private keys or tunnel credentials in GitHub.

## Independent MFA evidence — December 2, 2026

| ID | Evidence observed | Result |
| --- | --- | --- |
| MFA-01 | Global settings and App Launcher configuration | Authenticator application, biometrics and security key available; global enforcement off |
| MFA-02 | Browser authenticator challenge | Independent MFA requested |
| MFA-03 | Intentionally incorrect code | Incorrect code rejected |
| MFA-04 | Authentication successful screen | Valid authenticator accepted |
| MFA-05 | NGINX welcome page following authentication | End-to-end application delivery successful |

These observations are recorded as sanitized text; original images are not included in this update. No live codes, enrollment secrets or account identifiers are reproduced.
