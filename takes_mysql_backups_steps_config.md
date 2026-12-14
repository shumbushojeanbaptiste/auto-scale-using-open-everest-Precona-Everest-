# MySQL Backups with Percona XtraBackup

Production runbook for Ubuntu. Examples use MySQL 8.4 and Percona XtraBackup
8.4; check compatibility with your exact MySQL distribution and version before
installing. The safest starting point is scheduled full backups, independent
off-site copies, and regular restore tests.

## 1. Check compatibility and capacity

Connect to the VPS and inspect MySQL, its service, and free disk space:

```bash
sudo mysql -NBe "SELECT VERSION(), @@version_comment, @@datadir, @@socket;"
sudo systemctl status mysql
df -h
```

Some systems name the service `mysqld`. Check the
[XtraBackup compatibility matrix](https://docs.percona.com/percona-xtrabackup/8.4/server-backup-version-comparison.html)
and install only a compatible release. Do not force an unsupported version.
Ensure the backup disk has enough space for a full backup plus retained
copies. Prefer a separate disk from MySQL's data disk.

## 2. Install XtraBackup (MySQL 8.4 example)

Use Percona's official package repository and select the repository matching
your supported XtraBackup release:

```bash
sudo apt update
sudo apt install -y curl gnupg2 lsb-release
curl -O https://repo.percona.com/apt/percona-release_latest.generic_all.deb
sudo dpkg -i percona-release_latest.generic_all.deb
sudo percona-release enable pxb-84-lts
sudo apt update
sudo apt install -y percona-xtrabackup-84
xtrabackup --version
```

Do not install XtraBackup 8.4 on a MySQL 9.x server unless the compatibility
matrix explicitly supports that combination.

## 3. Create a backup account and protect credentials

Create a dedicated account. Confirm the grants required for your MySQL
version and enabled features in Percona's
[privileges documentation](https://docs.percona.com/percona-xtrabackup/8.4/privileges.html).
Example for MySQL 8.4:

```sql
CREATE USER 'xtrabackup'@'localhost'
  IDENTIFIED BY 'REPLACE_WITH_A_UNIQUE_STRONG_PASSWORD';

GRANT BACKUP_ADMIN, PROCESS, RELOAD, LOCK TABLES, REPLICATION CLIENT
  ON *.* TO 'xtrabackup'@'localhost';

GRANT SELECT ON performance_schema.log_status
  TO 'xtrabackup'@'localhost';
GRANT SELECT ON performance_schema.keyring_component_status
  TO 'xtrabackup'@'localhost';
GRANT SELECT ON performance_schema.replication_group_members
  TO 'xtrabackup'@'localhost';
```

Store credentials in a root-only MySQL client file instead of the backup
script:

```bash
sudo nano /root/.my.cnf
```

```ini
[client]
user=xtrabackup
password=REPLACE_WITH_THE_SAME_PASSWORD
socket=/var/run/mysqld/mysqld.sock
```

Get the correct socket using `sudo mysql -NBe "SELECT @@socket;"`, then lock
down and test the file:

```bash
sudo chown root:root /root/.my.cnf
sudo chmod 600 /root/.my.cnf
sudo mysql --defaults-extra-file=/root/.my.cnf -e "SELECT VERSION();"
```

Never commit the credentials or place them in a public directory.

## 4. Create backup directories

Use a separate mounted backup disk for local backup files when possible:

```bash
sudo install -d -o root -g root -m 700 \
  /var/backups/mysql/full \
  /var/backups/mysql/logs
df -h /var/backups/mysql
```

Backups stored only on the database VPS do not protect against VPS or disk
loss. Copy completed backups to a separate, access-controlled failure
domain, such as S3-compatible object storage.

## 5. Create and run a full-backup script

The script below creates timestamped **unprepared** full backups. Keep them
unprepared as the source for optional incremental backups. Prepare a
separate copy when restoring.

```bash
sudo nano /usr/local/sbin/mysql-full-backup.sh
```

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

ROOT=/var/backups/mysql
TARGET="$ROOT/full/$(date +%Y%m%d_%H%M%S)"
LOG="$ROOT/logs/full-backup.log"

exec >>"$LOG" 2>&1
exec 9>/run/lock/mysql-full-backup.lock
flock -n 9 || { echo "Backup already running: $(date)"; exit 1; }

echo "Backup started: $(date); target: $TARGET"
mkdir -m 700 "$TARGET"

xtrabackup \
  --defaults-extra-file=/root/.my.cnf \
  --backup \
  --target-dir="$TARGET" \
  --parallel=2

test -s "$TARGET/xtrabackup_checkpoints"
echo "Backup completed: $(date); target: $TARGET"
```

Make it executable and test it manually:

```bash
sudo chmod 700 /usr/local/sbin/mysql-full-backup.sh
sudo /usr/local/sbin/mysql-full-backup.sh
sudo tail -50 /var/backups/mysql/logs/full-backup.log
sudo ls -lah /var/backups/mysql/full
```

Confirm the log reports success and the target contains
`xtrabackup_checkpoints` before scheduling or relying on it.

## 6. Schedule daily backups

Schedule a single run at 02:00 server-local time:

```bash
sudo crontab -e
```

Add:

```cron
0 2 * * * /usr/local/sbin/mysql-full-backup.sh
```

Check the server time with `timedatectl` and cron logs with:

```bash
sudo journalctl -u cron --since today --no-pager
```

Alert on failed or missing backups; a cron entry alone does not provide
monitoring.

## 7. Copy backups off-site and define retention

Use your storage provider's supported tool to copy completed backup
directories to a separate failure domain. Use a dedicated least-privilege
credential, encryption in transit and at rest, and versioning or object lock
where appropriate. Do not put storage credentials in this script.

Start with a retention target such as 7–14 daily recovery points, adjusted
for storage capacity and recovery objectives. Before deleting any local or
remote backup, verify that:

- The backup completed successfully.
- An off-site copy exists and is readable.
- A tested recovery point remains available.
- Any incremental chain that depends on the backup is retained together.

Keep cleanup manual until off-site copying, monitoring, and restore tests
are reliable.

## 8. Optional: use incremental backups

Incrementals reduce backup volume but add restore steps. Keep the full
backup and every incremental in the chain. These commands use the current
XtraBackup 8.4 option names (8.4.0-8 and later). For a full plus two
increments:

```bash
FULL=/var/backups/mysql/full/REPLACE_WITH_FULL_BACKUP
INC1=/var/backups/mysql/incremental/inc1
INC2=/var/backups/mysql/incremental/inc2

sudo install -d -m 700 "$INC1" "$INC2"

sudo xtrabackup --defaults-extra-file=/root/.my.cnf \
  --backup --target-dir="$INC1" --backup-incremental-base="$FULL"

sudo xtrabackup --defaults-extra-file=/root/.my.cnf \
  --backup --target-dir="$INC2" --backup-incremental-base="$INC1"
```

The chain is `FULL → INC1 → INC2`. For differential-style backups, create
each incremental against the original full backup
(`--backup-incremental-base="$FULL"`).
Do not prepare or modify the only copy of a backup that will serve as an
incremental base.

To prepare a full plus incremental chain for restore, work on a separate
copy of the full backup:

```bash
WORK=/var/backups/mysql/restore-work-$(date +%Y%m%d_%H%M%S)
sudo cp -a "$FULL" "$WORK"

sudo xtrabackup --prepare --apply-log-only --target-dir="$WORK"
sudo xtrabackup --prepare --apply-log-only \
  --target-dir="$WORK" --prepare-incremental-from-dir="$INC1"
sudo xtrabackup --prepare \
  --target-dir="$WORK" --prepare-incremental-from-dir="$INC2"
```

For a full plus one differential backup, prepare the full copy with
`--apply-log-only`, then apply the differential directory with
`--prepare-incremental-from-dir=DIFF`; omit `--apply-log-only` on the final
prepare.
Follow the
[incremental preparation guide](https://docs.percona.com/percona-xtrabackup/8.4/prepare-incremental-backup.html)
for details. Always use a fresh working copy when repeating a restore test.

## 9. Restore and verify

Test restores on a separate, compatible server first. Restoring overwrites
database files; do not run `--copy-back` on production without an approved
maintenance window, verified recovery point, and rollback plan.

For a standalone full backup, prepare a working copy:

```bash
FULL=/var/backups/mysql/full/REPLACE_WITH_FULL_BACKUP
WORK=/var/backups/mysql/restore-work-$(date +%Y%m%d_%H%M%S)
sudo cp -a "$FULL" "$WORK"
sudo xtrabackup --prepare --target-dir="$WORK"
```

On the **restore server**, verify the MySQL data directory, stop MySQL, and
ensure its target data directory is empty before copying back. Confirm the
actual data directory and use it in the ownership command:

```bash
DATADIR="$(sudo mysql -NBe 'SELECT @@datadir;')"
printf 'Restore target: %s\n' "$DATADIR"
sudo systemctl stop mysql
sudo xtrabackup --copy-back --target-dir="$WORK"
sudo chown -R mysql:mysql "$DATADIR"
sudo systemctl start mysql
sudo systemctl status mysql
sudo mysql -e "SHOW DATABASES;"
```

Do not empty a data directory unless you have confirmed the host, path, and
restore plan; perform this test on a separate server. Adjust the service name
for your installation. Validate
important tables, application connectivity, and application behavior. Record
the restore duration and the recovery point achieved.

## 10. Monitor and review

At minimum, monitor:

- Backup success, failure, duration, and size.
- Free space on the database and backup disks.
- Off-site copy completion.
- The date and result of the last successful restore test.

Useful checks:

```bash
sudo tail -50 /var/backups/mysql/logs/full-backup.log
sudo du -sh /var/backups/mysql
df -h
sudo find /var/backups/mysql/full -mindepth 1 -maxdepth 1 -type d -printf '%TY-%Tm-%Td %TH:%TM %p\n' | sort
```

## Production checklist

- [ ] MySQL and XtraBackup versions are compatible.
- [ ] Dedicated backup credentials are protected.
- [ ] A full backup completed and its metadata was checked.
- [ ] Scheduled backups are monitored.
- [ ] Copies are stored in a separate failure domain.
- [ ] Retention preserves required recovery points and incremental chains.
- [ ] A restore was tested on a separate server.
- [ ] Recovery time and recovery point objectives are documented.

## Official documentation

- [XtraBackup 8.4 installation](https://docs.percona.com/percona-xtrabackup/8.4/installation.html)
- [Compatibility matrix](https://docs.percona.com/percona-xtrabackup/8.4/server-backup-version-comparison.html)
- [Full backups](https://docs.percona.com/percona-xtrabackup/8.4/create-full-backup.html)
- [Incremental backups](https://docs.percona.com/percona-xtrabackup/8.4/create-incremental-backup.html)
- [Prepare incremental backups](https://docs.percona.com/percona-xtrabackup/8.4/prepare-incremental-backup.html)
- [Restore backups](https://docs.percona.com/percona-xtrabackup/8.4/restore-a-backup.html)
- [Required privileges](https://docs.percona.com/percona-xtrabackup/8.4/privileges.html)
