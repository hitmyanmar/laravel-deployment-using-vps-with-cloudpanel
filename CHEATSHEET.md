# Laravel Deployment Cheatsheet

Everyday commands for the [CloudPanel deployment guide](README.md). Use [Troubleshooting](TROUBLESHOOTING.md) when a command fails.

Replace `SERVER_IP`, `SITE_USER`, `example.com`, and database names with your values. Commands use Bash; Windows users should use Git Bash.

## Connect and open the application

**Local computer:**

```bash
ssh root@SERVER_IP
```

Enter your VPS account password when prompted. For optional key-based login, see [SSH Key Authentication](docs/best-practices/01-ssh-keys.md).

**VPS — root:** Switch to CloudPanel's dedicated application user:

```bash
sudo -iu SITE_USER
```

**VPS — site user:**

```bash
cd ~/htdocs/example.com
```

To return to the root session, run `exit`. Keep root operations in a separate terminal when convenient. If your public key is installed for the site user, connect directly with `ssh -i ~/.ssh/laravel_vps SITE_USER@SERVER_IP`.

## Open CloudPanel

Open `https://SERVER_IP:8443` in your browser and log in. [Full setup](docs/03-cloudpanel-installation.md).

Create the first administrator immediately after installation. Restrict management access to your IP when possible; see [Firewall Configuration](docs/best-practices/02-firewall.md).

<details>
<summary>Optional: Access CloudPanel through an SSH tunnel</summary>

**Local computer** — keep the tunnel running:

```bash
ssh -N -L 8443:127.0.0.1:8443 root@SERVER_IP
```

Visit `https://localhost:8443`; close the tunnel with `Ctrl + C`. After testing, block public 8443 access as explained in the [SSH Tunnel guide](docs/best-practices/03-cloudpanel-ssh-tunnel.md).

</details>

## Inspect the application

**VPS — site user**, inside the project:

```bash
whoami
pwd
php -v
composer --version
node -v
npm -v
php artisan about
git status
git branch --show-current
git log -1 --oneline
tail -n 50 storage/logs/laravel.log
ls -ld storage bootstrap/cache
```

Your Laravel log filename may differ. Match terminal PHP and the site's PHP-FPM version to the project's requirements.

## Typical update

**VPS — site user**, inside the project. Review changes, check backups, and decide whether maintenance mode is needed first. Run each step only after the previous one succeeds.

```bash
git status
git branch --show-current
# If needed: php artisan down

git pull --ff-only
composer install --no-dev --optimize-autoloader

# For applications with frontend assets
npm ci
npm run build

# For releases with reviewed migrations
php artisan migrate
php artisan optimize

# Only for services you use
php artisan queue:restart
php artisan reverb:restart

# After success, if maintenance mode was enabled
# php artisan up
```

Add required `.env` values before dependent commands; clear stale config with `php artisan config:clear` when needed. Preserve the existing `APP_KEY`. [Full update procedure](docs/08-updating-production.md).

## Laravel commands

**VPS — site user**, inside the project:

| Task | Command |
| --- | --- |
| Show routes | `php artisan route:list` |
| Check migrations | `php artisan migrate:status` |
| Clear configuration cache | `php artisan config:clear` |
| Rebuild production caches | `php artisan optimize` |
| Link local public uploads, if used | `php artisan storage:link` |
| List scheduled tasks | `php artisan schedule:list` |
| Run due tasks | `php artisan schedule:run` |
| List failed jobs | `php artisan queue:failed` |
| Retry a reviewed failed job | `php artisan queue:retry JOB_ID` |

Generate `APP_KEY` only for a brand-new environment; restore the original key for existing production data. Never use `migrate:fresh` on a live database. [Production setup](docs/06-production-setup.md).

## Scheduler and background services

In **CloudPanel → Your Site → Cron Jobs**, run every minute:

```bash
cd /home/SITE_USER/htdocs/example.com && /usr/bin/php artisan schedule:run >> /dev/null 2>&1
```

Use the correct PHP executable (`command -v php` in the site user session). Create one scheduler entry per app.

**VPS — root**, for the program names used in the advanced chapters:

```bash
supervisorctl status
supervisorctl reread
supervisorctl update
supervisorctl restart 'laravel-worker:*'
supervisorctl restart laravel-reverb
```

**VPS — site user:**

```bash
tail -n 50 ~/queue-worker.log
tail -n 50 ~/reverb.log
ss -ltn | grep ':9000'
```

Setup: [Queues & Scheduler](docs/advanced/01-queue-and-scheduler.md), [Reverb](docs/advanced/02-laravel-reverb.md).

## Server and Redis checks

**VPS — root:**

```bash
df -h
free -h
top
ss -lntp
systemctl status nginx
systemctl status mysql
nginx -t
journalctl -u nginx -n 50
```

After an intentional Nginx configuration change, test with `nginx -t` before `systemctl reload nginx`.

For [Redis](docs/advanced/03-redis.md):

```bash
redis-cli ping
redis-cli INFO memory | grep used_memory_human
systemctl status redis-server
```

Expect `PONG` from an unauthenticated local instance. Keep MySQL 3306, Redis 6379, and internal Reverb 9000 private. Avoid Redis `FLUSHALL`/`FLUSHDB` on stores with important data.

## Backups and recovery

**VPS — site user:** Use unique filenames to preserve older backups.

```bash
ls -lh ~/backups
mkdir -p ~/backups/manual
chmod 700 ~/backups/manual
cd ~/backups/manual
clpctl db:export --databaseName=example_db --file=example_db-backup.sql.gz
tar -czf ~/backups/manual/uploads-backup.tar.gz \
-C ~/htdocs/example.com storage/app/public
```

Test import into a **separate empty database**:

```bash
clpctl db:import --databaseName=example_restore_db --file=example_db-backup.sql.gz
```

An import can overwrite data. Keep verified backups and a protected copy of production `.env` outside the VPS. [Backup and restore steps](docs/09-backups.md).

## DNS and HTTPS

**Local computer:**

```bash
nslookup example.com
nslookup www.example.com
nslookup -type=NS example.com
curl -I http://example.com
curl -I https://example.com
```

Expect the intended DNS result, HTTP redirection to HTTPS, and a trusted certificate. Cloudflare Proxied DNS returns Cloudflare IPs; use Full (strict) with a valid origin certificate.

## CloudPanel locations

| Task | Location |
| --- | --- |
| Create PHP site | Sites → Add Site |
| PHP version/document root | Your Site → Settings |
| Certificate | Your Site → SSL/TLS |
| Database | Your Site → Databases |
| Scheduled tasks | Your Site → Cron Jobs |
| Nginx configuration | Your Site → Vhost |
| Application/server errors | Your Site → Logs |
| Remote backups | Admin Area → Backups |

**Back to:** [Laravel Deployment Guide](README.md)
