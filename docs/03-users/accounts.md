---
tags: [users, create-user, alter-user, drop-user]
---

# Account Management

## Create User

```sql
-- Minimal — creates user with no defaults
CREATE USER ahmed IDENTIFIED BY MyP@ssw0rd;

-- Full — with tablespace and quota
CREATE USER ahmed
    IDENTIFIED BY MyP@ssw0rd
    DEFAULT TABLESPACE ts_app_data
    TEMPORARY TABLESPACE temp
    QUOTA 500M ON ts_app_data
    ACCOUNT UNLOCK
    PASSWORD EXPIRE;          -- force password change on first login
```

!!! info "New user can't do anything yet"
    After `CREATE USER`, the user cannot even log in until you grant `CREATE SESSION`.

---

## Alter User

```sql
-- Change password
ALTER USER ahmed IDENTIFIED BY NewP@ss2024;

-- Unlock a locked account
ALTER USER ahmed ACCOUNT UNLOCK;

-- Lock an account (revoke access without dropping)
ALTER USER ahmed ACCOUNT LOCK;

-- Force password change at next login
ALTER USER ahmed PASSWORD EXPIRE;

-- Change default tablespace
ALTER USER ahmed DEFAULT TABLESPACE ts_new_data;

-- Change profile
ALTER USER ahmed PROFILE developer_profile;

-- Grant unlimited quota on a tablespace
ALTER USER ahmed QUOTA UNLIMITED ON ts_app_data;

-- Remove quota (set to 0)
ALTER USER ahmed QUOTA 0 ON ts_app_data;
```

---

## Unlock Default Sample Accounts

Oracle ships with locked demo accounts. Unlock them for practice:

```sql
-- Unlock HR schema (most common for DBA1 labs)
ALTER USER hr     IDENTIFIED BY hr      ACCOUNT UNLOCK;
ALTER USER oe     IDENTIFIED BY oe      ACCOUNT UNLOCK;
ALTER USER sh     IDENTIFIED BY sh      ACCOUNT UNLOCK;
ALTER USER scott  IDENTIFIED BY tiger   ACCOUNT UNLOCK;
ALTER USER pm     IDENTIFIED BY pm      ACCOUNT UNLOCK;
```

!!! warning "Lab environments only"
    Never unlock sample accounts in production. They contain well-known passwords.

---

## Drop User

```sql
-- Drop user with no objects
DROP USER ahmed;

-- Drop user AND all their schema objects (tables, views, sequences…)
DROP USER ahmed CASCADE;
```

!!! danger "CASCADE is permanent"
    `CASCADE` drops every table, index, view, procedure owned by that user. No recycle bin for schemas.

---

## List All Users

```sql
-- DBA view — all users
SELECT USERNAME, ACCOUNT_STATUS, LOCK_DATE,
       EXPIRY_DATE, DEFAULT_TABLESPACE, PROFILE,
       CREATED
FROM DBA_USERS
ORDER BY CREATED DESC;

-- Quick status check
SELECT USERNAME, ACCOUNT_STATUS FROM DBA_USERS
WHERE ACCOUNT_STATUS != 'OPEN'
ORDER BY ACCOUNT_STATUS;

-- Current user
SELECT USER FROM DUAL;

-- Who is connected right now
SELECT USERNAME, SID, SERIAL#, STATUS, MACHINE, PROGRAM
FROM V$SESSION
WHERE TYPE = 'USER'
ORDER BY USERNAME;
```

---

## Kill a Session

```sql
-- Find SID and SERIAL# from V$SESSION above, then:
ALTER SYSTEM KILL SESSION '27,392';

-- Immediate kill (Linux)
ALTER SYSTEM KILL SESSION '27,392' IMMEDIATE;
```
