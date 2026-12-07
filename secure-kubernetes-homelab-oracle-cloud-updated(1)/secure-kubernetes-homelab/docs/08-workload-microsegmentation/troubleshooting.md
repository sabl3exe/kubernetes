# Troubleshooting and controlled remediation

During the initial ingress policy deployment, the Kubernetes API accepted the manifest and the ordinary test pod could no longer reach NGINX. However, an authorized browser session completed Cloudflare authentication and MFA and then received HTTP 502.

## Fault isolation

1. Reproduced HTTP 502 by curling the Traefik ClusterIP from the Ubuntu host with the application's Host header, bypassing Cloudflare for the diagnostic request.
2. Confirmed the cloudflared systemd service was active. No cloudflared pod was found; recent journal and Traefik log queries returned no entries.
3. Inspected the NGINX EndpointSlice: backend port TCP/8080.
4. Captured traffic with `sudo tcpdump -ni any 'host <NGINX_POD_IP> and tcp'`. The observed source was the Traefik pod, destination NGINX TCP/8080. SYN attempts were visible without a successful handshake in the captured excerpt.
5. Removed only the ingress policy and repeated the host-to-Traefik test. HTTP 200 and NGINX welcome HTML returned.
6. Corrected the policy destination port from 80 to 8080 and reapplied. The operator confirmed application availability; the recreated test pod's direct request was refused.

## Root cause

The original policy used the Service's exposed port (80), rather than the backend workload port (8080). EndpointSlice discovery and packet capture identified the actual required destination. The rollback and successful corrected-policy retest support this diagnosis.

The final manifest authorizes the existing Traefik selector and the actual backend port; no broader source exception was added.

## Change management

Use the corresponding manifest to roll back only the affected control when needed:

```bash
sudo k3s kubectl delete -f manifests/network-policies/nginx-egress-policy.yaml
sudo k3s kubectl delete -f manifests/network-policies/nginx-ingress-policy.yaml
```

These are separate rollback options, not a recommendation to remove both protections routinely. Reapply the corrected manifest after diagnosing the issue and repeat positive and negative tests.

**Lesson learned:** dependency mapping must include the real source identity, destination endpoint and workload port. Syntax validation is not a substitute for security and availability testing.
