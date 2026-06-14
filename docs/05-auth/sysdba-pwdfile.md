---
tags: [authentication, sysdba, password-file, orapwd]
---

# SYSDBA & The Password File

## Why a Password File?

Local SYSDBA connections (`sqlplus / as sysdba`) use **OS group membership** — no password file needed.

But for **remote** SYSDBA connections (over the network / through the Listener), Oracle needs somewhere to verify the password. That somewhere is the **password file** (`orapwd`).

```
Local connection   → OS dba group  → no password file needed
Network connection → password file → orapwd verification
```

---

## Create / Recreate the Password File

Run from Linux shell as the `oracle` OS user:

```bash
# Oracle 12c and below
orapwd file=$ORACLE_HOME/dbs/orapwORCL password=oracle entries=10 force=y

# Oracle 12c+ (keyword syntax)
orapwd file=$ORACLE_HOME/dbs/orapwORCL \
        password=oracle                 \
        entries=10                      \
        force=y                         \
        format=12

# Parameters:
#   file     → must be named orapw<SID>  in $ORACLE_HOME/dbs/
#   password → SYS password
#   entries  → max number of SYSDBA/SYSOPER users to store
#   force=y  → overwrite existing file
#   format   → 12 = modern format (supports case-sensitive passwords)
```

!!! warning "File naming is strict"
    The file **must** be named `orapw<ORACLE_SID>` (e.g. `orapwORCL`) in `$ORACLE_HOME/dbs/`. Oracle will not find it otherwise.

---

## Grant SYSDBA / SYSOPER

```sql
-- Connect as SYSDBA first, then:

-- Grant SYSDBA to a DBA user
GRANT SYSDBA TO ahmed;

-- Grant SYSOPER (limited: startup/shutdown but no data access)
GRANT SYSOPER TO sara;

-- Revoke
REVOKE SYSDBA FROM ahmed;
```

Granting SYSDBA adds the user to the password file automatically.

---

## Check Who Has SYSDBA

```sql
-- View password file users
SELECT * FROM V$PWFILE_USERS;

-- Columns:
--   USERNAME   → database username
--   SYSDBA     → TRUE/FALSE
--   SYSOPER    → TRUE/FALSE
--   SYSASM     → TRUE/FALSE (ASM only)
```

---

## Enable/Disable Remote SYSDBA

```sql
-- Check current setting
SHOW PARAMETER REMOTE_LOGIN_PASSWORDFILE;
-- Values: NONE | EXCLUSIVE | SHARED

-- EXCLUSIVE (default & recommended): one DB uses the password file
ALTER SYSTEM SET REMOTE_LOGIN_PASSWORDFILE = EXCLUSIVE SCOPE = SPFILE;
-- Requires restart

-- NONE: disables remote SYSDBA login entirely
-- SHARED: multiple DBs share one file (RAC / unusual)
```

| Value | Remote SYSDBA? | Notes |
|---|---|---|
| `NONE` | ❌ | Most secure if no remote admin needed |
| `EXCLUSIVE` | ✅ | Standard for single-instance |
| `SHARED` | ✅ | RAC / multiple instances |

---

## Remote SYSDBA Connection

```bash
# From a remote machine (listener must be running):
sqlplus sys/oracle@ORCL as sysdba

# Using full connection string:
sqlplus sys/oracle@"(DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(HOST=dbserver)(PORT=1521))(CONNECT_DATA=(SERVICE_NAME=ORCL)))" as sysdba
```

---

## Password File Location

```bash
# Default location
ls -la $ORACLE_HOME/dbs/orapw*

# Oracle 12.2+ also supports ASM and OMF locations
# Check with:
SELECT VALUE FROM V$PARAMETER WHERE NAME = 'db_name';
```

---

## Full SYSDBA Setup Checklist

```bash
# 1. Create password file (Linux)
orapwd file=$ORACLE_HOME/dbs/orapwORCL password=oracle entries=5 force=y
```
```sql
-- 2. Enable exclusive mode (SQL*Plus as SYSDBA)
ALTER SYSTEM SET REMOTE_LOGIN_PASSWORDFILE = EXCLUSIVE SCOPE = SPFILE;

-- 3. Restart database
SHUTDOWN IMMEDIATE;
STARTUP;

-- 4. Grant SYSDBA to a named admin user
GRANT SYSDBA TO dba_ahmed;

-- 5. Verify
SELECT * FROM V$PWFILE_USERS;
```
```bash
# 6. Test remote connection
sqlplus dba_ahmed/pass@ORCL as sysdba
```
