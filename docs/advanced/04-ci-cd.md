# 04 — Automated Deployment with GitHub Actions

Run your deployment commands automatically when code is pushed to the production branch.

**Before you start:** Complete a successful [manual update](../08-updating-production.md). Your site user must have SSH access and working GitHub repository access. Keep recent backups and review migrations before deployment.

```text
Push to main → GitHub Actions → SSH to VPS → Pull, install, build, migrate, optimize
```

This updates the live application directory and may cause brief errors. The workflow stops on failure; it has no automatic rollback. Zero-downtime deployment needs a separate release-based design.

## 1. Create a dedicated deployment key

**Local computer:**

```bash
mkdir -p ~/.ssh
ssh-keygen -t ed25519 -f ~/.ssh/laravel_ci_cd -C "github-actions-deploy"
cat ~/.ssh/laravel_ci_cd.pub
```

Use a new filename if it already exists. Leave the passphrase empty for this unattended workflow, and protect the private key.

Add the **public key** to the site's primary user through **CloudPanel → Your Site → Settings → Site User Settings**. CloudPanel also provides SSH user/key management under **SSH/FTP**.

Test from your **local computer**:

```bash
ssh -i ~/.ssh/laravel_ci_cd SITE_USER@SERVER_IP
```

It should log in without an account password. Use the site user to limit deployment privileges.

