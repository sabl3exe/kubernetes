# Ubuntu auditd Security Auditing — Ansible Hardening

**Recorded:** November 30, 2026  
**System:** OCI-hosted Ubuntu VM running single-node K3s  
**Scope:** Linux host auditing only; no Kubernetes, Traefik, NGINX, Tailscale, or OCI network changes.

## Goal

Establish lightweight host-level visibility into security-relevant configuration changes. This controls **auditing and evidence collection**, not traffic filtering or prevention of file modifications.

The implementation uses the existing Ubuntu Ansible control node over SSH via Tailscale. Audit records remain on the managed host; no OCI Logging service is deployed.

## Ansible implementation

The [reusable playbook](../../ansible/playbooks/harden-auditd.yaml) performs three tasks and one change-triggered handler:

1. Install `auditd` through APT, if it is missing.
2. Ensure the `auditd` systemd service is enabled and started.
3. Manage `/etc/audit/rules.d/50-webserver-security.rules` as `root:root` with permission mode `0640` and `backup: true`.
4. If the rules file changes, call `/sbin/augenrules --load` to load it into the kernel auditing subsystem.

The seven configured file/directory watches are:

```text
-w /etc/passwd -p wa -k identity
-w /etc/group -p wa -k identity
-w /etc/shadow -p wa -k identity
-w /etc/sudoers -p wa -k privilege_changes
-w /etc/sudoers.d/ -p wa -k privilege_changes
-w /etc/ssh/sshd_config -p wa -k ssh_config
-w /etc/ssh/sshd_config.d/ -p wa -k ssh_config
```

The `-p wa` flags request logging of **writes** and **attribute changes** to watched objects. The `-k` value assigns an audit search key.

| Audit key | Watched area | Reason |
| --- | --- | --- |
| `identity` | `/etc/passwd`, `/etc/group`, `/etc/shadow` | Detect changes to accounts, groups, and local credential metadata |
| `privilege_changes` | `/etc/sudoers`, `/etc/sudoers.d/` | Observe modifications to sudo authorization |
| `ssh_config` | `/etc/ssh/sshd_config`, `/etc/ssh/sshd_config.d/` | Observe changes to SSH server policy |

These are deliberately narrow host configuration watches; the lab did **not** implement comprehensive syscall auditing or Kubernetes workload auditing.

## Deployment and observations

The user-provided terminal screenshots show the following:

- `ansible-playbook -i inventory.ini harden-auditd.yaml --syntax-check` succeeded.
- The APT task **changed** the host by installing `auditd`.
- The service enable/start task returned **ok**.
- The rules-file task returned **changed**.
- The rule-loading handler returned **changed** with no reported errors.

```text
PLAY RECAP
<MANAGED_SERVER> : ok=4 changed=3 unreachable=0 failed=0 skipped=0 rescued=0 ignored=0
```

The operator subsequently ran `sudo auditctl -l` on the Ubuntu server. All **seven** expected watch rules appeared in the **active kernel audit rule list**, confirming they were loaded (not just present on disk).

A [sanitized transcript of the observed output](../../ansible/evidence/2026-11-30-auditd-deployment.txt) is included. Original screenshots remain outside the public repository because they expose terminal identities and host metadata.

## Existing local log management

The operator inspected the existing `/etc/audit/auditd.conf` settings:

```text
max_log_file = 8
num_logs = 5
max_log_file_action = ROTATE
space_left_action = SYSLOG
admin_space_left_action = SUSPEND
```

This configuration rotates audit logs when they reach **8 MiB** and retains a limited set of logs, helping control disk usage in the OCI Always Free lab. The configuration was **observed, not changed** by this playbook.

`space_left_action = SYSLOG` signals a low-space condition through syslog; `admin_space_left_action = SUSPEND` stops further audit logging if the configured critical threshold is reached. **It does not suspend the VM.** The precise disk-space threshold settings were not included in this inspection.

## Repeat the deployment

From the Ansible project directory with a configured **private** `inventory.ini`:

```bash
ansible-playbook -i inventory.ini playbooks/harden-auditd.yaml --syntax-check
ansible-playbook -i inventory.ini playbooks/harden-auditd.yaml
```

If the managed account requires a sudo password, append `--ask-become-pass` to the deployment command.

To inspect active rules directly on the managed Ubuntu host:

```bash
sudo auditctl -l
```

## What the evidence does and does not establish

**Verified:** playbook ran without failures; `auditd` service configuration task succeeded; the rules file was updated; `augenrules --load` completed; all seven expected kernel watch rules appeared in `auditctl -l`.

**Not yet verified:** a controlled file-change event being generated and retrieved from the audit log. Therefore this milestone proves **rule installation and activation**, not end-to-end event collection or alerting.

Ansible enforces the managed file when the playbook is run; it is not a continuous drift-monitoring agent.

## Related milestones

- [Ansible automation overview](../../ansible/README.md)
- [Ubuntu SSH hardening](ubuntu-ssh-hardening.md)
- [Automatic package-update hardening](ubuntu-automatic-updates.md)
