# 09 — Updating Production

Deploy new application changes using Git, then refresh dependencies, assets, and Laravel caches.

**Before you start:** Test your changes, push them to GitHub, review migrations, and keep a recent [database and uploads backup](10-backups.md). These updates change files in the live directory and may cause brief downtime.

## 1. Open the application session

**Local computer:**

```bash
ssh -i ~/.ssh/laravel_vps root@SERVER_IP
```

**VPS — root:**

```bash
sudo -iu SITE_USER
```

**VPS — site user:** Run the rest of this chapter here:

```bash
cd ~/htdocs/example.com
git branch --show-current
git status
git log -1 --oneline
```

Confirm the production branch and review unexpected local changes. Record the current commit for recovery. Application code should normally change through Git.

## 2. Decide whether to use maintenance mode

For updates that could interrupt requests, enable maintenance mode before changing files:

```bash
php artisan down
```

Visitors receive a maintenance response until you bring the application back online. Small updates may not need this step, but in-place deployment does not guarantee zero downtime.

## 3. Pull code and update dependencies

```bash
git pull --ff-only
```

`--ff-only` stops if Git would need to merge diverged branches. If it fails, review the branch and local changes; avoid blindly discarding production files with `git reset --hard`.

If the release adds environment variables, edit `.env` now and clear cached configuration before commands that need them:

```bash
nano .env
php artisan config:clear
```

Preserve the existing production `APP_KEY`.

Install the PHP dependencies locked by the release:

```bash
composer install --no-dev --optimize-autoloader
```

Use `composer install` for deployment. Dependency upgrades belong in development, where they can be tested and committed with `composer.lock`.

If the application has a frontend build, install and rebuild its locked dependencies:

```bash
npm ci
npm run build
```

This requires `package-lock.json`. Skip these commands when no frontend build is needed.

## 4. Apply migrations and rebuild caches

For releases with migrations:

```bash
php artisan migrate
php artisan migrate:status
```

Review Laravel's production confirmation before accepting it. Use `--force` only for reviewed non-interactive deployments.

> Back up existing production data before schema changes. Never run `migrate:fresh` on a live database; it drops tables.

Rebuild production caches:

```bash
php artisan optimize
```

## 5. Restart persistent services, if used

Run only the commands for services you configured:

```bash
# Queue workers
php artisan queue:restart

# Laravel Reverb
php artisan reverb:restart
```

These commands ask running processes to exit gracefully. Supervisor must restart them so they load the new code. Other persistent runtimes, such as Octane or Inertia SSR, need their own reload procedure.

## 6. Bring the site online and verify

When all deployment steps succeed, leave maintenance mode if you enabled it:

```bash
php artisan up
```

Test the affected features, login, assets, and database operations in your browser. Confirm the deployed commit and inspect recent errors:

```bash
git log -1 --oneline
tail -n 50 storage/logs/laravel.log
```

Your log filename may differ.

### If a step fails

Stop and read the error. Keep maintenance mode enabled if the application is unsafe to serve. Fix the issue or redeploy a previously tested version, then verify before reopening the site.

Reverting Git code does **not** restore database changes or uploaded files. Some migrations cannot be safely reversed; use your recovery plan and verified backups when needed.

## Check before finishing

The expected commit is deployed, migrations and builds succeeded, used background services loaded the new code, and the site works with maintenance mode disabled.

For command reference, see the [cheatsheet](../CHEATSHEET.md#typical-update). For automation, see [GitHub Actions](advanced/04-ci-cd.md).

**Next:** [10 — Backups & Recovery](10-backups.md)
