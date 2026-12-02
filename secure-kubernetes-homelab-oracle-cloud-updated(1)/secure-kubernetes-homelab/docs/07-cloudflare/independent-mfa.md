# Cloudflare Independent MFA — Milestone 2

**Date:** December 2, 2026  
**Scope:** Application access to the Kubernetes NGINX workload through Cloudflare Access.

## Objective and design

Require a second authentication challenge for approved users in addition to the existing email allowlist and email one-time PIN. Retain the private Tailscale administrative path, OCI NAT egress, Cloudflare Tunnel and Traefik/NGINX architecture.

```mermaid
flowchart TD
  A[Browser] --> B[Cloudflare Access: approved email]
  B --> C[Email OTP]
  C --> D[Independent MFA: authenticator TOTP]
  D -->|Valid| E[Cloudflare-protected application route]
  D -->|Invalid| F[Authentication rejected]
  E --> G[Tunnel / Traefik / NGINX]
```

The diagram describes the tested authentication flow, not the ordering of all edge security phases.

## Implementation record

1. Retained the existing email-based Allow policy.
2. Removed the Authentication Method = MFA Require selector from the proposed policy; this selector is distinct from Cloudflare Independent MFA.
3. Resolved the policy validation error requiring at least one organization-level allowed authenticator.
4. Enabled authenticator applications alongside biometrics and security keys at organization level. Global enforcement remained off; the global duration was 24 hours and identity-provider MFA was off in the observed settings.
5. Associated an authorized-user policy with the App Launcher and successfully enrolled an authenticator application.
6. Configured application-scoped Independent MFA, with TOTP and every-login prompting as the intended policy settings. The subsequent browser tests confirmed the MFA challenge was enforced in the tested flow.

A separate App Launcher policy was recommended to avoid coupling enrollment with application enforcement. The final policy separation and saved session-duration settings were not captured; these are not asserted as independently verified.

## Validation

| Test | Observed result |
| --- | --- |
| Access login with authorized identity | Operator reported successful email authentication |
| MFA challenge | Cloudflare displayed “Verify with your authenticator app” |
| Intentionally invalid TOTP | Cloudflare displayed “Incorrect code. Try again.” |
| Valid TOTP | Cloudflare displayed “Authentication successful” |
| End-to-end application delivery | NGINX welcome page loaded after authentication |

**Outcome:** Milestone 2 completed for the tested browser authentication flow. Both positive and negative MFA tests were demonstrated. No changes to OCI, K3s, Traefik or Tailscale were required for this control.

## Evidence and publication

See [evidence register](evidence.md#independent-mfa-evidence-december-2-2026). No email address, team domain, policy UUID, enrollment QR code, secret, session token or valid OTP is published.

Reference: [Cloudflare Independent MFA](https://developers.cloudflare.com/cloudflare-one/access-controls/access-settings/independent-mfa/).
