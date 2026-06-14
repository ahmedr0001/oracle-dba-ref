---
tags: [storage, datafile, autoextend]
---

# Datafile Management

## Datafile vs Tempfile

| Type | Belongs to | Command to add | View |
|---|---|---|---|
| **Datafile** | Permanent tablespace | `ALTER TABLESPACE … ADD DATAFILE` | `DBA_DATA_FILES` |
| **Tempfile** | Temporary tablespace | `ALTER TABLESPACE … ADD TEMPFILE` | `DBA_TEMP_FILES` |

---

## Add a Datafile to Existing Tablespace

```sql
-- Add permanent datafile
ALTER TABLESPACE ts_app_data
  ADD DATAFILE '/u01/oradata/ORCL/app_data02.dbf'
  SIZE 1G
  AUTOEXTEND ON NEXT 256M MAXSIZE UNLIMITED;

-- Add tempfile
ALTER TABLESPACE temp
  ADD TEMPFILE '/u01/oradata/ORCL/temp02.dbf'
  SIZE 500M
  AUTOEXTEND ON NEXT 100M MAXSIZE 4G;
```

---

## Resize a Datafile

```sql
-- Increase a datafile manually
ALTER DATABASE DATAFILE '/u01/oradata/ORCL/app_data01.dbf'
  RESIZE 2G;

-- Shrink a datafile (only if space below HWM is free)
ALTER DATABASE DATAFILE '/u01/oradata/ORCL/app_data01.dbf'
  RESIZE 800M;
```

---

## Configure Auto-Extend

```sql
-- Enable auto-extend on existing datafile
ALTER DATABASE DATAFILE '/u01/oradata/ORCL/users01.dbf'
  AUTOEXTEND ON NEXT 128M MAXSIZE 10G;

-- Disable auto-extend (hard cap at current size)
ALTER DATABASE DATAFILE '/u01/oradata/ORCL/users01.dbf'
  AUTOEXTEND OFF;
```

!!! tip "MAXSIZE UNLIMITED"
    Use `MAXSIZE UNLIMITED` only for dedicated storage with guaranteed free space. In production, set an explicit limit to prevent a runaway process from filling the entire disk.

---

## Move / Rename a Datafile

```sql
-- Step 1: Take the tablespace offline
ALTER TABLESPACE ts_app_data OFFLINE;

-- Step 2: Copy the file at OS level (Linux)
-- (run this in Linux shell, NOT SQL*Plus)
-- cp /u01/oradata/ORCL/app_data01.dbf /u02/oradata/ORCL/app_data01.dbf

-- Step 3: Rename inside Oracle
ALTER TABLESPACE ts_app_data
  RENAME DATAFILE '/u01/oradata/ORCL/app_data01.dbf'
  TO              '/u02/oradata/ORCL/app_data01.dbf';

-- Step 4: Bring online
ALTER TABLESPACE ts_app_data ONLINE;
```

---

## Drop a Datafile

```sql
-- Only possible if datafile has NO segments allocated in it
-- AND it is not the first/only datafile of the tablespace
ALTER TABLESPACE ts_app_data
  DROP DATAFILE '/u01/oradata/ORCL/app_data02.dbf';
```

!!! warning "Cannot drop the first datafile"
    To remove the last/only datafile of a tablespace, you must `DROP TABLESPACE` instead.

---

## Useful Queries

```sql
-- All datafiles: path, size, auto-extend settings
SELECT
    FILE_NAME,
    TABLESPACE_NAME,
    ROUND(BYTES/1024/1024,0)     AS SIZE_MB,
    AUTOEXTENSIBLE,
    ROUND(MAXBYTES/1024/1024,0)  AS MAXSIZE_MB,
    ROUND(INCREMENT_BY * 8/1024, 0) AS INCREMENT_MB,
    STATUS
FROM DBA_DATA_FILES
ORDER BY TABLESPACE_NAME;

-- Tempfiles
SELECT FILE_NAME, TABLESPACE_NAME,
       ROUND(BYTES/1024/1024,0) SIZE_MB, AUTOEXTENSIBLE
FROM DBA_TEMP_FILES;

-- V$ real-time view of datafiles
SELECT FILE#, NAME, STATUS, BYTES/1024/1024 AS SIZE_MB
FROM V$DATAFILE;
```
