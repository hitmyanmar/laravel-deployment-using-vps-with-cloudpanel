# 01 — Introduction

By the end of this guide, your existing Laravel application will run on an Ubuntu Linux VPS with a domain.

## What you will run

A **VPS** is a Linux server you rent. **CloudPanel** gives you a web interface to manage its websites, databases, PHP versions, and SSL certificates.

```text
Visitor → Domain → VPS
                    |
                  Nginx (web server)
                    |
                  PHP-FPM (runs PHP)
                    |
                  Laravel → MySQL
```

You will use CloudPanel for server settings and SSH for application commands such as `git pull` and `php artisan migrate`.

Blade applications, REST APIs, and Vue/React with Inertia can use this setup. Vite compiles frontend assets into static files.

## What you need

- A Laravel application that works locally and is stored on GitHub.
- A domain with access to its DNS settings.
- A fresh Ubuntu VPS with root or sudo access and a recovery console.
- A terminal: **Git Bash on Windows**, Terminal on macOS/Linux.

Chapter 02 helps you choose the domain and VPS. A domain and VPS can come from different companies.

## How to follow commands

Every command group identifies its environment:

| Label               | Meaning                                            |
| ------------------- | -------------------------------------------------- |
| **Local computer**  | Run in your own terminal                           |
| **VPS — root**      | Run on the server as an administrator              |
| **VPS — site user** | Run on the server as CloudPanel's application user |

Run commands in order, check their output, and stop if a step fails. A code block may contain configuration to paste into a file rather than commands; the surrounding instruction tells you which.

Replace these example values before running commands:

| Placeholder   | Your value                                        |
| ------------- | ------------------------------------------------- |
| `SERVER_IP`   | VPS public IPv4 address                           |
| `SITE_USER`   | Linux username created for the site in CloudPanel |
| `example.com` | Your application domain and site directory        |
| `OWNER/REPO`  | GitHub repository owner and name                  |
| `example_db`  | Your application's database name                  |
| `main`        | Your production Git branch                        |

`~` means the current user's home directory. As the site user, `~/htdocs/example.com` usually means `/home/SITE_USER/htdocs/example.com`.

Use the site user for Git, Composer, npm, and Artisan. Use root for installing software and managing system services. Keep production `.env` files and private SSH keys out of Git.

## Your route through the guide

1. Connect to the VPS with its password and install CloudPanel.
2. Connect the domain and clone your application.
3. Configure Laravel and enable HTTPS.
4. Learn updates, backups, and recovery.
5. Add [optional services](../README.md#optional-advanced-topics) when needed.

The core guide opens CloudPanel at `https://SERVER_IP:8443`. For SSH keys, firewall details, and private access through a tunnel, see the separate [Best Practices](../README.md#best-practices) section.

**Ready to continue:** You have a working application and know which terminal each command belongs in.

**Next:** [02 — Domain & VPS](02-domain-and-vps.md)
