# 09 — Backups & Recovery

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

These defaults apply to local database dumps. Remote backups are configured separately in Step 3.

<details>
<summary>Optional: Change the automatic database backup schedule or retention</summary>

**VPS — root:** Open CloudPanel's system Cron file:

```bash
nano /etc/cron.d/clp
```

Find the existing `clpctl db:backup` entry. Its first five fields control the schedule; `15 3 * * *` means daily at 3:15 AM. Change `--retentionPeriod=7` to the number of days you need.

Preserve the entry's user and remaining options, and edit the existing job rather than adding a duplicate. Save the file, then verify a new dump appears after the next scheduled run. Times follow the server's timezone.

See [CloudPanel's database backup configuration](https://www.cloudpanel.io/docs/v2/frontend-area/databases/#database-backups) for details.

</details>

## 2. Create a manual backup

Before a major update, export the database as the **site user**. CloudPanel directs users to its CLI export/import commands rather than phpMyAdmin for these operations; see its [database guidance](https://www.cloudpanel.io/docs/v2/frontend-area/databases/#phpmyadmin).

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
2. Select a remote destination, such as S3-compatible storage or SFTP, and continue.
3. Enter restricted storage credentials and save.
4. Click **Create Backup** and confirm the backup appears in remote storage.

By default, CloudPanel backs up all sites, including their Vhost configurations and home directories. It excludes `.ssh`, `logs`, and `tmp`. Review the **Excludes** field for additional exclusions.

Verify that your uploads, `.env`, and a **recent database dump** are included. Choose a backup time after the database dump completes, and check the server's timezone. A remote copy cannot capture database changes made after that dump.

Check recurring remote backups and the retention policy for your remote storage separately; the local database's seven-day default does not establish remote retention. Protect remote credentials and encrypt sensitive backups as appropriate.

See [CloudPanel remote backups](https://www.cloudpanel.io/docs/v2/admin-area/backups/) for provider-specific setup and exclusions.

## 4. Test database recovery

Create a **separate, empty test database**, such as `example_restore_db`, in CloudPanel. This example tests the manual dump from Step 2:

**VPS — site user:**

```bash
cd ~/backups/manual
clpctl db:import --databaseName=example_restore_db --file=example_db-backup.sql.gz
```

Inspect the restored tables and expected records through CloudPanel or your database tools.

> An import can overwrite existing data. Check the destination database name before running it. For real production recovery, stop application writes, preserve the current state, and identify the correct backup before restoring.

## 5. Test upload recovery

This example tests the manual uploads archive from Step 2. Inspect it and extract into a separate test directory:

```bash
tar -tzf ~/backups/manual/uploads-backup.tar.gz
mkdir -p ~/restore-test
tar -xzf ~/backups/manual/uploads-backup.tar.gz -C ~/restore-test
ls -la ~/restore-test/storage/app/public
```

For actual recovery, restore the required files to their application directories, then check ownership and permissions. Inspect archives before extracting them into a live site.

## 6. Restore a CloudPanel remote backup

Download your site's `backup.tar` from the remote storage provider, choosing the correct backup date.

- **Under 2 GB:** CloudPanel recommends uploading it to the site's `tmp` directory through **File Manager**, then using the file's right-click menu to extract it.
- **Larger archives:** Upload it to `~/tmp/backup.tar` using SFTP, then extract through SSH as the **site user**.

For the SSH method, inspect and extract into a separate test directory:

```bash
tar -tf ~/tmp/backup.tar
mkdir -p ~/restore-test/cloudpanel
chmod 700 ~/restore-test/cloudpanel
tar -xf ~/tmp/backup.tar -C ~/restore-test/cloudpanel
ls -la ~/restore-test/cloudpanel
```

Inspect the extracted paths and copy only the files you need to their application locations. Preserve the current files before replacing them and verify ownership and permissions afterward.

Extracting the archive does not import its database dumps. Locate the required `.sql.gz` dump, check its timestamp, and use the `clpctl db:import` procedure in Step 4 with that file's path. Test in a separate database first. If restoring `.env`, preserve the original production `APP_KEY`.

See [CloudPanel's file recovery instructions](https://www.cloudpanel.io/docs/v2/admin-area/backups/#restoring-files).

## Check before finishing

You have recent backups outside the VPS, a secure copy of `.env`, and successful test restores for the database and uploads. If using remote backups, also test downloading and extracting `backup.tar` and recovering its database dump. Recheck backup jobs and repeat recovery tests periodically.

Keep Ubuntu, CloudPanel, PHP, and your application dependencies maintained. Your core deployment setup is complete; add [advanced services](../README.md#optional-advanced-topics) as needed.

**Back to:** [Laravel Deployment Guide](../README.md)
