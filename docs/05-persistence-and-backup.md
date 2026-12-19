# Task 5: Database Persistence, Backup and Restore

**Project:** The EpicBook  
**Author:** Boyi Kenneth Efe  
**Assignment:** DMI Cohort 3 — Capstone Assignment  
**Date:** 16 December 2026

## 1. Objective

The objective of this task was to verify that The EpicBook database uses persistent storage, create a logical database backup, demonstrate recovery after accidental data deletion, and prove that database records survive container removal and recreation.

## 2. Database Persistence Configuration

The application uses a Docker named volume to persist MySQL database files.

The relevant Docker Compose configuration is:

```yaml
services:
  database:
    volumes:
      - db_data:/var/lib/mysql

volumes:
  db_data:
```

The named volume is mounted at `/var/lib/mysql`, which is the MySQL data directory.

**Verified Docker volume:** `theepicbook_db_data`

This volume exists independently of the database container. Removing and recreating containers does not remove the named volume when using `docker compose down` without the `-v` option.

## 3. Backup Strategy

A host-side directory named `backups/` was created in the project root.

This keeps backup files outside the running database container.

The directory was added to `.gitignore` to prevent database backups from accidentally being committed to the Git repository.

Two logical backups were created using `mysqldump`.

### Full database backup

Filename:

`epicbook-full-20261216-184426.sql`

This backup contains the database tables and their data, including:

- Author
- Book
- Cart
- Cartbook
- Checkout

The backup was created using:

```bash
docker compose exec -T database sh -c \
  'MYSQL_PWD="$MYSQL_ROOT_PASSWORD" mysqldump -uroot --single-transaction --routines --triggers "$MYSQL_DATABASE"' \
  > backups/epicbook-full-20261216-184426.sql
```

### Selected-record recovery backup

Filename:

`epicbook-book-1-20261216-184426.sql`

This backup contains the SQL insert statement for Book ID 1.

It was created using:

```bash
docker compose exec -T database sh -c \
  'MYSQL_PWD="$MYSQL_ROOT_PASSWORD" mysqldump -uroot --no-create-info --skip-triggers "$MYSQL_DATABASE" Book --where="id=1"' \
  > backups/epicbook-book-1-20261216-184426.sql
```

The recovery file was inspected to confirm that it contained the original `28 Summers` record.

### Backup verification

Both backup files were verified to be non-empty.

SHA-256 checksums were generated:

**Full database backup:**

`2c680a2b57b859ff69524d1c2ed98c433391c004eeeaa5dd7d6116c762b43b58`

**Book ID 1 recovery backup:**

`611e5fa465442dc843358c57317ff5675fde0ed06513ce636ccf3dbc0a699374`

## 4. Controlled Data Recovery Test

To test the recovery procedure, Book ID 1 was selected.

The original record was:

| Field | Value |
|---|---|
| ID | 1 |
| Title | 28 Summers |
| Genre | NYT |
| Publication year | 2020 |
| Price | 28.00 |
| Inventory | 4 |
| Author ID | 1 |
| Cart references | 0 |

The record was selected because it had no cart references.

### Step 1: Controlled deletion

Only Book ID 1 was deleted:

```sql
DELETE FROM Book WHERE id = 1;
```

The database reported one deleted row.

A subsequent query confirmed that Book ID 1 was missing. The other 53 books remained in the database.

### Step 2: Restore the record

The selected-record recovery backup was imported:

```bash
docker compose exec -T database sh -c \
  'MYSQL_PWD="$MYSQL_ROOT_PASSWORD" mysql -uroot "$MYSQL_DATABASE"' \
  < backups/epicbook-book-1-20261216-184426.sql
```

The database query confirmed that the original record was successfully restored.

The restored values matched the original record:

- ID: 1
- Title: 28 Summers
- Genre: NYT
- Publication year: 2020
- Price: 28.00
- Inventory: 4
- Author ID: 1

The total number of books returned to 54.

**Result:** Successful.

## 5. Container Recreation and Persistence Test

The next test verified that database records survive the removal and recreation of application containers.

Before shutdown, Book ID 1 was confirmed to exist.

The stack was stopped and its containers and networks removed using:

```bash
docker compose down
```

The named volume was then checked:

```bash
docker volume ls --filter name=theepicbook_db_data
```

The volume `theepicbook_db_data` remained present.

The application stack was recreated:

```bash
docker compose up -d --build
```

All four services started successfully, and the database became healthy.

The final database query confirmed:

- Book ID 1 still existed.
- Its original values were preserved.
- The total book count remained 54.

**Result:** Successful. Database data survived container removal and recreation.

## 6. Backup Schedule and Retention Recommendation

For a production deployment, the following backup schedule is recommended:

| Backup type | Recommended frequency | Retention |
|---|---|---|
| Full database backup | Daily | 7 days |
| Weekly backup | Weekly | 4 weeks |
| Monthly backup | Monthly | 3–6 months |

Backups should be stored securely outside the application host, preferably in encrypted remote or cloud storage.

The backup process should be automated, monitored, and tested periodically through restore exercises.

The schedule above is a recommendation; automated scheduling and remote backup storage were not implemented as part of this test.

## 7. Restore Procedure

For a full database recovery into an appropriately prepared target database:

```bash
docker compose exec -T database sh -c \
  'MYSQL_PWD="$MYSQL_ROOT_PASSWORD" mysql -uroot "$MYSQL_DATABASE"' \
  < backups/epicbook-full-20261216-184426.sql
```

For the tested single-record recovery:

```bash
docker compose exec -T database sh -c \
  'MYSQL_PWD="$MYSQL_ROOT_PASSWORD" mysql -uroot "$MYSQL_DATABASE"' \
  < backups/epicbook-book-1-20261216-184426.sql
```

The full-database restore command is intended for a prepared recovery target. It should not be blindly imported into an existing populated database because existing tables and records may conflict.

After restoration, verify the database tables and important application records.

## 8. Important Operational Notes

- Never use `docker compose down -v` when the intention is to preserve the database volume.
- Never delete the named volume as part of routine application shutdown.
- Keep `.env` files and database backups out of version control.
- Restrict access to backup files and encrypt backups stored remotely.
- A Docker named volume provides persistence, but it is not a substitute for independent backups.
- Periodically test restoration to confirm that backups are usable.

## 9. Final Result

The EpicBook database persistence and recovery tests were completed successfully.

The exercise demonstrated:

1. MySQL data persistence through a Docker named volume.
2. Creation and verification of a full logical database backup.
3. Creation of a selected-record recovery backup.
4. Successful recovery after controlled deletion of a database record.
5. Preservation of database data after container removal and recreation.

**Task 5: Completed successfully.**
