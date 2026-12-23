# 06 — Laravel Production Setup

Create your database and configure Laravel to run in production.

**Before you start:** Complete Chapter 05. Continue in its [site user session](05-deploy-laravel.md#2-switch-to-the-site-user). All application commands below run as **VPS — site user**, inside `~/htdocs/example.com`, unless labeled otherwise.

## 1. Create the database

In CloudPanel, open **Sites → Your Website → Manage → Databases → Add Database**.

Enter a database name, a dedicated database username, and a strong password. Save the credentials securely; you will put them in `.env` shortly. Use this application user for Laravel's database connection.

## 2. Install PHP dependencies

**VPS — site user:**

```bash
cd ~/htdocs/example.com
php -v
composer --version
composer install --no-dev --prefer-dist --optimize-autoloader --no-interaction
```

Composer installs the tested versions in `composer.lock`, excluding development packages. Resolve any missing extensions or PHP compatibility errors before continuing.

CloudPanel's website PHP version and your terminal's `php` version can differ. Both must meet your project's requirements.

## 3. Configure the environment

For a new installation without an existing `.env`:

```bash
cp .env.example .env
nano .env
```

Set your production values:

```dotenv
APP_NAME="Example App"
APP_ENV=production
APP_DEBUG=false
APP_URL=https://example.com

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=example_db
DB_USERNAME=example_user
DB_PASSWORD="YOUR_DATABASE_PASSWORD"
```

Also configure the mail, session, cache, queue, and external services your application uses. In Nano, save with `Ctrl + O`, press `Enter`, and exit with `Ctrl + X`.

For a **brand-new production environment**, generate the application encryption key:

```bash
php artisan key:generate
```

> If you are moving or restoring an existing production application, preserve its original `.env` and `APP_KEY`. Changing the key can make encrypted data unreadable. Keep a secure copy outside the VPS, and never commit production `.env` files to Git.

`APP_DEBUG=false` keeps detailed errors private. Use logs when troubleshooting.

## 4. Run migrations

After reviewing and testing your application's migrations:

```bash
php artisan migrate --force
php artisan migrate:status
```

`--force` allows production migrations without an interactive prompt. For an existing database, [create a backup](09-backups.md#2-create-a-manual-backup) first. Run production seeders only when your application specifically requires them.

## 5. Build frontend assets, if needed

Skip this section for applications with no frontend build. For Vite, Vue, React, or Inertia, check the installed tools:

```bash
node -v
npm -v
```

Use a supported Node.js version compatible with your `package.json` and build tools.

<details>
<summary>Install Node.js if it is missing or incompatible</summary>

**VPS — site user:** Follow [CloudPanel's Node.js for PHP Sites guide](https://www.cloudpanel.io/docs/v2/php/guides/nodejs/) to install Node.js with **NVM (Node Version Manager)**. NVM manages Node.js versions for this Linux user.

If NVM is not already installed (`command -v nvm`), install it and reload your shell environment:

```bash
export NVM_DIR="$HOME/.nvm"
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.5/install.sh | bash
source ~/.bashrc
command -v nvm
```

The last command should print `nvm`. The installer version above follows CloudPanel's example; check its linked guide for updates.

Install and activate a compatible Node.js version. This example uses **Node.js 26 LTS**:

```bash
nvm install 26
nvm use 26
nvm alias default 26
node -v
npm -v
```

`nvm install 26` installs the latest available 26.x release. Replace `26` if your project requires a different supported version. The default alias selects that version in future shells that load NVM. Continue in the same site user session to build your assets.

</details>

**VPS — site user:** Install locked dependencies and build:

```bash
npm ci
npm run build
ls -la public/build
```

`npm ci` requires a committed `package-lock.json`. Create and commit it during development if missing. A standard Laravel Vite build produces `public/build/manifest.json` and asset files.

A typical Inertia application without SSR needs Node.js during the build only. SSR requires an additional running service.

## 6. Configure storage and optimize

Check directory ownership and permissions:

```bash
ls -ld storage bootstrap/cache
```

If the site user owns the application files, ensure the required directories are writable:

```bash
chmod -R ug+rwX storage bootstrap/cache
```

The site user and PHP-FPM process need appropriate access. Fix ownership problems at their source; avoid `chmod -R 777`.

If your application serves local public uploads, create the storage link:

```bash
php artisan storage:link
```

This links `public/storage` to `storage/app/public`. Skip it if your application does not use that disk.

Finally, cache production configuration, routes, events, and views:

```bash
php artisan optimize
php artisan about
```

Rebuild caches after changing `.env`. Clear stale configuration first with `php artisan config:clear` when a command needs the updated values immediately.

## Check before continuing

Laravel's `about` command runs, migrations are applied, required frontend assets exist, and `APP_DEBUG=false` is set. HTTPS is configured next.

**Need help?** [Troubleshooting](../TROUBLESHOOTING.md)

**Next:** [07 — SSL & Security](07-ssl-security.md)
