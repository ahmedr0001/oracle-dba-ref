---
tags: [storage, tablespace]
---

# Tablespace Administration

## Default Tablespaces in a Fresh Oracle Install

| Tablespace | Purpose |
|---|---|
| `SYSTEM` | Core data dictionary — never store user data here |
| `SYSAUX` | Auxiliary to SYSTEM (AWR, XML DB, etc.) |
| `USERS` | Default tablespace for user data |
| `TEMP` | Temporary segments (sort, hash join) |
| `UNDOTBS1` | Undo / rollback segments |
| `EXAMPLE` | Sample HR/OE/SH schemas (if installed) |

---

## Create Tablespace

```sql
-- Permanent tablespace (most common)
CREATE TABLESPACE ts_app_data
  DATAFILE '/u01/oradata/ORCL/app_data01.dbf'
  SIZE 500M
  AUTOEXTEND ON NEXT 100M MAXSIZE 10G
  EXTENT MANAGEMENT LOCAL AUTOALLOCATE
  SEGMENT SPACE MANAGEMENT AUTO;

-- Temporary tablespace
CREATE TEMPORARY TABLESPACE ts_temp_app
  TEMPFILE '/u01/oradata/ORCL/temp_app01.dbf'
  SIZE 200M
  AUTOEXTEND ON NEXT 50M MAXSIZE 2G;

-- Undo tablespace
CREATE UNDO TABLESPACE ts_undo2
  DATAFILE '/u01/oradata/ORCL/undo2_01.dbf'
  SIZE 500M
  AUTOEXTEND ON;
```

!!! info "EXTENT MANAGEMENT LOCAL"
    Always use `LOCAL` (default on modern Oracle). `DICTIONARY` is legacy and deprecated.

---

## Alter Tablespace

```sql
-- Take tablespace offline (maintenance)
ALTER TABLESPACE ts_app_data OFFLINE;

-- Bring back online
ALTER TABLESPACE ts_app_data ONLINE;

-- Set tablespace READ ONLY (snapshot / migration)
ALTER TABLESPACE ts_app_data READ ONLY;

-- Return to read-write
ALTER TABLESPACE ts_app_data READ WRITE;

-- Rename tablespace (11g+)
ALTER TABLESPACE ts_app_data RENAME TO ts_application;

-- Add a datafile to an existing tablespace
ALTER TABLESPACE ts_application
  ADD DATAFILE '/u01/oradata/ORCL/app_data02.dbf'
  SIZE 500M AUTOEXTEND ON NEXT 100M MAXSIZE 5G;

-- Change default temp tablespace for whole database
ALTER DATABASE DEFAULT TEMPORARY TABLESPACE ts_temp_app;

-- Change default permanent tablespace for new users
ALTER DATABASE DEFAULT TABLESPACE ts_application;
```

---

## Drop Tablespace

```sql
-- Drop empty tablespace
DROP TABLESPACE ts_old;

-- Drop tablespace AND delete the physical .dbf files
DROP TABLESPACE ts_old
  INCLUDING CONTENTS AND DATAFILES;

-- Drop even if it has objects, cascade constraints
DROP TABLESPACE ts_old
  INCLUDING CONTENTS AND DATAFILES
  CASCADE CONSTRAINTS;
```

!!! danger "INCLUDING CONTENTS AND DATAFILES"
    This permanently deletes the physical files from disk. There is no undo. Always verify you have a backup.

---

## Check Tablespace Free Space

```sql
-- Free space per tablespace
SELECT
    t.TABLESPACE_NAME,
    ROUND(t.BYTES / 1024 / 1024, 2)       AS TOTAL_MB,
    ROUND(NVL(f.FREE_BYTES,0) / 1024/1024, 2) AS FREE_MB,
    ROUND((1 - NVL(f.FREE_BYTES,0)/t.BYTES)*100, 2) AS PCT_USED
FROM
    (SELECT TABLESPACE_NAME, SUM(BYTES) BYTES FROM DBA_DATA_FILES GROUP BY TABLESPACE_NAME) t
    LEFT JOIN
    (SELECT TABLESPACE_NAME, SUM(BYTES) FREE_BYTES FROM DBA_FREE_SPACE GROUP BY TABLESPACE_NAME) f
    ON t.TABLESPACE_NAME = f.TABLESPACE_NAME
ORDER BY PCT_USED DESC;
```
