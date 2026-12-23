# 02 — Laravel Reverb (WebSockets)

Run real-time notifications, chat, or live updates through your application's HTTPS domain.

**Before you start:** Your site has working HTTPS, broadcasting is configured, and [Supervisor](01-queue-and-scheduler.md#3-install-supervisor) is installed. Open the required [site user/root sessions](../../CHEATSHEET.md#connect-and-open-the-application).

```text
Browser: wss://example.com → Nginx:443 → Reverb:127.0.0.1:9000
```

Nginx handles HTTPS. Reverb listens locally; keep port **9000** private.

## 1. Install Reverb during development

Skip this step if your application already uses Reverb.

**Local computer**, inside your Laravel development project:

```bash
php artisan install:broadcasting --reverb
```

Configure and test broadcasting locally, commit the application and lockfile changes, then [deploy them](../08-updating-production.md).

## 2. Configure production values

**VPS — site user**, inside the application directory: Edit `.env`:

```dotenv
BROADCAST_CONNECTION=reverb

REVERB_APP_ID=YOUR_APP_ID
REVERB_APP_KEY=YOUR_APP_KEY
REVERB_APP_SECRET=YOUR_APP_SECRET

REVERB_SERVER_HOST=127.0.0.1
REVERB_SERVER_PORT=9000

REVERB_HOST=example.com
REVERB_PORT=443
REVERB_SCHEME=https

VITE_REVERB_APP_KEY="${REVERB_APP_KEY}"
VITE_REVERB_HOST="${REVERB_HOST}"
VITE_REVERB_PORT="${REVERB_PORT}"
VITE_REVERB_SCHEME="${REVERB_SCHEME}"
```

Use your real domain and securely generated Reverb credentials. Preserve working credentials if you already have them.

`REVERB_SERVER_*` controls the internal listener. `REVERB_HOST`, `PORT`, and `SCHEME` describe the public endpoint. `VITE_*` values are included in browser assets; never put the app secret there.

Refresh configuration, rebuild frontend assets, and test the listener:

```bash
php artisan optimize
npm run build
php artisan reverb:start --host=127.0.0.1 --port=9000
```

It should stay running. Stop it with `Ctrl + C` before configuring Supervisor. If port 9000 is occupied, choose another available local port and update every reference consistently.

## 3. Add the Nginx proxy

In CloudPanel, open **Your Site → Vhost** and back up the existing configuration.

Add these locations **inside the existing HTTPS `server` block**. Preserve Laravel's PHP settings and `location /` block; avoid duplicate locations.

```nginx
location ^~ /app/ {
    proxy_pass http://127.0.0.1:9000;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_read_timeout 3600s;
    proxy_send_timeout 3600s;
}

location ^~ /apps/ {
    proxy_pass http://127.0.0.1:9000;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_read_timeout 3600s;
    proxy_send_timeout 3600s;
}
```

`/app/` handles WebSocket connections; `/apps/` handles broadcasting API requests. The proxy port must match Reverb's internal listener.

Save through CloudPanel, which validates the syntax. If validation fails, review the error or restore your saved configuration. See [CloudPanel Vhost editing](https://www.cloudpanel.io/docs/v2/frontend-area/vhost/).

## 4. Keep Reverb running with Supervisor

**VPS — root:** Create `/etc/supervisor/conf.d/laravel-reverb.conf`:

```bash
nano /etc/supervisor/conf.d/laravel-reverb.conf
```

Paste, replacing the site user, directory, and PHP path:

```ini
[program:laravel-reverb]
process_name=%(program_name)s
command=/usr/bin/php /home/SITE_USER/htdocs/example.com/artisan reverb:start --host=127.0.0.1 --port=9000
directory=/home/SITE_USER/htdocs/example.com
user=SITE_USER
autostart=true
autorestart=true
startsecs=5
redirect_stderr=true
stdout_logfile=/home/SITE_USER/reverb.log
stopasgroup=true
killasgroup=true
stopwaitsecs=30
```

Check the PHP path with `command -v php` in the site user session. Then load the configuration as **root**:

```bash
supervisorctl reread
supervisorctl update
supervisorctl status laravel-reverb
```

Expect `RUNNING`.

## 5. Verify events and access

Events implementing `ShouldBroadcast` normally need a working [queue worker](01-queue-and-scheduler.md). Events using `ShouldBroadcastNow` broadcast immediately.

In your development source, restrict `allowed_origins` in `config/reverb.php` to trusted domains, for example:

```php
'allowed_origins' => ['example.com'],
```

Deploy the change through Git. Private and presence channels also need appropriate Laravel authorization.

In the browser, open **Developer Tools → Network → WS** and refresh. Expect a connection such as `wss://example.com/app/YOUR_APP_KEY` with status **101 Switching Protocols**. Trigger an application event and confirm its update arrives.

**VPS — site user:** Check logs and the listener if needed:

```bash
tail -n 50 ~/reverb.log
ss -ltn | grep ':9000'
```

Expect `127.0.0.1:9000`. A 502 often means Reverb is stopped or the proxy uses the wrong port. If connections work but events do not arrive, inspect queues, broadcasting configuration, and channel authorization.

## 6. Restart after deployments

**VPS — site user:**

```bash
php artisan reverb:restart
```

Supervisor starts a new process with the updated code. Restarting briefly disconnects clients; Echo normally reconnects. A direct restart is also available as root: `supervisorctl restart laravel-reverb`.

## Check before finishing

Reverb listens locally, Supervisor keeps it running, browsers connect over WSS, and a test event arrives. Keep port 9000 private and restart Reverb after relevant deployments.

Reference: [Laravel Reverb](https://laravel.com/docs/reverb).

**Back to:** [Laravel Deployment Guide](../../README.md)
