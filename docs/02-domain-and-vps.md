# 02 — Domain & VPS

Choose a domain name and a fresh Ubuntu server for your Laravel application.

## 1. Register a domain

A **registrar** sells and renews your domain. A **DNS provider** manages the records that point it to your server. They may be the same company.

Examples include [Spaceship](https://www.spaceship.com/), [Namecheap](https://www.namecheap.com/), and [Cloudflare Registrar](https://www.cloudflare.com/products/registrar/).

Before buying, check the renewal price, DNS management, and account security. Then:

1. Register the domain in an account you control.
2. Enable two-factor authentication (2FA).
3. Enable automatic renewal or set a reminder.
4. Find its DNS settings; you will edit them in Chapter 04.

Cloudflare Registrar requires Cloudflare's nameservers. Buying a domain elsewhere still lets you choose Cloudflare as your DNS provider.

## 2. Choose a VPS

[Hostinger VPS](https://www.hostinger.com/vps-hosting) and [DigitalOcean Droplets](https://www.digitalocean.com/products/droplets) are examples. Choose a provider offering a clean Ubuntu image, root or sudo access, a public IPv4 address, and a recovery console.

For a small Laravel application with its database on the same VPS:

| Resource | Practical starting point |
| --- | --- |
| OS | Ubuntu 26.04 LTS |
| Memory | 4 GB RAM |
| CPU | 2 shared vCPUs |
| Storage | 40–60 GB SSD |
| Network | Public IPv4 address |

These are planning suggestions. CloudPanel's minimum is 1 CPU core, 2 GB RAM, and 10 GB disk; check its [current requirements](https://www.cloudpanel.io/docs/v2/requirements/) before provisioning. Queues, Redis, and Reverb need additional capacity as usage grows.

Compare the total price, including renewal rates, IPv4, bandwidth, and backups. Choose a datacenter near your users. An **unmanaged VPS** means you handle server maintenance yourself.

## 3. Create the server

1. Select a fresh **Ubuntu 26.04 LTS** image.
2. Configure your SSH public key if you already have one, or follow the provider's initial password instructions.
3. Save the public IP and login username securely.
4. Confirm you can open the provider's recovery/web console.
5. Enable 2FA on your hosting account.

> Reinstalling an existing VPS can erase its data. Use a new server or back up existing data first.

## Check before continuing

You have a domain with DNS access, a VPS public IP, initial login details, and a recovery console.

**Next:** [03 — CloudPanel Installation](03-cloudpanel-installation.md)
