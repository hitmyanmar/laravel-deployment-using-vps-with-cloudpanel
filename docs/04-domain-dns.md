# 04 — Domain & DNS

Point your domain to the VPS so visitors can reach your application by name.

**Before you start:** Have your VPS public IPv4 address and access to your domain's DNS settings.

## 1. Open the correct DNS settings

Edit records at the provider managing your domain's **authoritative nameservers**. This may be your registrar or a separate service such as Cloudflare.

Typical locations:

- Spaceship: **Domain Management → DNS**.
- Namecheap: **Domain List → Manage → Advanced DNS**.
- Cloudflare: **Your domain → DNS → Records**.

## 2. Add your website records

For an application at `example.com`, add:

| Type | Name | Value | TTL |
| --- | --- | --- | --- |
| A | @ | SERVER_IP | Auto/default |
| CNAME | www | example.com | Auto/default |

An **A record** points a name to an IPv4 address. `@` means the root domain; some providers use a blank field. A **CNAME** makes `www` follow the main domain. The `www` record is optional.

DNS directs traffic to the server. Redirecting `www` to the main domain requires website configuration separately.

> Replace conflicting website records, including outdated A or AAAA records. Keep unrelated MX and TXT records used for email or domain verification.

<details>
<summary>Optional: Deploy on a subdomain</summary>

For `app.example.com`, create this record instead:

| Type | Name | Value |
| --- | --- | --- |
| A | app | SERVER_IP |

Use `app.example.com` when creating the CloudPanel site and following later chapters. The main domain can keep pointing elsewhere.

</details>

<details>
<summary>Optional: Use Cloudflare DNS</summary>

Start with **DNS Only** (gray cloud). This sends traffic directly to your VPS and simplifies initial verification.

After installing your origin SSL certificate in Chapter 07, you can enable **Proxied** (orange cloud) and select **Full (strict)** SSL/TLS mode.

If your domain was purchased elsewhere, using Cloudflare DNS requires switching to the nameservers Cloudflare provides. See [Cloudflare DNS documentation](https://developers.cloudflare.com/dns/).

</details>

## 3. Verify the records

**Local computer:** Replace the example domain:

```bash
nslookup example.com
```

With DNS Only, the result should include your VPS IP. If you added `www`, check it too:

```bash
nslookup www.example.com
```

To see which nameservers manage the domain:

```bash
nslookup -type=NS example.com
```

DNS changes can take time because of caching. If the IP is wrong, check the authoritative provider, record values, and conflicting records, then allow caches to refresh. Cloudflare Proxied records normally return Cloudflare IPs.

## Check before continuing

Your application domain resolves to the intended server. The website may still be unavailable until Laravel is deployed.

**Next:** [05 — Deploy Laravel](05-deploy-laravel.md)
