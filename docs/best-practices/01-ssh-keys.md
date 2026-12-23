# 01 — SSH Key Authentication

Use an SSH key for convenient ongoing VPS access. This is optional; the core guide uses password-based SSH login.

**Before you start:** Have working access to your VPS and its recovery console. Open a root session using the [CloudPanel installation chapter](../03-cloudpanel-installation.md#1-connect-to-the-vps). Use Git Bash on Windows, or Terminal on macOS/Linux, for local commands.

An SSH key for VPS access is separate from the GitHub Deploy Key used to pull a private repository, or the dedicated key used by GitHub Actions.

## 1. Create an SSH key

Skip key creation if you already have a working key for this VPS.

**Local computer** — open a separate terminal:

```bash
mkdir -p ~/.ssh
ssh-keygen -t ed25519 -f ~/.ssh/laravel_vps -C "laravel-vps"
```

Set a passphrase when prompted. If that filename already exists, choose another name to avoid overwriting it.

| File | Purpose |
| --- | --- |
| `~/.ssh/laravel_vps` | Private key; stays on your computer |
| `~/.ssh/laravel_vps.pub` | Public key; add this to the server |

## 2. Add the public key to the VPS

If your provider supports adding SSH keys during VPS creation, you can paste the public key into its setup page. For an existing VPS, add it manually:

**Local computer:**

```bash
cat ~/.ssh/laravel_vps.pub
```

Copy the entire line beginning with `ssh-ed25519`. You can also open the `.pub` file in a text editor. On Windows, it is normally at `C:\Users\YOUR_USERNAME\.ssh\laravel_vps.pub`.

**VPS — root:** Return to your server session, or open your provider's browser console and log in as root. Create the SSH directory and open the authorized keys file:

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
nano ~/.ssh/authorized_keys
```

Paste your public key on its own line. Keep any existing keys. Save with `Ctrl + O`, press `Enter`, then exit with `Ctrl + X`.

Set the file permissions:

```bash
chmod 600 ~/.ssh/authorized_keys
```

Only copy the **public key** (`laravel_vps.pub`). Keep the private key (`laravel_vps`) on your computer.

<details>
<summary>Optional shortcut: Add the key with one command</summary>

Use this instead of the manual steps if password-based SSH login is available. Run it on your **local computer** in Git Bash (Windows) or a Bash-compatible terminal (macOS/Linux). The command is not written for PowerShell or Command Prompt.

```bash
cat ~/.ssh/laravel_vps.pub | ssh root@SERVER_IP \
'umask 077; mkdir -p ~/.ssh; cat >> ~/.ssh/authorized_keys; chmod 700 ~/.ssh; chmod 600 ~/.ssh/authorized_keys'
```

Enter the server password when asked. This adds the public key and sets the SSH directory permissions.

</details>

## 3. Test key access

Keep your current server session open. In a new **local computer** terminal, run:

```bash
ssh -o PreferredAuthentications=publickey -o PasswordAuthentication=no -i ~/.ssh/laravel_vps root@SERVER_IP
```

You may be asked for the key's passphrase. A successful login without the server account password confirms key access works.

For future connections, use:

```bash
ssh -i ~/.ssh/laravel_vps root@SERVER_IP
```

Adding a key does **not** disable password-based SSH login. The `PasswordAuthentication=no` option above affects only that test connection. Disabling server-side password login is a separate hardening choice; only consider it after key access and recovery-console access are verified.

For another computer, create a separate key pair and add its public key too. These steps authorize the account whose `authorized_keys` file you edited. For direct CloudPanel site-user access, add your public key through that site's **Settings → Site User Settings**.

## Check before finishing

A new terminal connects using your key, and the private key remains protected on your computer. You can keep following the core guide with key login instead of password login.

Reference: [Ubuntu SSH keys](https://ubuntu.com/server/docs/how-to/security/openssh-server/#ssh-keys).

**Next best practice:** [02 — Firewall Configuration](02-firewall.md)

**Back to:** [Laravel Deployment Guide](../../README.md#best-practices)
