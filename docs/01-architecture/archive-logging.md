---
tags: [architecture, archivelog, redo]
---

# Archive Logging

## Concept: Redo Log Modes

Oracle always writes to **Online Redo Logs** (circular). What happens when a log fills up determines the mode:

| Mode | When log fills... | Backup capability | Risk |
|---|---|---|---|
| `NOARCHIVELOG` | Overwritten immediately | Cold backup only | Data loss if disk fails |
| `ARCHIVELOG` | Copied to archive dir first | Hot backup (RMAN) | Needs more disk space |

!!! danger "NOARCHIVELOG is the default"
    A fresh Oracle install is in NOARCHIVELOG mode. For any production database you must switch to ARCHIVELOG.

---

## Check Current Mode

```sql
-- Method 1: V$DATABASE
SELECT NAME, LOG_MODE FROM V$DATABASE;

-- Method 2: ARCHIVE LOG LIST (SQL*Plus command, not SQL)
ARCHIVE LOG LIST;
```

**Sample output of `ARCHIVE LOG LIST`:**
```
Database log mode              Archive Mode
Automatic archival             Enabled
Archive destination            USE_DB_RECOVERY_FILE_DEST
Oldest online log sequence     45
Next log sequence to archive   47
Current log sequence           47
```

---

## Switch to ARCHIVELOG Mode

!!! warning "Must be in MOUNT state"
    You cannot change log mode while the database is OPEN.

```sql
-- Step 1: Shut down cleanly
SHUTDOWN IMMEDIATE;

-- Step 2: Start to MOUNT only
STARTUP MOUNT;

-- Step 3: Enable Archive Log mode
ALTER DATABASE ARCHIVELOG;

-- Step 4: Open the database
ALTER DATABASE OPEN;

-- Step 5: Verify
ARCHIVE LOG LIST;
```

---

## Set Archive Destination

```sql
-- Option A: Use Fast Recovery Area (recommended)
ALTER SYSTEM SET DB_RECOVERY_FILE_DEST      = '/u01/app/oracle/fast_recovery_area' SCOPE=BOTH;
ALTER SYSTEM SET DB_RECOVERY_FILE_DEST_SIZE = 10G SCOPE=BOTH;

-- Option B: Manual path
ALTER SYSTEM SET LOG_ARCHIVE_DEST_1 = 'LOCATION=/u01/arch' SCOPE=BOTH;

-- Option C: Multiple destinations (e.g. local + standby)
ALTER SYSTEM SET LOG_ARCHIVE_DEST_1 = 'LOCATION=/u01/arch VALID_FOR=(ALL_LOGFILES,ALL_ROLES)';
ALTER SYSTEM SET LOG_ARCHIVE_DEST_2 = 'SERVICE=STANDBY VALID_FOR=(ONLINE_LOGFILES,PRIMARY_ROLES)';
```

---

## Manual Archive Operations

```sql
-- Force a log switch (triggers archiving of current log)
ALTER SYSTEM SWITCH LOGFILE;

-- Archive all unarchived logs manually
ALTER SYSTEM ARCHIVE LOG ALL;

-- Archive a specific sequence
ALTER SYSTEM ARCHIVE LOG SEQUENCE 45;
```

---

## Useful Views

```sql
-- List archived log files on disk
SELECT SEQUENCE#, NAME, FIRST_TIME, NEXT_TIME, ARCHIVED
FROM V$ARCHIVED_LOG
ORDER BY SEQUENCE# DESC;

-- Check redo log groups and status
SELECT GROUP#, SEQUENCE#, BYTES/1024/1024 AS SIZE_MB, STATUS
FROM V$LOG;

-- Check redo log members (physical files)
SELECT GROUP#, MEMBER, STATUS
FROM V$LOGFILE
ORDER BY GROUP#;
```

---

## Switch Back to NOARCHIVELOG (Not Recommended)

```sql
SHUTDOWN IMMEDIATE;
STARTUP MOUNT;
ALTER DATABASE NOARCHIVELOG;
ALTER DATABASE OPEN;
```
