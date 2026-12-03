# Linux Security Score

Read-only Ansible playbook that audits Linux host security parameters and
produces a weighted **score** and letter **grade**.

> **Disclaimer:** This tool helps you assess configuration posture. It is not a
> penetration test, compliance certification, or remediator. Review findings in
> context before changing production systems.

## Requirements

* Ansible 2.14+ (2.16+ recommended)
* Python 3 on the control node and targets
* Privilege escalation (`become`) on assessed hosts

## Quick start

```bash
git clone <your-fork-or-repo-url>
cd linux_security_score
cp inventory/hosts.example.ini inventory/hosts.ini
ansible-playbook playbooks/assess.yml
```
