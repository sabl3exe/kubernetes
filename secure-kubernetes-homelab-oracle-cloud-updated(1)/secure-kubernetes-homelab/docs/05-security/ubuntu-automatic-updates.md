# Ubuntu Automatic Security Updates — Ansible Deployment

**Recorded:** November 30, 2026  
**Managed system:** OCI Ubuntu 26.04.1 LTS VM hosting a single-node K3s environment  
**Automation:** Ansible over existing Tailscale/SSH access

## Objective

Use Ansible to manage automatic operating-system package-update behavior without scheduling unattended VM reboots. This is host-level patch-management automation; no Kubernetes resource or OCI network configuration was modified in this step.

## Implementation

[Download the reusable playbook](../../ansible/playbooks/harden-updates.yaml) and adapt its inventory to your environment.

The playbook enforces four items:

1. Ensure `unattended-upgrades` is installed using `ansible.builtin.apt`, refreshing the APT package cache when needed (one-hour cache validity).
2. Configure `/etc/apt/apt.conf.d/20auto-upgrades` to update package lists daily and run unattended upgrades daily.
3. Configure `/etc/apt/apt.conf.d/99-k3s-no-auto-reboot` to set `Unattended-Upgrade::Automatic-Reboot "false";`. Avoiding unattended OS reboots helps reduce unplanned downtime on this single-node K3s server.
4. Ensure the `apt-daily.timer` and `apt-daily-upgrade.timer` systemd units are enabled and started.

The configuration files are managed as `root:root` with mode `0644` and `backup: true`. The playbook retains the machine's configured `unattended-upgrades` allowed origins rather than defining a new package source policy.

## Deployment command

On the Ansible control node, using the private local inventory:

```bash
ansible-playbook -i inventory.ini playbooks/harden-updates.yaml --syntax-check
ansible-playbook -i inventory.ini playbooks/harden-updates.yaml
```

If the SSH account requires a sudo password, include `--ask-become-pass`. The public inventory template has placeholders instead of actual host addresses or SSH key paths.

## Observed results

A provided terminal capture shows a successful `--syntax-check` followed by execution of the original local playbook `harden-updates.yaml`.

| Task | Observed Ansible result | Meaning |
| --- | --- | --- |
| Ensure `unattended-upgrades` is installed | `ok` | Package requirement already satisfied |
| Enable daily automatic updates | `ok` | Configuration file already matched |
| Prevent automatic server reboots | `changed` | No-auto-reboot file was written/modified |
| Enable APT update timers | `ok` (both loop items) | Both timer requirements already satisfied |

```text
PLAY RECAP
<WEB_SERVER> : ok=4 changed=1 unreachable=0 failed=0 skipped=0 rescued=0 ignored=0
```

The result confirms that the playbook completed successfully and Ansible modified only the no-auto-reboot control.

The original screenshot was provided in conversation, and a [sanitized text transcription](../../ansible/evidence/2026-11-30-auto-updates-execution.txt) is committed for reproducible review. Terminal identities and machine IPs are omitted.

## Scope and limitations

- The `unattended-upgrades` configuration makes packages eligible for scheduled unattended upgrades according to the machine's configured origins; this playbook does **not** demonstrate that every available security patch has been installed.
- Preventing automatic reboots by `unattended-upgrades` does not prevent service restarts or every possible reboot trigger. Kernel and certain library updates may still require an operator-scheduled restart.
- The screen capture does not include a second run proving `changed=0` for this particular playbook.
- This automation enforces configuration when run; Ansible does not continuously monitor the VM.

**Result:** Scheduled package updates were confirmed configured, both APT timers were active/enabled according to Ansible, and automatic reboots by `unattended-upgrades` were explicitly disabled.
