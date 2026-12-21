# 01 — Queue Workers & Scheduler

Run scheduled tasks with CloudPanel Cron Jobs and background jobs with Supervisor.

**Before you start:** Your Laravel application works in production. Use the [cheatsheet connection steps](../../CHEATSHEET.md#connect-and-open-the-application) to open a site user session and a separate root session when needed.

| Need | Setup |
| --- | --- |
| Run tasks at specific times | Laravel Scheduler + one Cron Job |
| Process queued emails, reports, or imports | Laravel queue worker + Supervisor |

These features are independent. Configure the sections your application needs.

## 1. Configure the scheduler

**VPS — site user**, inside your application directory:

```bash
php artisan schedule:list
php artisan schedule:run
command -v php
```

The first command lists scheduled tasks; the second runs tasks that are due. Note the PHP executable path for Cron.

In CloudPanel, open **Your Site → Cron Jobs → Add Cron Job**. Select **Every Minute** and enter:

```bash
cd /home/SITE_USER/htdocs/example.com && /usr/bin/php artisan schedule:run >> /dev/null 2>&1
```

Replace the user, domain directory, and PHP path. Cron may have a different environment from your terminal, so use an absolute PHP path compatible with your app.

Create only **one** scheduler Cron Job per application. Define the tasks themselves in Laravel. To diagnose Cron output, temporarily redirect to a site-user-writable log file instead of `/dev/null`.

## 2. Prepare the queue

Skip the remaining sections if your application only needs scheduled tasks.

**VPS — site user:** Set an asynchronous queue connection in `.env`. A simple starting point is:

```dotenv
QUEUE_CONNECTION=database
```

Database queues need the appropriate jobs tables. Check your existing migrations first. If the jobs migration is missing, create it **during development**, then commit and deploy it:

```bash
php artisan make:queue-table
```

Back on the **VPS — site user** session, apply the deployed migration if needed, refresh configuration, and test a worker:

```bash
php artisan migrate
php artisan optimize
php artisan queue:work --tries=3
```

Dispatch a test job through your application and confirm it is processed. Stop the manual worker with `Ctrl + C` before starting Supervisor.

`QUEUE_CONNECTION=sync` executes jobs during the request and needs no persistent worker. [Redis queues](03-redis.md) are another option once the basic setup works.

## 3. Install Supervisor

Supervisor keeps a process running after you disconnect and restarts it after exits or server reboots.

**VPS — root:**

```bash
apt update
apt install -y supervisor
systemctl enable --now supervisor
nano /etc/supervisor/conf.d/laravel-worker.conf
```

Paste this configuration, replacing `SITE_USER`, the application directory, and the PHP path:

```ini
[program:laravel-worker]
process_name=%(program_name)s_%(process_num)02d
command=/usr/bin/php /home/SITE_USER/htdocs/example.com/artisan queue:work --sleep=3 --tries=3 --timeout=60 --max-time=3600
directory=/home/SITE_USER/htdocs/example.com
user=SITE_USER
numprocs=1
autostart=true
autorestart=true
redirect_stderr=true
stdout_logfile=/home/SITE_USER/queue-worker.log
stopasgroup=true
killasgroup=true
stopwaitsecs=3600
```

Start with one worker. Its `--timeout` must be shorter than the queue connection's `retry_after` to reduce duplicate processing. Set `stopwaitsecs` longer than your longest job. The worker runs as the site user.

Load the configuration:

```bash
supervisorctl reread
supervisorctl update
supervisorctl status
```

You should see `laravel-worker:laravel-worker_00` with status `RUNNING`. Use a distinct program name and config file for each additional application.

## 4. Operate and update workers

**VPS — site user:** After deployments, ask workers to finish their current jobs and exit:

```bash
php artisan queue:restart
```

Laravel sends this signal through its configured cache. The cache must work, and Supervisor's `autorestart=true` starts the replacement workers with new code.

To inspect failures:

```bash
php artisan queue:failed
tail -n 50 ~/queue-worker.log
```

After fixing the cause, retry a specific job with `php artisan queue:retry JOB_ID`. Check that retries cannot repeat payments or other external actions unintentionally.

**VPS — root:** Use these when you need direct process management:

```bash
supervisorctl status
supervisorctl stop 'laravel-worker:*'
supervisorctl start 'laravel-worker:*'
supervisorctl restart 'laravel-worker:*'
```

## Check before finishing

Scheduled tasks run through a single every-minute Cron Job, if configured. A dispatched queue job is processed, Supervisor reports `RUNNING`, and workers restart after deployments.

References: [Laravel scheduling](https://laravel.com/docs/scheduling), [Laravel queues](https://laravel.com/docs/queues), [CloudPanel Cron Jobs](https://www.cloudpanel.io/docs/v2/frontend-area/cron-jobs/).

**Back to:** [Laravel Deployment Guide](../../README.md)
