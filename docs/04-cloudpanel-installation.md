# 04 — CloudPanel Installation

Install CloudPanel and create your administrator account through a private SSH tunnel.

**Before you start:** Complete [Chapter 03](03-vps-initial-setup.md). Use a fresh Ubuntu 26.04 LTS VPS with at least 2 GB RAM, and keep port 8443 blocked from public access.

## 1. Update the server

**Local computer:** Connect to the VPS:

```bash
ssh -i ~/.ssh/laravel_vps root@SERVER_IP
```

**VPS — root:** Update packages and install prerequisites:

```bash
apt update && apt -y upgrade && apt -y install curl wget sudo
```

If updates require a reboot, reboot and reconnect before continuing.

## 2. Install CloudPanel

**VPS — root:** This example installs CloudPanel with **MySQL 8.4**:

```bash
curl -fsS https://installer.cloudpanel.io/ce/v2/install.sh -o install.sh && \
echo "8146dbe0a488e7088b04071b0c34d59aa0ab1fe9dcec382d395fd155c9e6c476 install.sh" | \
sha256sum -c && sudo DB_ENGINE=MYSQL_8.4 bash install.sh
```

Check the [official installer instructions](https://www.cloudpanel.io/docs/v2/getting-started/other/) for the current command and SHA-256 checksum before running it. The checksum checks the downloaded script; stop if verification fails.

After installation, recheck your provider's firewall. If you use UFW, also run:

```bash
ufw status verbose
```

CloudPanel may change local firewall rules. Make sure **8443 is still blocked from untrusted public networks**.

## 3. Open a private SSH tunnel

An SSH tunnel forwards a port on your computer to CloudPanel on the VPS using your authenticated SSH connection.

**Local computer** — open a separate terminal:

```bash
ssh -i ~/.ssh/laravel_vps -N -L 8443:127.0.0.1:8443 root@SERVER_IP
```

Keep this terminal open. No terminal output is normal. Open your browser at:

```text
https://localhost:8443
```

A self-signed certificate warning is expected for the initial CloudPanel page. Proceed only after confirming your SSH connection is to the intended VPS.

> The tunnel provides access from your computer. The firewall must still block public access to port 8443.

If you use a server password instead of a key, omit `-i ~/.ssh/laravel_vps` from the SSH commands.

## 4. Create the administrator

1. Create the first administrator account with a strong, unique password.
2. Log in and enable **two-factor authentication (2FA)**.
3. Keep the management port private after setup.

When finished, close the tunnel with `Ctrl + C`. Run the same tunnel command whenever you need CloudPanel again.

## Check before continuing

CloudPanel opens at `https://localhost:8443`, your administrator account has 2FA, and port 8443 remains private.

**Need help?** [Cannot access CloudPanel](../TROUBLESHOOTING.md#16-cannot-access-cloudpanel)

**Next:** [05 — Domain & DNS](05-domain-dns.md)
