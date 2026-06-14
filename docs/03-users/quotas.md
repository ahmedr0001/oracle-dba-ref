---
tags: [users, quota, tablespace]
---

# Quotas & Default Tablespaces

## What Is a Quota?

A **quota** is a hard limit on how much space a user's segments (tables, indexes) can consume in a specific tablespace. Without a quota, users with `CREATE TABLE` can still not actually store data.

```
User has CREATE TABLE → can create table definition
User has quota on TS  → can INSERT rows into that table
```

---

## Set Quota at Create Time

```sql
CREATE USER dev_user
    IDENTIFIED BY devpass
    DEFAULT TABLESPACE ts_dev
    TEMPORARY TABLESPACE temp
    QUOTA 200M  ON ts_dev      -- 200 MB limit on dev tablespace
    QUOTA 50M   ON ts_reports; -- 50 MB on another tablespace
```

---

## Set / Change Quota After Creation

```sql
-- Set a specific limit
ALTER USER dev_user QUOTA 500M ON ts_dev;

-- Give unlimited quota on one tablespace
ALTER USER dev_user QUOTA UNLIMITED ON ts_dev;

-- Revoke quota (prevent new allocations; existing data untouched)
ALTER USER dev_user QUOTA 0 ON ts_dev;
```

!!! tip "UNLIMITED TABLESPACE privilege vs quota"
    Granting the system privilege `UNLIMITED TABLESPACE` overrides all quotas for all tablespaces. Use quotas for fine-grained control; use the privilege for admin accounts.

---

## Check Quotas

```sql
-- Quotas assigned per user per tablespace
SELECT USERNAME, TABLESPACE_NAME,
       BYTES          AS USED_BYTES,
       MAX_BYTES,     -- -1 means UNLIMITED
       BLOCKS,
       MAX_BLOCKS
FROM DBA_TS_QUOTAS
ORDER BY USERNAME, TABLESPACE_NAME;

-- Specific user
SELECT TABLESPACE_NAME,
       ROUND(BYTES/1024/1024,2)     AS USED_MB,
       CASE WHEN MAX_BYTES = -1 THEN 'UNLIMITED'
            ELSE TO_CHAR(ROUND(MAX_BYTES/1024/1024,2))
       END                           AS QUOTA_MB
FROM DBA_TS_QUOTAS
WHERE USERNAME = 'DEV_USER';
```

---

## Database-Level Defaults

```sql
-- Set the default tablespace for ALL new users
-- (users with no DEFAULT TABLESPACE specified land here)
ALTER DATABASE DEFAULT TABLESPACE ts_users;

-- Set the default temporary tablespace for ALL new users
ALTER DATABASE DEFAULT TEMPORARY TABLESPACE temp;

-- Check what the current database defaults are
SELECT PROPERTY_NAME, PROPERTY_VALUE
FROM DATABASE_PROPERTIES
WHERE PROPERTY_NAME IN ('DEFAULT_PERMANENT_TABLESPACE','DEFAULT_TEMP_TABLESPACE');
```

---

## Full User Setup — Checklist

```sql
-- 1. Create user with proper defaults
CREATE USER app_user
    IDENTIFIED BY S3cureP@ss
    DEFAULT TABLESPACE ts_app
    TEMPORARY TABLESPACE temp
    QUOTA 1G ON ts_app;

-- 2. Grant login ability
GRANT CREATE SESSION TO app_user;

-- 3. Grant schema creation rights
GRANT CREATE TABLE, CREATE VIEW, CREATE SEQUENCE,
      CREATE PROCEDURE, CREATE TRIGGER TO app_user;

-- 4. Verify
SELECT USERNAME, DEFAULT_TABLESPACE, TEMPORARY_TABLESPACE, ACCOUNT_STATUS
FROM DBA_USERS WHERE USERNAME = 'APP_USER';

SELECT * FROM DBA_TS_QUOTAS WHERE USERNAME = 'APP_USER';
```
