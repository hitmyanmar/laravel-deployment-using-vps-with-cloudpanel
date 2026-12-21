# 10 — Backups & Recovery

Protect your application's data and confirm that you can restore it.

**Before you start:** Have access to CloudPanel, the site user, and backup storage outside the VPS.

## 1. Decide what to protect

| Data | What to save |
| --- | --- |
| Database | Users, orders, and other application records |
| Uploads | All local upload directories or external object storage |
| Environment | Production `.env`, including the original `APP_KEY` |
| Code | Git repository and the deployed commit |

GitHub protects your committed code. Database records, uploads, and production secrets need separate backups.

CloudPanel's default automatic database backups run nightly at **3:15 AM server time**, with **7 days** of retention. Check that they exist and are recent.

**VPS — site user:**

```bash
ls -lh ~/backups
```

See [CloudPanel database backups](https://www.cloudpanel.io/docs/v2/frontend-area/databases/) for details. Adjust your backup frequency and retention to the amount of data you can afford to lose.

## 2. Create a manual backup

Before a major update, export the database as the **site user**:

```bash
mkdir -p ~/backups/manual
chmod 700 ~/backups/manual
cd ~/backups/manual
clpctl db:export --databaseName=example_db --file=example_db-backup.sql.gz
ls -lh example_db-backup.sql.gz
```

Replace the database name. The `.sql.gz` extension requests compression. Use a unique filename, such as one containing the date, to preserve earlier copies.

If your application stores public uploads locally:

```bash
tar -czf ~/backups/manual/uploads-backup.tar.gz \
-C ~/htdocs/example.com storage/app/public
ls -lh ~/backups/manual/uploads-backup.tar.gz
```

Include other upload directories your application uses. S3 or other object storage needs its own backup/recovery policy.

> Database dumps and `.env` contain sensitive information. Keep them outside the website's `public` directory and out of Git. Protect access and keep a secure copy of the production environment configuration.

## 3. Keep copies outside the VPS

In CloudPanel:

1. Open **Admin Area → Backups**.
2. Select a remote destination, such as S3-compatible storage or SFTP.
3. Enter restricted storage credentials and save.
4. Configure an appropriate backup schedule and retention.
5. Create a test backup and confirm it appears in remote storage.

CloudPanel's remote backups include site home directories with exclusions. Verify that your actual uploads, environment configuration, and a **recent database dump** are included. The live MySQL files alone are insufficient for this plan.

Protect remote credentials and encrypt sensitive backups as appropriate. See [CloudPanel remote backups](https://www.cloudpanel.io/docs/v2/admin-area/backups/) for supported destinations and exclusions.

## 4. Test database recovery

Create a **separate, empty test database**, such as `example_restore_db`, in CloudPanel.

**VPS — site user:**

```bash
cd ~/backups/manual
clpctl db:import --databaseName=example_restore_db --file=example_db-backup.sql.gz
```

Inspect the restored tables and expected records through CloudPanel or your database tools.

> An import can overwrite existing data. Check the destination database name before running it. For real production recovery, stop application writes, preserve the current state, and identify the correct backup before restoring.

## 5. Test upload recovery

Inspect the archive and extract it into a separate test directory:

```bash
tar -tzf ~/backups/manual/uploads-backup.tar.gz
mkdir -p ~/restore-test
tar -xzf ~/backups/manual/uploads-backup.tar.gz -C ~/restore-test
ls -la ~/restore-test/storage/app/public
```

For actual recovery, restore the required files to their application directories, then check ownership and permissions. Inspect archives before extracting them into a live site.

## Check before finishing

You have recent backups outside the VPS, a secure copy of `.env`, and successful test restores for the database and uploads. Recheck backup jobs and repeat recovery tests periodically.

Keep Ubuntu, CloudPanel, PHP, and your application dependencies maintained. Your core deployment setup is complete; add [advanced services](../README.md#optional-advanced-topics) as needed.

**Back to:** [Laravel Deployment Guide](../README.md)
