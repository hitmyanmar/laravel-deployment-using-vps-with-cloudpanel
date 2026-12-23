# 03 — CloudPanel Installation

Connect to your VPS, install CloudPanel, and create your administrator account.

**Before you start:** Use a fresh Ubuntu 26.04 LTS VPS with at least 2 GB RAM and root or sudo access, as selected in [Chapter 02](02-domain-and-vps.md). Have your server IP, login details, and provider's recovery console available.

## 1. Connect to the VPS

**Local computer** — Git Bash on Windows, or Terminal on macOS/Linux:

```bash
ssh root@SERVER_IP
```

Replace `SERVER_IP` with your VPS public IP address. Enter the password supplied by your provider; characters will not appear while you type.

On the first connection, a server identity prompt is normal. Checking its fingerprint through your provider's console is recommended before accepting.

Use the provider's username if it differs from `root`. For a sudo account, run `sudo -i` after login to open a root shell. If your provider configured key-only access, use its private-key login instructions or the command in [SSH Key Authentication](best-practices/01-ssh-keys.md#3-test-key-access).

The remaining server commands in this chapter run as **VPS — root**. Run each command block in order and stop if a step fails.

## 2. Update the server

```bash
apt update && apt -y upgrade && apt -y install curl wget sudo
```

If updates require a reboot, reboot and reconnect before continuing.

## 3. Install CloudPanel

> Have your browser ready to create the first administrator immediately after installation. If your provider offers a firewall, restrict port **8443** to your IP before installing. See [Firewall Configuration](best-practices/02-firewall.md) for details.

This example installs CloudPanel with **MySQL 8.4**:

```bash
curl -sS https://installer.cloudpanel.io/ce/v2/install.sh -o install.sh; \
echo "8146dbe0a488e7088b04071b0c34d59aa0ab1fe9dcec382d395fd155c9e6c476 install.sh" | \
sha256sum -c && sudo DB_ENGINE=MYSQL_8.4 bash install.sh
```

Check the [official installation instructions](https://www.cloudpanel.io/docs/v2/getting-started/other/) for the current command and checksum before running it. The checksum verifies the downloaded script; stop if verification fails.

## 4. Open CloudPanel

When installation finishes, immediately open this address in your computer's browser:

```text
https://SERVER_IP:8443
```

CloudPanel initially uses a self-signed certificate, so a browser privacy warning is expected. Confirm the address is your intended VPS, then choose **Advanced → Proceed** (wording varies by browser).

If the page does not open, check that port 8443 is allowed from your IP in the server/provider firewall. See [Cannot access CloudPanel](../TROUBLESHOOTING.md#16-cannot-access-cloudpanel).

## 5. Create the administrator

Create the first administrator account with a strong, unique password, then log in. Do this promptly: CloudPanel's [official access instructions](https://www.cloudpanel.io/docs/v2/getting-started/other/#access-cloudpanel) warn that an exposed setup page could let someone else create the first account.

## 6. Enable two-factor authentication

Enable **two-factor authentication (2FA)** in your CloudPanel account settings and complete its setup.

For later visits, open `https://SERVER_IP:8443` and log in. For additional access protection, see [Firewall Configuration](best-practices/02-firewall.md) and the optional [SSH Tunnel](best-practices/03-cloudpanel-ssh-tunnel.md).

## Check before continuing

CloudPanel opens at your server's IP on port 8443, your administrator account is created, and 2FA is enabled. SSH access still works.

**Next:** [04 — Domain & DNS](04-domain-dns.md)
