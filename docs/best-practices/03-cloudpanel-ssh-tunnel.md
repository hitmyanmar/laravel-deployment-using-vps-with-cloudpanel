# 03 — CloudPanel Access Through an SSH Tunnel

Access CloudPanel through an authenticated SSH connection while keeping its management port closed to the public internet.

**Before you start:** CloudPanel is installed and SSH access works. Keep your current access available until you have tested the tunnel.

The core guide uses `https://SERVER_IP:8443` for direct browser access. This optional method opens CloudPanel at `https://localhost:8443` instead. It works with either SSH password login or SSH keys.

## 1. Open the tunnel

**Local computer** — open a separate terminal:

```bash
ssh -N -L 8443:127.0.0.1:8443 root@SERVER_IP
```

Enter your VPS password when prompted. If you use an [SSH key](01-ssh-keys.md), add `-i ~/.ssh/laravel_vps` to the command.

Keep this terminal open. No output is normal: the connection forwards local port 8443 to CloudPanel on the VPS. Closing the terminal stops the tunnel.

## 2. Open CloudPanel in your browser

Visit:

```text
https://localhost:8443
```

A certificate warning may appear because CloudPanel's certificate is self-signed or does not match `localhost`. Proceed only after confirming the SSH connection is to your intended VPS. Log in with your CloudPanel administrator account and 2FA.

The tunnel provides the connection; it does not replace CloudPanel's login.

## 3. Block public management access

> Starting the tunnel does not automatically close port 8443 to the internet.

Once the tunnel works, follow [Firewall Configuration](02-firewall.md#4-if-you-prefer-an-ssh-tunnel) to remove public 8443 allowances. Keep SSH access available.

Check that `https://localhost:8443` still opens through the tunnel and direct access at `https://SERVER_IP:8443` is blocked.

## 4. Reconnect when needed

Run the same tunnel command whenever you need CloudPanel. When finished, press `Ctrl + C` in the tunnel terminal.

If local port 8443 is already in use, use another local port, for example:

```bash
ssh -N -L 8444:127.0.0.1:8443 root@SERVER_IP
```

Then open `https://localhost:8444`. The remote CloudPanel port remains 8443.

## Check before finishing

You can log in through the tunnel while public port 8443 stays blocked. Your SSH credentials and CloudPanel credentials remain separate.

**Back to:** [Laravel Deployment Guide](../../README.md#best-practices)
