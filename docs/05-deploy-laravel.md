# 05 — Deploy Laravel from GitHub

Create a PHP site in CloudPanel and place your Laravel source code on the VPS.

**Before you start:** CloudPanel is installed, your domain points to the VPS, and your application is on GitHub.

## 1. Create the site

Open CloudPanel at `https://SERVER_IP:8443` and log in, as shown in [Chapter 03](03-cloudpanel-installation.md#4-open-cloudpanel). If you configured an optional tunnel, use that access method instead.

1. Choose **Sites → Add Site → Create a PHP Site**.
2. Select a compatible **Laravel** application template.
3. Enter your domain, such as `example.com`.
4. Select the PHP version required by your application's `composer.json`.
5. Create a dedicated **site user** and a strong password, then create the site.

CloudPanel creates the Linux user, site directory, and Nginx configuration. Template names can vary; see the [CloudPanel Laravel guide](https://www.cloudpanel.io/docs/v2/php/applications/laravel/).

## 2. Switch to the site user

**Local computer:** Connect to the VPS:

```bash
ssh root@SERVER_IP
```

**VPS — root:** Replace `SITE_USER` with the username you just created:

```bash
sudo -iu SITE_USER
```

**VPS — site user:** Confirm your user and directory:

```bash
whoami
cd ~/htdocs
ls -la
```

Keep this session for the remaining commands. Git, Composer, npm, and Artisan should run as this user.

## 3. Prepare GitHub access

For a **public repository**, use HTTPS in Step 4. For a **private repository**, complete the following setup first.

<details>
<summary>Private repository: Create a read-only GitHub Deploy Key</summary>

**VPS — site user:**

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
ssh-keygen -t ed25519 -f ~/.ssh/github_deploy -C "laravel-deploy"
cat ~/.ssh/github_deploy.pub
```

Choose another filename if the key already exists. For unattended Git pulls, this example needs a key without a passphrase. Scope it to this repository and protect the private key on the VPS.

Copy the **public key** into GitHub: **Repository → Settings → Deploy keys → Add deploy key**. Leave **Allow write access** unchecked.

Test access:

```bash
ssh -i ~/.ssh/github_deploy -o IdentitiesOnly=yes -T git@github.com
```

Before accepting GitHub's host key, compare it with [GitHub's official fingerprints](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints).

GitHub should confirm authentication. Exit status `1` is normal after successful authentication because GitHub does not provide a shell.

Your VPS password or optional SSH key authenticates **your computer to the VPS**. The `github_deploy` key authenticates **the VPS to GitHub**. Upload only `github_deploy.pub` to GitHub's Deploy keys page.

</details>

## 4. Clone the application

**VPS — site user:** CloudPanel creates a default directory for the new site. Following its [Laravel setup instructions](https://www.cloudpanel.io/docs/v2/php/applications/laravel/#creating-a-laravel-project), remove that generated directory before cloning your repository into the same path.

Use the actual site directory name throughout, such as `example.com`, `www.example.com`, or your subdomain. Check the location and contents first:

```bash
cd ~/htdocs
pwd
ls -la example.com
```

> Only remove a newly created, unused site's default directory. This permanently deletes its contents. If it contains application code, uploads, or other important files, stop and back them up first.

Remove the default directory:

```bash
cd ~/htdocs && rm -rf -- example.com
```

If the directory does not exist, skip the removal and continue with cloning.

For a **public repository**:

```bash
git clone https://github.com/OWNER/REPO.git example.com
cd example.com
```

For a **private repository**, use these commands instead:

```bash
GIT_SSH_COMMAND="ssh -i $HOME/.ssh/github_deploy -o IdentitiesOnly=yes" \
git clone git@github.com:OWNER/REPO.git example.com
cd example.com
git config core.sshCommand "ssh -i $HOME/.ssh/github_deploy -o IdentitiesOnly=yes"
```

The last command makes future Git pulls use this repository's Deploy Key.

Check that you cloned the correct project and branch:

```bash
ls -la
git remote -v
git branch --show-current
```

You should see `artisan`, `composer.json`, and directories such as `app`, `public`, and `storage`. If needed, switch to your production branch with `git switch main`.

## 5. Check the document root

In CloudPanel, open your site's **Settings → Domain Settings → Root Directory**. It must point to Laravel's `public` directory:

```text
/home/SITE_USER/htdocs/example.com/public
```

> Serving the project root could expose private files such as `.env`. Keep the web root set to `public`.

## Check before continuing

The application files belong to the site user, the correct Git branch is checked out, and the document root ends in `/public`. Browser errors are expected until dependencies and configuration are ready.

**Next:** [06 — Production Setup](06-production-setup.md)
