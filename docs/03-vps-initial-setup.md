# 03 — VPS Initial Setup & Security

Set up SSH key access and a firewall before installing CloudPanel.

**Before you start:** Use a clean Ubuntu 26.04 LTS VPS, as selected in [Chapter 02](02-domain-and-vps.md). Keep your provider's recovery console available.

## 1. Connect to the server

**Local computer** — if your provider supplied a root password:

```bash
ssh root@SERVER_IP
```

If you already installed an SSH public key, use its matching private key:

```bash
ssh -i ~/.ssh/laravel_vps root@SERVER_IP
```

Use your provider's login username if it differs from `root`. For a sudo account, use `sudo -i` when a later step requires a root shell.

On your first SSH connection, a server identity prompt is normal. Verifying the fingerprint through your VPS provider’s console is recommended before accepting

**VPS — root:** Check the OS, memory, and disk:

```bash
cat /etc/os-release
free -h
df -h
```

## 2. Create an SSH key

Skip this step if you already have a working key for this VPS.

**Local computer** — open a separate terminal:

```bash
mkdir -p ~/.ssh
ssh-keygen -t ed25519 -f ~/.ssh/laravel_vps -C "laravel-vps"
```

Set a passphrase when prompted. If that filename already exists, choose another name to avoid overwriting it.

| File                     | Purpose                             |
| ------------------------ | ----------------------------------- |
| `~/.ssh/laravel_vps`     | Private key; stays on your computer |
| `~/.ssh/laravel_vps.pub` | Public key; add this to the server  |

### Add the public key to the VPS

If your provider supports adding SSH keys during VPS creation, you can paste the public key into its setup page. For an existing VPS, add it manually:

**Local computer** — Git Bash on Windows, or Terminal on macOS/Linux:

```bash
cat ~/.ssh/laravel_vps.pub
```

Copy the entire line beginning with `ssh-ed25519`. You can also open the `.pub` file in a text editor. On Windows, it is normally at `C:\Users\YOUR_USERNAME\.ssh\laravel_vps.pub`.

**VPS — root:** Return to the server session from Step 1, or open your provider's browser console and log in as root. Create the SSH directory and open the authorized keys file:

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
ssh -o PreferredAuthentications=publickey -o PasswordAuthentication=no \
-i ~/.ssh/laravel_vps root@SERVER_IP
```

You may be asked for the key's passphrase. A successful login without the server account password confirms key access works.

Only consider disabling SSH password authentication after this test succeeds and recovery-console access is confirmed. For another computer, create a separate key pair and add its public key too.

## 4. Configure the firewall

Use your **VPS provider's firewall** when available. Create inbound rules and attach them to the VPS:

| TCP port | Allow from                     | Purpose                         |
| -------- | ------------------------------ | ------------------------------- |
| 22       | Your trusted IP when practical | SSH                             |
| 80       | Anywhere                       | HTTP and certificate validation |
| 443      | Anywhere                       | HTTPS                           |

Block other unsolicited inbound traffic, including **8443** (CloudPanel) and **3306** (MySQL). Verify that the provider's firewall uses an allowlist/default-deny policy.

> Keep port 8443 private before installation. An exposed first-run page could let someone else create the initial CloudPanel administrator. Chapter 04 uses an SSH tunnel for access.

Test another SSH connection after applying the rules. If you use a custom SSH port, allow that port instead of 22.

<details>
<summary>Alternative: UFW when your provider has no firewall</summary>

**VPS — root:** Keep the existing SSH session open while applying these rules:

```bash
apt update
apt install -y ufw
ufw default deny incoming
ufw default allow outgoing
ufw allow 22/tcp
ufw allow 80/tcp
ufw allow 443/tcp
ufw deny 8443/tcp
ufw enable
ufw status verbose
```

Allow your actual SSH port before enabling UFW. Test access from a second terminal.

CloudPanel may change UFW rules during installation. Recheck afterward and ensure 8443 remains blocked publicly. A provider firewall protects this port independently of local rule changes.

</details>

## Check before continuing

- SSH key login works in a second terminal.
- Recovery-console access is available.
- The firewall allows SSH, HTTP, and HTTPS while keeping ports 8443 and 3306 private.

**Next:** [04 — CloudPanel Installation](04-cloudpanel-installation.md)
