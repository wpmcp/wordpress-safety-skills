# WP-CLI commands for incident response

Run read-only commands freely. Commands marked **write** need the user's yes.

## Find out (read only)

```bash
wp option get siteurl                                   # confirm the site
wp core version
wp core verify-checksums                                # modified or extra core files
wp plugin list --fields=name,status,version,update
wp plugin verify-checksums --all                        # WordPress.org plugins only
wp theme list --fields=name,status,version,update
wp user list --role=administrator --fields=ID,user_login,user_email,user_registered
wp user application-password list <user> --fields=uuid,name,created,last_used
ls -la wp-content/mu-plugins/ wp-content/*.php
find wp-content -name "*.php" -mtime -14 -not -path "*/cache/*"
wp option get active_plugins --format=json
wp cron event list --fields=hook,next_run_relative       # unknown scheduled hooks
tail -n 200 wp-content/debug.log
```

## Contain (write)

```bash
wp db export incident-<date>.sql                         # evidence and a way back; keep outside the web root
wp maintenance-mode activate
wp user set-role <id> subscriber                         # demote, keep the evidence
wp user update <id> --user_pass="<new>" --skip-email
wp user application-password delete <user> <uuid>
wp user session destroy --all                            # logs everyone out
wp config shuffle-salts                                  # logs everyone out again; do last
```

## Clean (write)

```bash
wp core download --force --skip-content --version=$(wp core version)
wp plugin deactivate <slug>
wp plugin install <slug> --force --version=<version>
mkdir -p ../quarantine && mv <suspicious-file> ../quarantine/
```

## Verify

```bash
wp core verify-checksums
wp plugin verify-checksums --all
wp user list --role=administrator --fields=ID,user_login
wp maintenance-mode deactivate
curl -s -o /dev/null -w "%{http_code}\n" https://example.com/
```
