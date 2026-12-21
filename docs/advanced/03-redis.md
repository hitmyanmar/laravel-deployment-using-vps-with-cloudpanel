# 03 — Redis for Laravel

Connect Laravel to a local Redis instance for caching, with optional sessions and queues.

**Before you start:** Your application works in production. Open [site user/root sessions](../../CHEATSHEET.md#connect-and-open-the-application). Start with caching; change other drivers only when your application needs them.

## 1. Check or install Redis

**VPS — root:**

```bash
systemctl status redis-server
redis-cli ping
```

If the service is active and the response is `PONG`, continue to Step 2. If Redis is absent:

```bash
apt update
apt install -y redis-server
systemctl enable --now redis-server
redis-cli ping
```

Review an existing installation before changing it, especially if other applications use it.

## 2. Keep Redis private

**VPS — root:** Review `/etc/redis/redis.conf`:

```bash
nano /etc/redis/redis.conf
```

For this single-VPS setup, verify:

```text
bind 127.0.0.1
protected-mode yes
port 6379
```

If changed, restart and check the listener:

```bash
systemctl restart redis-server
ss -lntp | grep ':6379'
```

It should listen at `127.0.0.1:6379`. Keep port **6379** blocked in the public firewall.

> Local binding assumes trusted users and applications on the VPS. Shared servers with untrusted users need Redis authentication and access controls. Redis database numbers and key prefixes provide organization, not isolation. See [Redis security](https://redis.io/docs/latest/operate/oss_and_stack/management/security/).

## 3. Choose the PHP client

**VPS — site user**, inside the Laravel directory:

```bash
php -m | grep -i redis
```

If the PhpRedis extension is available, set this in `.env`:

```dotenv
REDIS_CLIENT=phpredis
```

CloudPanel may use different PHP versions for the terminal and website. The extension must be enabled for both runtimes you use.

<details>
<summary>Alternative: Use Predis if PhpRedis is unavailable</summary>

**Local computer**, in your development project:

```bash
composer require predis/predis
```

Commit the Composer files and deploy them. On production, set:

```dotenv
REDIS_CLIENT=predis
```

</details>

## 4. Enable Redis caching

**VPS — site user:** Edit `.env` with your connection settings:

```dotenv
REDIS_HOST=127.0.0.1
REDIS_PASSWORD=null
REDIS_PORT=6379
REDIS_DB=0
REDIS_CACHE_DB=1
REDIS_PREFIX=example_production_

CACHE_STORE=redis
```

`REDIS_PASSWORD=null` assumes this trusted local instance has no authentication. Use the actual credentials if authentication is configured. Choose a unique prefix per application/environment to prevent accidental key collisions.

Refresh configuration and open Tinker:

```bash
php artisan optimize
php artisan tinker
```

**Inside Tinker:**

```php
cache()->put('redis-guide-test', 'Hello Redis', 60);
cache()->get('redis-guide-test');
cache()->forget('redis-guide-test');
exit;
```

The `get` call should return `"Hello Redis"`. If Tinker is unavailable because it is a development dependency, verify a temporary cache value through your application's existing code instead.

Avoid `FLUSHALL` or `FLUSHDB`; they can remove other applications' data, sessions, or jobs. Review the scope of any cache-clearing command on a shared store.

## 5. Optional: Move sessions to Redis

Set in `.env`:

```dotenv
SESSION_DRIVER=redis
SESSION_CONNECTION=default
```

Then run `php artisan optimize` as the site user and test login/session persistence. Switching drivers does not migrate existing sessions and can log users out.

## 6. Optional: Move queues to Redis

First ensure [Supervisor queue workers](01-queue-and-scheduler.md) are configured. Finish or safely migrate pending jobs in the old queue; changing the connection does not move them.

Set in `.env`:

```dotenv
QUEUE_CONNECTION=redis
```

**VPS — site user:**

```bash
php artisan optimize
php artisan queue:restart
```

**VPS — root:** Restart the Supervisor workers to ensure they load the new connection:

```bash
supervisorctl restart 'laravel-worker:*'
supervisorctl status
```

Dispatch a test job and confirm it completes. Setting the Redis connection alone does not process jobs.

## 7. Monitor memory and persistence

**VPS — root:**

```bash
redis-cli INFO memory | grep used_memory_human
systemctl status redis-server
journalctl -u redis-server -n 50
```

Cache is usually disposable. Sessions and queued jobs may be important, so plan persistence, memory limits, and recovery accordingly. Avoid eviction policies that can silently discard jobs. Redis does not replace your primary database or its backups.

## Check before finishing

Redis returns `PONG`, listens locally, and Laravel can store and retrieve a cache value. Test sessions and queued jobs if you enabled them.

References: [Laravel Redis](https://laravel.com/docs/redis), [Redis documentation](https://redis.io/docs/latest/).

**Back to:** [Laravel Deployment Guide](../../README.md)
