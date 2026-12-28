# Linux Fundamentals & Security Baseline

Two-line Bash scripts to audit and remediate a misconfigured legacy server. Each script is written and tested locally, deployed with `scp` and executed over `ssh`.

| File | Purpose | Usage |
|---|---|---|
| `0-its_me.sh` | Print the effective username | `./0-its_me.sh` |
| `1-find_complex.sh` | Find recent non-`.gz` files larger than 1M | `./1-find_complex.sh /var/log` |
| `2-grep_secrets.sh` | List files containing `password =` | `./2-grep_secrets.sh /etc` |
| `3-stats.sh` | Show the user owning the most files | `./3-stats.sh /home/larry` |
| `4-suid_hunter.sh` | List SUID files | `./4-suid_hunter.sh /usr/bin` |
| `5-unlock.sh` | Remove the immutable flag and delete a file (root) | `./5-unlock.sh /home/larry/malware.sh` |
| `6-setup_shared.sh` | Create a shared directory with SGID and sticky bit (root) | `./6-setup_shared.sh /shared/devs developers` |
| `7-audit_gateway.sh` | Let a user read one fixed file through sudo (root) | `./7-audit_gateway.sh auditor` |
| `8-log_policy.sh` | Enforce log directory and logrotate policy (root) | `./8-log_policy.sh /var/log/app/ www-data` |
