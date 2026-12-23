# Laravel Deployment — Troubleshooting

Find the symptom below, inspect the error, then change only the configuration involved. For the deployment sequence, see the [main guide](README.md).

## Start here

Open a [site user session](CHEATSHEET.md#connect-and-open-the-application) in `~/htdocs/example.com`.

**VPS — site user:**

```bash
php artisan about
php -v
git status
tail -n 50 storage/logs/laravel.log
ls -ld storage bootstrap/cache
```

Your log filename may differ. If Laravel cannot write logs, inspect **CloudPanel → Your Site → Logs** for PHP-FPM and Nginx errors. Keep `APP_DEBUG=false` on the public site.

For system commands below, use a separate **VPS — root** session. Check disk and memory with `df -h` and `free -h` if several services fail together.

## Find your symptom

| Symptom | Section |
| --- | --- |
| 500 error | [Laravel/PHP error](#1-500-internal-server-error) |
| 502 error | [Backend unavailable](#2-502-bad-gateway) |
| 403/404 error | [Root, permissions, or routes](#3-403-forbidden-or-404-not-found) |
| Missing CSS/JavaScript | [Frontend assets](#4-css-or-javascript-not-loading) |
| Database error | [Database connection](#5-database-connection-error) |
| Write permission error | [Permissions](#6-permission-denied) |
| Missing encryption key | [APP_KEY](#7-app_key-missing) |
| Login expires/419 | [Sessions and CSRF](#8-419-page-expired-or-session-problems) |
| Certificate warning | [HTTPS](#9-ssl-or-https-problems) |
| Git pull fails | [Git access/history](#10-git-pull-failed) |
| Composer fails | [PHP requirements](#11-composer-install-failed) |
| Jobs stuck | [Queue workers](#12-queue-jobs-not-processing) |
| Schedule does not run | [Cron](#13-scheduler-not-running) |
| Real-time updates fail | [Reverb](#14-reverb-not-connecting) |
| Redis connection fails | [Redis](#15-redis-connection-refused) |
| CloudPanel unavailable | [Management address and access rules](#16-cannot-access-cloudpanel) |
| Site is slow | [Resources](#17-website-suddenly-slow) |

## 1. 500 Internal Server Error

**Check:** Laravel/PHP logs for the exact exception. Common causes are application errors, missing dependencies, invalid `.env` values, database failures, or write permissions.

**VPS — site user:**

```bash
tail -n 50 storage/logs/laravel.log
php -v
composer check-platform-reqs
```

**Fix:** Follow the exception's cause. Install missing locked packages with `composer install --no-dev --optimize-autoloader`, correct configuration or permissions, then retry. After editing `.env`, run `php artisan optimize`.

If `artisan` itself fails, use PHP-FPM logs and check the selected website PHP version in CloudPanel. Avoid enabling public debug output.

## 2. 502 Bad Gateway

Nginx cannot reach PHP-FPM or another configured backend.

**VPS — root:**

```bash
systemctl status nginx
systemctl status php8.4-fpm
nginx -t
free -h
df -h
```

Use the PHP-FPM service matching your site's version; `php8.4-fpm` is an example. Inspect site logs in CloudPanel and confirm the configured backend address/port.

**Fix:** Resolve the stopped service's cause or incorrect upstream setting before restarting. Supported services can be managed under **CloudPanel → Admin Area → Instance → Services**. For Reverb, also check [Section 14](#14-reverb-not-connecting).

## 3. 403 Forbidden or 404 Not Found

**Check:** In **CloudPanel → Your Site → Settings → Domain Settings**, the document root should be:

```text
/home/SITE_USER/htdocs/example.com/public
```

**VPS — site user:**

```bash
ls -la public/
php artisan route:list
```

Confirm `public/index.php` exists, the requested route is registered, and the PHP process can read the files. If a Vhost was edited, run `nginx -t` as root and review it through CloudPanel.

**Fix:** Correct the document root, file access, route, or Laravel Vhost template involved. Keep private project files outside the public web root.

## 4. CSS or JavaScript not loading

For `Vite manifest not found`, missing styles, or broken frontend pages:

**VPS — site user:**

```bash
node -v
npm -v
npm ci
npm run build
ls -la public/build
```

**Check:** Use a compatible Node.js version and committed `package-lock.json`. A standard Laravel Vite build should create `public/build/manifest.json`.

**Fix:** Resolve the build error, then inspect browser **Developer Tools → Network** for failed asset URLs. Check Vite configuration and browser caching if files exist but requests fail. Production uses built assets; a running `npm run dev` is generally unnecessary.

## 5. Database connection error

`Access denied` usually concerns credentials or grants; `Connection refused` usually concerns the service or connection address.

**VPS — root:** Check `systemctl status mysql`.

**VPS — site user:** Compare `.env` with the database and user created in CloudPanel:

```dotenv
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=example_db
DB_USERNAME=example_user
DB_PASSWORD="YOUR_DATABASE_PASSWORD"
```

After correcting the cause:

```bash
php artisan config:clear
php artisan migrate:status
php artisan optimize
```

Check database user permissions if authentication still fails. Preserve the production database and existing credentials until you understand other applications' dependencies.

## 6. Permission denied

For errors writing logs, caches, sessions, or uploads:

**VPS — site user:**

```bash
whoami
ls -ld storage bootstrap/cache
```

**Fix:** Verify the site user owns the application and the PHP-FPM process has appropriate access. With correct ownership/group access, ensure writable directories with:

```bash
chmod -R ug+rwX storage bootstrap/cache
```

If it still fails, inspect parent directory access and process ownership. Avoid `chmod -R 777`; fix the specific ownership or access problem.

## 7. APP_KEY missing

For `No application encryption key has been specified`:

- **Existing production application:** Restore the original `APP_KEY` from its protected configuration backup.
- **Brand-new environment:** Generate a key with `php artisan key:generate` as the site user.

Afterward, run `php artisan optimize`. Generating a new key for existing production data can make encrypted values and sessions unreadable.

## 8. 419 Page Expired or session problems

**Check:** `.env` has the correct HTTPS `APP_URL`. Review `SESSION_DRIVER`, any custom `SESSION_DOMAIN`, cookie settings, and the session backend:

| Driver | Check |
| --- | --- |
| Database | Session table exists and the database connection works |
| Redis | Redis is reachable with the configured credentials |
| File | Session storage is writable by PHP |

In browser Developer Tools, check that session cookies are stored and sent to the intended domain and that forms include a valid CSRF token.

**Fix:** Correct the session, cookie, or form configuration and run `php artisan optimize` as the site user. Keep CSRF protection enabled.

## 9. SSL or HTTPS problems

**Local computer:**

```bash
nslookup example.com
curl -I http://example.com
curl -I https://example.com
```

**Check:** DNS points correctly, public ports 80/443 are allowed, and **CloudPanel → Your Site → SSL/TLS** lists a valid certificate for the requested hostname. Check conflicting AAAA records too.

**Fix:** Correct DNS or firewall access, then request/install the certificate through CloudPanel. When using Cloudflare, start with DNS Only to isolate origin issues, then use **Full (strict)** when proxying. Proxied DNS normally returns Cloudflare IPs.

See [SSL setup](docs/07-ssl-security.md). HTTP redirect loops may indicate incompatible proxy SSL settings.

## 10. Git pull failed

**VPS — site user:**

```bash
git status
git branch --show-current
git remote -v
```

For `Permission denied (publickey)` on a private GitHub repository:

```bash
ssh -i ~/.ssh/github_deploy -o IdentitiesOnly=yes -T git@github.com
```

Successful GitHub authentication can return exit status `1` because shell access is unavailable. Verify the repository's read-only Deploy Key and local `core.sshCommand` from [Chapter 05](docs/05-deploy-laravel.md).

For a fast-forward failure, inspect history:

```bash
git fetch origin
git log --oneline -5
```

**Fix:** Reconcile the reviewed branch history or unexpected local changes before deploying. Avoid discarding production changes with blind resets, force pushes, or directory deletion.

## 11. Composer install failed

**VPS — site user:**

```bash
php -v
composer --version
php -m
composer check-platform-reqs
```

**Check:** Compare runtime versions/extensions with `composer.json`, `composer.lock`, and the exact error. The website and terminal can use different PHP versions.

**Fix:** Use compatible PHP versions and install/enable the required extensions for the relevant runtime. Keep the tested lockfile; avoid hiding incompatibilities with `--ignore-platform-reqs`.

## 12. Queue jobs not processing

**Check:** `QUEUE_CONNECTION` matches the intended backend and required tables exist for database queues.

**VPS — root:**

```bash
supervisorctl status
```

**VPS — site user**, inside the application:

```bash
php artisan queue:failed
tail -n 50 ~/queue-worker.log
```

**Fix:** Resolve worker/log errors and stale configuration. After code/config changes, use `php artisan optimize` and `php artisan queue:restart`; Supervisor must restart exited workers. The restart signal depends on working cache storage.

Review failures before retrying jobs, especially those performing external actions. See [queue setup](docs/advanced/01-queue-and-scheduler.md).

## 13. Scheduler not running

**VPS — site user:**

```bash
php artisan schedule:list
php artisan schedule:run
command -v php
```

**Check:** **CloudPanel → Your Site → Cron Jobs** has one entry running every minute:

```bash
cd /home/SITE_USER/htdocs/example.com && /usr/bin/php artisan schedule:run >> /dev/null 2>&1
```

**Fix:** Correct the site user, application directory, PHP path, or task definitions. Check the server/task timezones. Temporarily log Cron output to a writable file for errors.

## 14. Reverb not connecting

**VPS — root:** Check `supervisorctl status laravel-reverb`.

**VPS — site user:**

```bash
ss -ltn | grep ':9000'
tail -n 50 ~/reverb.log
```

**Check:** Reverb listens on `127.0.0.1:9000`, and the Nginx `/app/` and `/apps/` locations proxy to that port. Production host, scheme, credentials, and built frontend values must agree.

In **Developer Tools → Network → WS**, expect a `wss://` connection with status `101`.

**Fix:** Correct the process/proxy/configuration error and rebuild frontend assets if Vite values changed. If connections work but events never arrive, inspect queues and channel authorization. Follow [Reverb setup](docs/advanced/02-laravel-reverb.md); keep the internal port private.

## 15. Redis connection refused

**VPS — root:**

```bash
systemctl status redis-server
redis-cli ping
ss -lntp | grep ':6379'
```

An unauthenticated local instance should return `PONG`. If authentication is enabled, use its configured credentials.

**Check:** Laravel uses the intended host, port, credentials, and PhpRedis/Predis client. The correct PHP runtime must have the client available.

**Fix:** Resolve service, client, or configuration errors, then rebuild Laravel's configuration cache. Keep Redis local and its security controls enabled. See [Redis setup](docs/advanced/03-redis.md).

## 16. Cannot access CloudPanel

For the core guide's direct access method, open `https://SERVER_IP:8443` in your browser.

**Check:** The IP is correct, CloudPanel is running, and port 8443 is allowed from your current public IP in both the server and provider firewalls. A certificate warning is expected for the initial self-signed certificate; see [CloudPanel installation](docs/03-cloudpanel-installation.md#4-open-cloudpanel).

**Fix:** Resolve the address, service, or access-rule error. Preserve any trusted-IP restrictions when updating firewall rules. See [Firewall Configuration](docs/best-practices/02-firewall.md).

<details>
<summary>If you configured the optional SSH tunnel</summary>

**Local computer:** Start the tunnel and keep its terminal open:

```bash
ssh -N -L 8443:127.0.0.1:8443 root@SERVER_IP
```

Open `https://localhost:8443`. Add your private-key option if you use key-based SSH login.

Check that SSH works, local port 8443 is free, and CloudPanel is listening on the server. If you deliberately blocked direct access, use the tunnel to reach the dashboard.

Follow the [SSH Tunnel guide](docs/best-practices/03-cloudpanel-ssh-tunnel.md) to resolve tunnel errors while keeping public port 8443 blocked.

</details>

## 17. Website suddenly slow

**VPS — root:**

```bash
top
free -h
df -h
systemctl status nginx
systemctl status mysql
```

If Redis is used, check `redis-cli INFO memory | grep used_memory_human`.

**Check:** CPU, RAM, disk space, slow database queries, and queue activity. Review logs for repeated failures or exhausted resources.

**Fix:** Address the observed bottleneck, such as an expensive query, excessive worker count, or full disk. Measure again before deciding whether more VPS resources are needed.

## If you still need help

Collect the exact error, triggering command/action, Laravel/PHP versions, relevant sanitized logs, and recent changes. Verify the affected feature after the fix.

Keep passwords, tokens, private SSH keys, and production `.env` contents out of shared logs or GitHub issues.

References: [Laravel deployment](https://laravel.com/docs/deployment), [CloudPanel logs](https://www.cloudpanel.io/docs/v2/frontend-area/logs/).

**Back to:** [Laravel Deployment Guide](README.md)
