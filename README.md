# Linux Security Score

Read-only Ansible playbook that audits Linux host security parameters and
produces a weighted **score** and letter **grade**.

> **Disclaimer:** This tool helps you assess configuration posture. It is not a
> penetration test, compliance certification, or remediator. Review findings in
> context before changing production systems.

## Features

| Category | Examples |
| --- | --- |
| MAC | SELinux Enforcing / AppArmor enforce, cmdline LSM |
| Auditd | service, rules.d, watches on shadow/ld.so.preload/systemd |
| Journald | persistent storage, retention |
| Sysctl / kernel | ptrace_scope, unprivileged BPF, kptr_restrict, /tmp noexec |
| SSH / PAM | PermitRootLogin, agent forwarding, unexpected PAM modules |
| Privileges | file caps, sudo NOPASSWD:ALL, polkit YES, shadow mode |
| Persistence | ld.so.preload, apt Pre-Invoke, systemd ExecStart in /tmp |
| Weak services | public 2375/873/631/2049/445, NFS/rsync/CUPS |
| Containers | privileged, host PID, docker.sock, compose cap_drop |
| Boot | cmdline/grub LSM disable, vmlinuz present |

Skipped checks (N/A) do **not** lower the score — for example AppArmor checks
are skipped when SELinux is the active MAC.

## Scoring

| Weight | Points |
| --- | ---: |
| critical | 10 |
| high | 5 |
| medium | 3 |
| low | 1 |

```text
score% = earned_points / max_points * 100
```

| Grade | Score |
| --- | --- |
| A | ≥ 90 |
| B | ≥ 75 |
| C | ≥ 60 |
| D | ≥ 40 |
| F | < 40 |

## Requirements

* Ansible 2.14+ (2.16+ recommended)
* Python 3 on the control node and targets
* Privilege escalation (`become`) on assessed hosts

## Quick start

```bash
git clone <your-fork-or-repo-url>
cd linux_security_score
cp inventory/hosts.example.ini inventory/hosts.ini
```

Edit inventory:

```ini
[linux_hosts]
myserver ansible_host=10.0.0.5 ansible_user=admin
# or local:
# localhost ansible_connection=local
```

Run:

```bash
ansible-playbook playbooks/assess.yml
```

Open the report:

```text
reports/security_score_<hostname>.md
reports/security_score_<hostname>.json
```

Local-only run against this machine:

```bash
ansible-playbook playbooks/assess.yml -i 'localhost,' -c local
```

## Tuning

Override defaults via `group_vars` / `host_vars` or `-e`:

```bash
ansible-playbook playbooks/assess.yml -e security_score_mac_preference=apparmor
```

Useful variables (see `roles/security_score/defaults/main.yml`):

* `security_score_mac_preference` — `auto` | `selinux` | `apparmor`
* `security_score_sysctl` — expected minimum sysctl values
* `security_score_audit_watches` — paths that must appear in `auditctl -l`
* `security_score_allowed_ld_preload` — approved preload entries
* `security_score_risky_ports` — public listeners that fail the score

## Layout

```text
linux_security_score/
├── ansible.cfg
├── inventory/hosts.example.ini
├── playbooks/assess.yml
├── reports/                    # created at runtime (gitignored)
└── roles/security_score/
    ├── defaults/main.yml
    ├── meta/main.yml
    ├── tasks/                  # one file per category + score
    └── templates/report.*.j2
```

This playbook is **read-only assessment** (plus writing reports under `/tmp`
and fetching them). It does not remediate.

