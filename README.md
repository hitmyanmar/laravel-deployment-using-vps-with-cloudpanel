# Laravel Deployment Guide
**Using VPS with Cloudpanel**

Deploy an existing **Laravel application to an Ubuntu VPS using CloudPanel**, from your first SSH connection to a live HTTPS website.

This guide is for Laravel developers who are new to VPS deployment. You need basic Git and terminal knowledge; server administration experience is optional.

## Before you start

Have a working Laravel application on GitHub, a domain name, and a fresh Ubuntu VPS with administrator access. Chapter 02 helps you choose a domain and server.

Use **Git Bash on Windows**, or Terminal on macOS/Linux. Commands use Bash syntax and are labeled by where they run:

| Label | Where to run commands |
| --- | --- |
| **Local computer** | Your own computer |
| **VPS — root** | SSH session with administrator privileges |
| **VPS — site user** | CloudPanel's dedicated Linux user for your application |

Replace `SERVER_IP`, `SITE_USER`, and `example.com` with your own values throughout the guide.

## Core guide

Follow these nine chapters in order for your first deployment. The main path uses password-based SSH login and opens CloudPanel at `https://SERVER_IP:8443`.

| # | Chapter | Goal |
| --- | --- | --- |
| 01 | [Introduction](docs/01-introduction.md) | Understand the setup and command conventions |
| 02 | [Domain & VPS](docs/02-domain-and-vps.md) | Choose your domain and server |
| 03 | [CloudPanel Installation](docs/03-cloudpanel-installation.md) | Connect to the VPS, install CloudPanel, and create your administrator |
| 04 | [Domain & DNS](docs/04-domain-dns.md) | Point your domain to the VPS |
| 05 | [Deploy Laravel](docs/05-deploy-laravel.md) | Create a site and clone your GitHub repository |
| 06 | [Production Setup](docs/06-production-setup.md) | Configure Laravel, database, and frontend assets |
| 07 | [SSL & Security](docs/07-ssl-security.md) | Enable HTTPS and test your live site |
| 08 | [Updating Production](docs/08-updating-production.md) | Deploy new changes safely |
| 09 | [Backups & Recovery](docs/09-backups.md) | Protect and restore application data |

**Start here:** [01 — Introduction](docs/01-introduction.md)

## Best practices

These separate chapters explain recommended access protections. SSH keys and tunneling are optional for the core guide. Chapter 03 keeps the initial administrator setup precaution beside the installation steps.

| # | Chapter | Goal |
| --- | --- | --- |
| 01 | [SSH Key Authentication](docs/best-practices/01-ssh-keys.md) | Set up key-based VPS login |
| 02 | [Firewall Configuration](docs/best-practices/02-firewall.md) | Restrict incoming traffic and CloudPanel access |
| 03 | [CloudPanel Access Through an SSH Tunnel](docs/best-practices/03-cloudpanel-ssh-tunnel.md) | Use CloudPanel with its management port closed publicly |

## Optional advanced topics

Once the site works, add the services your application needs. Reverb and Redis queues use the Supervisor setup in the queue chapter.

| Topic | Goal |
| --- | --- |
| [Queue Workers & Scheduler](docs/advanced/01-queue-and-scheduler.md) | Process background jobs and scheduled tasks |
| [Laravel Reverb](docs/advanced/02-laravel-reverb.md) | Run real-time WebSockets |
| [Redis](docs/advanced/03-redis.md) | Use Redis for cache, sessions, or queues |
| [GitHub Actions](docs/advanced/04-ci-cd.md) | Automate your deployment commands |

## How the setup works

```text
Your computer → GitHub → Ubuntu VPS + CloudPanel
                               ↑
                        Domain DNS records
                               |
                    Nginx → PHP-FPM → Laravel
                                        |
                                      MySQL
```

CloudPanel manages websites, PHP, Nginx, databases, and Let's Encrypt certificates. You use SSH for Git, Composer, Artisan, and npm commands.

The guide covers Blade, APIs, and Vue/React with Inertia. Frontend assets are built with Vite when needed. Inertia server-side rendering (SSR) requires an additional Node.js service beyond this guide's basic setup.

Updates happen directly in the live application directory, so brief downtime is possible. Applications that need zero downtime require a release-based deployment approach.

## Quick references

- [Cheatsheet](CHEATSHEET.md) — everyday commands.
- [Troubleshooting](TROUBLESHOOTING.md) — common errors and what to check.
- [Laravel documentation](https://laravel.com/docs) and [CloudPanel documentation](https://www.cloudpanel.io/docs/v2/) — version-specific details.

Use strong, unique passwords, keep production secrets out of Git, and maintain backups outside your VPS. Each chapter includes the precautions relevant to its steps; Best Practices covers additional access controls. Verify commands against your environment before using them on production.

## Contributing and license

Issues and pull requests are welcome. Keep explanations practical and beginner-friendly.

Available under the [MIT License](LICENSE). Copyright © 2026 HiT Myanmar.

Made with ❤️ by [HiT Myanmar](https://hitmyanmar.com)
