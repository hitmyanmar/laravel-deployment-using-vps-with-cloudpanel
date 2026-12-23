# 07 — SSL & Production Security

Install a trusted HTTPS certificate and test your live application.

**Before you start:** Laravel is configured, your domain points to the VPS, and public ports **80** and **443** are allowed. Open CloudPanel at `https://SERVER_IP:8443`, or through your optional SSH tunnel.

## 1. Install a Let's Encrypt certificate

1. Open **Sites → Your Website → Manage → SSL/TLS**.
2. Choose **Actions → New Let's Encrypt Certificate**.
3. Enter `example.com` and, if configured, `www.example.com`.
4. Choose **Create and Install**.

This replaces the site's default self-signed certificate. Every listed domain must resolve correctly, and port 80 must be reachable for HTTP validation.

If issuance fails, check [DNS and HTTPS troubleshooting](../TROUBLESHOOTING.md#9-ssl-or-https-problems). See [CloudPanel's SSL instructions](https://www.cloudpanel.io/docs/v2/frontend-area/tls/) for current interface details.

## 2. Check HTTPS and redirection

Open `https://example.com` in your browser. It should show a trusted connection without a certificate warning.

**Local computer:**

```bash
curl -I http://example.com
curl -I https://example.com
```

HTTP should redirect to HTTPS, usually with a `301` or `308` response. HTTPS should connect with a valid certificate. Your application's response may be a page or an intentional redirect, such as a login page.

CloudPanel's PHP template normally supplies the HTTPS redirect. If missing, review the site's **Vhost** configuration.

<details>
<summary>Optional: Enable the Cloudflare proxy</summary>

Start certificate setup with **DNS Only** to simplify verification. After the origin certificate works, enable **Proxied** on the relevant DNS records if desired.

In Cloudflare, open **SSL/TLS → Overview** and select **Full (strict)**. This validates the VPS certificate and encrypts both connections: visitor to Cloudflare, and Cloudflare to your VPS.

Avoid Flexible mode, which can cause redirect loops and leaves the origin connection unencrypted. See [Cloudflare Full (strict)](https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/full-strict/).

</details>

## 3. Confirm production settings

**VPS — site user**, inside your application directory: Review `.env` and confirm:

```dotenv
APP_ENV=production
APP_DEBUG=false
APP_URL=https://example.com
```

If you changed values, rebuild the caches:

```bash
php artisan optimize
```

In CloudPanel, verify the site's document root still points to:

```text
/home/SITE_USER/htdocs/example.com/public
```

Keep private application files outside the public web root. See [Firewall Configuration](best-practices/02-firewall.md) for restricting CloudPanel access, and [Chapter 06](06-production-setup.md#6-configure-storage-and-optimize) if storage permissions need fixing.

## 4. Test the live site

In the browser, test the homepage, login, database operations, and file uploads your application supports. Check that CSS and JavaScript load; Developer Tools → Network can show failed requests.

For errors, read the Laravel log as the **site user**:

```bash
tail -n 50 storage/logs/laravel.log
```

Your logging setup may use another filename. If Laravel cannot write logs, inspect PHP-FPM and Nginx errors in **CloudPanel → Your Site → Logs**. Keep debug mode disabled publicly.

## Check before continuing

HTTPS works without warnings, HTTP redirects to HTTPS, the document root ends in `/public`, and your application's main features work.

**Next:** [08 — Updating Production](08-updating-production.md)
