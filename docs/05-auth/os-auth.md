---
tags: [authentication, os-auth, ops$]
---

# External OS Authentication

## Concept

Oracle can trust the **Linux OS** to authenticate a user. If a Linux user with the right name connects to Oracle *without a password*, Oracle lets them in — because it trusts the OS already verified their identity.

```
Linux user: john
         │
         ▼ connects: sqlplus /
Oracle checks: is there a DB user called OPS$JOHN ?
         │
         ▼ yes → logged in automatically, no password needed
```

---

## The Naming Rule (Critical)

The Oracle database username **must match** the Linux username **prefixed with the value of `OS_AUTHENT_PREFIX`**.

```sql
-- Check the prefix (default is 'OPS$')
SHOW PARAMETER OS_AUTHENT_PREFIX;
-- NAME                 TYPE   VALUE
-- ─────────────────────────── ─────
-- os_authent_prefix    string OPS$
```

So if your Linux username is `john`, the Oracle username must be `OPS$JOHN`.

---

## Step-by-Step Setup

```sql
-- Step 1: Check the prefix
SHOW PARAMETER OS_AUTHENT_PREFIX;

-- Step 2: Create the Oracle user with matching name
--         IDENTIFIED EXTERNALLY means: no password, trust the OS
CREATE USER ops$john IDENTIFIED EXTERNALLY;

-- Step 3: Assign a default tablespace and grant login
ALTER USER ops$john
    DEFAULT TABLESPACE ts_app
    TEMPORARY TABLESPACE temp
    QUOTA 100M ON ts_app;

GRANT CREATE SESSION TO ops$john;

-- Step 4: Optionally grant more privileges
GRANT developer_role TO ops$john;
```

```bash
# Step 5: Login from Linux terminal as the 'john' OS user
su - john
sqlplus /

# If inside SQL*Plus as sysdba first:
CONNECT /
```

---

## Change the OS Prefix

```sql
-- Set prefix to empty string → Oracle username = Linux username exactly
ALTER SYSTEM SET OS_AUTHENT_PREFIX = '' SCOPE = SPFILE;
-- Requires restart to take effect

-- Then create user matching Linux username directly
CREATE USER john IDENTIFIED EXTERNALLY;
```

---

## Remote OS Authentication (Strongly Discouraged)

```sql
-- This parameter allows OS auth OVER THE NETWORK — a huge security risk
SHOW PARAMETER REMOTE_OS_AUTHENT;

-- Do NOT enable this in production:
-- ALTER SYSTEM SET REMOTE_OS_AUTHENT = TRUE SCOPE = SPFILE;
-- Requires restart; allows anyone to fake OS identity over network
```

!!! danger "REMOTE_OS_AUTHENT"
    This was deprecated in Oracle 11g and should **never** be enabled. It allows a client machine to claim any OS username and bypass Oracle authentication.

---

## Check Externally Identified Users

```sql
SELECT USERNAME, AUTHENTICATION_TYPE, ACCOUNT_STATUS
FROM DBA_USERS
WHERE AUTHENTICATION_TYPE = 'EXTERNAL'
ORDER BY USERNAME;
```

---

## The dba OS Group

```bash
# The SYSDBA local connection (sqlplus / as sysdba) works because
# the oracle OS user is in the 'dba' OS group.
# Check membership:
id oracle
groups oracle

# Add a user to dba group (requires root):
usermod -aG dba john
```