This key connects **GitHub Actions to the VPS**. The separate GitHub Deploy Key from [Chapter 05](../05-deploy-laravel.md#3-prepare-github-access) still lets **the VPS pull from GitHub**. Both connections must work without interactive prompts.

## 2. Verify the server's identity

Obtain the server fingerprint from a trusted VPS session or your provider's console.

**VPS — root:**

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

**Local computer:** Retrieve the host key and check its fingerprint:

```bash
ssh-keyscan -t ed25519 SERVER_IP > laravel_known_hosts
ssh-keygen -lf laravel_known_hosts
```

Compare the fingerprints. Continue only if they match; `ssh-keyscan` by itself does not establish trust. After verification, display the entry you will save in GitHub:

```bash
cat laravel_known_hosts
```

## 3. Add GitHub secrets

Open **Repository → Settings → Secrets and variables → Actions → New repository secret**.

| Secret | Value |
| --- | --- |
| `DEPLOY_HOST` | VPS public IP |
| `DEPLOY_USER` | CloudPanel site username |
| `DEPLOY_SSH_KEY` | Complete contents of the private key `laravel_ci_cd` |
| `DEPLOY_KNOWN_HOSTS` | Verified contents of `laravel_known_hosts` |

To display the deployment private key on your **local computer**:

```bash
cat ~/.ssh/laravel_ci_cd
```

Copy it directly into the secret, including the BEGIN/END lines. Keep it out of Git, chat messages, and logs. Restrict who can edit production workflows.

## 4. Add the workflow

**Local computer**, in your Laravel repository: Create `.github/workflows/deploy.yml` with:

```yaml
name: Deploy Laravel

on:
  push:
    branches:
      - main
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: production-deploy
  cancel-in-progress: false

jobs:
  deploy:
    name: Deploy to VPS
    runs-on: ubuntu-latest
    steps:
      - name: Configure SSH
        env:
          DEPLOY_SSH_KEY: ${{ secrets.DEPLOY_SSH_KEY }}
          DEPLOY_KNOWN_HOSTS: ${{ secrets.DEPLOY_KNOWN_HOSTS }}
        run: |
          mkdir -p ~/.ssh
          chmod 700 ~/.ssh
          printf '%s\n' "$DEPLOY_SSH_KEY" > ~/.ssh/deploy_key
          chmod 600 ~/.ssh/deploy_key
          printf '%s\n' "$DEPLOY_KNOWN_HOSTS" > ~/.ssh/known_hosts
          chmod 600 ~/.ssh/known_hosts

      - name: Deploy application
        env:
          DEPLOY_HOST: ${{ secrets.DEPLOY_HOST }}
          DEPLOY_USER: ${{ secrets.DEPLOY_USER }}
        run: |
          ssh -i ~/.ssh/deploy_key \
            -o IdentitiesOnly=yes \
            -o BatchMode=yes \
            -o StrictHostKeyChecking=yes \
            "$DEPLOY_USER@$DEPLOY_HOST" 'bash -se' <<'REMOTE'
          set -e
          cd ~/htdocs/example.com

          if [ "$(git branch --show-current)" != "main" ]; then
            echo "Incorrect production branch"
            exit 1
          fi
          if [ -n "$(git status --porcelain)" ]; then
            echo "Uncommitted changes found on server"
            exit 1
          fi

          # Load Node.js installed for this site user in Chapter 06
          export NVM_DIR="$HOME/.nvm"
          . "$NVM_DIR/nvm.sh" --no-use
          nvm use 26

          git pull --ff-only origin main
          composer install --no-dev --optimize-autoloader --no-interaction
          npm ci
          npm run build
          php artisan migrate --force
          php artisan optimize
          echo "Deployment completed successfully"
          REMOTE
```

Before committing:

- Replace `example.com` with the actual site directory.
- Replace `main` in the trigger, branch check, and pull command if needed.
- Complete the [site user's Node.js setup](../06-production-setup.md#5-build-frontend-assets-if-needed) first. Match `nvm use 26` to the installed version your application needs; deployment does not install it automatically.
- Remove the NVM-loading block and npm commands if your application has no frontend build.
- Ensure PHP and Composer are available in the site's non-interactive SSH environment with compatible versions. Use absolute paths if needed.
- Configure new `.env` values before releasing code that needs them; clear stale config with `php artisan config:clear` before dependent commands.

The remote script explicitly loads `$HOME/.nvm/nvm.sh` because non-interactive Bash sessions do not normally load shell profiles. If you installed NVM in a different directory, update `NVM_DIR`. See [NVM's shell-loading guidance](https://github.com/nvm-sh/nvm#installing-in-docker).

`concurrency` prevents overlapping runs of this workflow. `--ff-only` prevents unexpected Git merges, and `--force` allows reviewed migrations without an interactive prompt.

For changes requiring maintenance mode, add `php artisan down` before pulling code and `php artisan up` only after all deployment steps succeed. A failure can leave maintenance mode enabled; investigate before reopening the site.

<details>
<summary>Optional: Restart queue workers and Reverb</summary>

Inside the remote script, after `php artisan optimize`, add only the commands for services you use:

```bash
php artisan queue:restart
php artisan reverb:restart
```

Supervisor must restart the exited processes. See [queue workers](01-queue-and-scheduler.md) and [Reverb](02-laravel-reverb.md).

</details>

<details>
<summary>Optional: Protect deployments with a GitHub environment</summary>

Create a `production` environment under **Repository → Settings → Environments**. Configure available branch restrictions or approval rules, and move secrets there if desired.

Add `environment: production` to the `deploy` job alongside `runs-on`. GitHub applies the environment's rules before the job starts. Availability depends on repository visibility and your GitHub plan; see [GitHub environments](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments).

</details>

## 5. Run and verify

**Local computer**, inside the Laravel repository:

```bash
git add .github/workflows/deploy.yml
git commit -m "Add Laravel deployment workflow"
git push origin main
```

Open **GitHub → Actions → Deploy Laravel** and inspect the run logs. You can also use **Run workflow** to start it manually; the script deploys the latest code from its configured production branch.

After success, test the live site's changed features, authentication, assets, and background jobs. Confirm the deployed commit as the **VPS — site user**:

```bash
cd ~/htdocs/example.com
git log -1 --oneline
```

### If deployment fails

| Failure | Check |
| --- | --- |
| SSH permission denied | Matching deployment keys, username, SSH permissions |
| Host verification failed | Reverify the trusted fingerprint before replacing the secret |
| Git pull failed | Branch, local changes, VPS GitHub Deploy Key |
| Composer/npm failed | Runtime versions, lockfiles, non-interactive PATH |
| Migration failed | Exact database error, current application state, recovery plan |

GitHub's runner must reach your SSH port. If it is restricted to trusted IPs, use a suitable runner or deployment access method while preserving that protection.

## Check before finishing

The workflow succeeds, the expected commit is live, and application checks pass. Keep your production branch protected and backups current. Reverting code does not reverse database changes.

References: [GitHub Actions](https://docs.github.com/en/actions), [GitHub Actions secrets](https://docs.github.com/en/actions/security-for-github-actions/security-guides/using-secrets-in-github-actions).

**Back to:** [Laravel Deployment Guide](../../README.md)
