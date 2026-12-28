# The Shell Operations: IO, Redirections & Filters

Bash scripts for log analysis and bulk operations using redirections, pipes and filters.

| File | Purpose | Usage |
|---|---|---|
| `0-logging.sh` | Redirect all script output to a file | `./0-logging.sh execution.log` |
| `1-compare.sh` | Compare usernames with their sorted order | `./1-compare.sh /etc/passwd` |
| `2-mass_rename.sh` | Rename `*.log` files to `*.log.old` | `./2-mass_rename.sh /var/log/app` |
| `3-anonymize.sh` | Redact IPv4 addresses | `./3-anonymize.sh /etc/app.conf` |
| `4-heavy_files.sh` | List files larger than 1024 bytes | `./4-heavy_files.sh /srv/data/` |
| `5-cleanup.sh` | Lock the accounts listed in a file | `./5-cleanup.sh /opt/hr/to_delete.txt` |
| `6-wait_for.sh` | Wait until port 80 is listening | `./6-wait_for.sh localhost` |
| `7-rotate.sh` | Compress large logs into `backups/` | `./7-rotate.sh /var/log/legacy_app/` |
