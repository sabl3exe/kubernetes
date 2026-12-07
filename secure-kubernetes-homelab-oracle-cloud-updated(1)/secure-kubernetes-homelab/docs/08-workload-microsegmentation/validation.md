# Security validation — December 7, 2026

Sanitized observations from terminal screenshots and operator-reported browser tests. Addresses and generated identifiers are omitted; results are not fabricated terminal captures.

| Test | Before | After corrected policies |
|---|---|---|
| Ordinary pod in default namespace to NGINX Service | NGINX welcome HTML returned | Connection refused; exit 1 |
| Protected application via Cloudflare | Authentication and MFA followed by NGINX | Operator confirmed application working |
| NGINX to Kubernetes API TCP/443 | HTTP/2 401 (network reachable, unauthenticated) | curl exit 7, connection failed |
| NGINX to Traefik TCP/8000 | Port open | Netcat exit 1 |
| NGINX to example.com HTTPS | HTTP/2 200 | curl exit 6, DNS unavailable |
| NGINX to CoreDNS | Kubernetes service name resolved | Connection refused / timeout, exit 1 |
| NGINX to external IP TCP/443 | Not independently baselined | Netcat exit 1 |

## Reproduction

Create an ordinary temporary test workload without a mounted API token:

```bash
sudo k3s kubectl run netpol-test -n default --image=busybox:1.36 --restart=Never --overrides='{"spec":{"automountServiceAccountToken":false}}' --command -- sleep 86400
sudo k3s kubectl wait -n default --for=condition=Ready pod/netpol-test --timeout=120s
sudo k3s kubectl exec -n default netpol-test -- wget -T 5 -O - http://nginx-service.webserver.svc.cluster.local
```

Repeat before and after the ingress policy in an authorized lab maintenance window. The original one-hour test pod completed normally; a replacement was used for final validation.

For egress tests, obtain current addresses from the service and pod inventory. Substitute the actual API service IP and Traefik pod IP below.

```bash
sudo k3s kubectl exec -n webserver deployment/nginx -- curl -kI --connect-timeout 5 --max-time 10 https://<API_SERVICE_IP>:443
sudo k3s kubectl exec -n webserver deployment/nginx -- nc -zvw 5 <TRAEFIK_POD_IP> 8000
sudo k3s kubectl exec -n webserver deployment/nginx -- curl -I --connect-timeout 5 --max-time 10 https://example.com
sudo k3s kubectl exec -n webserver deployment/nginx -- timeout 10 nslookup kubernetes.default.svc.cluster.local
sudo k3s kubectl exec -n webserver deployment/nginx -- nc -zvw 5 1.1.1.1 443
```

The API probe deliberately bypassed certificate verification for connectivity diagnosis only; it did not test RBAC or use an authentication token. The direct external IP probe distinguishes the observed connection failure from DNS failure.

Check the protected application using an authorized browser session with email OTP and MFA. Clean up the temporary testing pod after testing:

```bash
sudo k3s kubectl delete pod netpol-test -n default
```

Cleanup is a recommended step, not a recorded completed action.

## Sanitized evidence excerpts

- Initial inventory: `No resources found` for NetworkPolicies.
- Corrected ingress negative test: `Connection refused`, exit 1.
- Egress deployment: both named policies present with selector `app=nginx`.
- API test: `curl: (7) Failed to connect`.
- External hostname test: `curl: (6) Could not resolve host`.
- DNS test: `connection timed out; no servers could be reached`.
- Final positive test: operator confirmed Cloudflare application working.

The observations are limited to the tests performed. Browser availability confirmation is operator-reported, not a new screenshot.
