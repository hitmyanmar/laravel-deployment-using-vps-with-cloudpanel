# 02 — Firewall Configuration

Limit incoming traffic to the services you use. The core installation chapter includes a short setup precaution; this page explains the firewall rules in detail.

**Before you start:** Have a working SSH session and access to your provider's recovery console. Keep that session open and test another connection after changing rules.

## 1. Choose your CloudPanel access method

| Access method | Rule for TCP 8443 |
| --- | --- |
| Direct browser access at `https://SERVER_IP:8443` | Allow only your trusted public IP |
| Access through an SSH tunnel | Keep 8443 blocked publicly after testing the tunnel |

`YOUR_PUBLIC_IP` below means your computer/network's public IP, not the VPS IP or a local address such as `192.168.x.x`. Replace it before applying rules. If it changes, update your allowlist using the provider's console as needed.

Before installing CloudPanel, restricting 8443 protects its first-admin setup page. If CloudPanel is already installed, create your administrator account first and keep 2FA enabled.

## 2. Use the provider's firewall

A provider firewall or security group filters traffic before it reaches the server. In your provider's dashboard, configure an allowlist/default-deny policy and attach it to the VPS:

| TCP port | Allow from | Purpose |
| --- | --- | --- |
| 22 | Your trusted IP when practical | SSH |
| 80 | Anywhere | HTTP and certificate validation |
| 443 | Anywhere | HTTPS |
| 8443 | Your trusted IP for direct access | CloudPanel administration |

Use your actual SSH port if it differs from 22. With an SSH tunnel, omit the public 8443 allowance after testing the tunnel.

Do not add public allowances for MySQL **3306**, Redis **6379**, or internal Reverb **9000**. Verify the provider blocks other unsolicited inbound traffic.

Test a second SSH connection and your chosen CloudPanel access method before closing the first session.

## 3. Alternative: Use Ubuntu UFW

CloudPanel's integrated firewall uses UFW. Inspect existing rules before adding or removing any:

**VPS — root:**

```bash
ufw status numbered
```

For a fresh VPS without existing firewall rules, this is a starting configuration for direct CloudPanel access:

```bash
apt update
apt install -y ufw
ufw default deny incoming
ufw default allow outgoing
ufw allow 22/tcp
ufw allow 80/tcp
ufw allow 443/tcp
ufw allow from YOUR_PUBLIC_IP to any port 8443 proto tcp
ufw enable
ufw status numbered
```

Replace `YOUR_PUBLIC_IP`, and allow a custom SSH port before enabling UFW. This example leaves SSH open to all addresses; restrict it to trusted IPs when practical.

For an existing CloudPanel installation, add the trusted-IP allowance before removing a broad 8443 allowance. Check numbered rules carefully: adding a restricted rule does not remove an existing allow-from-anywhere rule. Delete only the reviewed rule, using `ufw delete RULE_NUMBER`, and recheck numbering after each deletion.

CloudPanel may change local UFW rules during installation. Review them afterward. A provider firewall can preserve your restrictions independently of local rule changes.

## 4. If you prefer an SSH tunnel

Start and test the [SSH tunnel](03-cloudpanel-ssh-tunnel.md) before blocking direct CloudPanel access. Then remove public 8443 allowances from the provider firewall and UFW, leaving SSH, HTTP, and HTTPS available.

Verify the tunnel still opens CloudPanel while direct browser access to `https://SERVER_IP:8443` is blocked. Review any earlier broad rules if the port remains publicly accessible.

## Check before finishing

SSH and the public website still work. CloudPanel is reachable only through your chosen restricted method, and database/internal service ports remain private.

References: [CloudPanel firewall](https://www.cloudpanel.io/docs/v2/admin-area/security/#firewall), [CloudPanel security best practices](https://www.cloudpanel.io/docs/v2/guides/best-practices/security/).

**Next best practice:** [03 — CloudPanel Access Through an SSH Tunnel](03-cloudpanel-ssh-tunnel.md)

**Back to:** [Laravel Deployment Guide](../../README.md#best-practices)
