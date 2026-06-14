---
tags: [architecture, startup, shutdown]
---

# Startup & Shutdown

## Startup States

Oracle starts in three ordered phases. Each state gives you different capabilities.

```
SHUTDOWN ──► NOMOUNT ──► MOUNT ──► OPEN
```

| State | What's Running | What You Can Do |
|---|---|---|
| `SHUTDOWN` | Nothing | — |
| `NOMOUNT` | Instance only (SGA + background processes) | Create database, recreate controlfile |
| `MOUNT` | Instance + controlfile read | Enable archive log, rename files, RMAN full backup/restore |
| `OPEN` | Full database online | Normal operations |

---

## Startup Commands

```sql
-- Start all the way to OPEN (normal usage)
STARTUP;

-- Start only to NOMOUNT (e.g. create DB, recreate controlfile)
STARTUP NOMOUNT;

-- Start only to MOUNT (e.g. enable archivelog, RMAN)
STARTUP MOUNT;

-- Advance from NOMOUNT → MOUNT
ALTER DATABASE MOUNT;

-- Advance from MOUNT → OPEN
ALTER DATABASE OPEN;

-- Open a database that had a dirty shutdown (use with caution)
ALTER DATABASE OPEN RESETLOGS;

-- Force open even if some datafiles are missing (risky)
ALTER DATABASE OPEN READ ONLY;
```

!!! warning "RESETLOGS"
    `RESETLOGS` resets the online redo log sequence. Always take a full backup immediately after.

---

## Shutdown Modes

| Mode | Waits for Sessions? | Waits for Transactions? | Checkpoints? | Safe? |
|---|---|---|---|---|
| `NORMAL` | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Safest |
| `TRANSACTIONAL` | ❌ No new | ✅ Yes | ✅ Yes | ✅ Safe |
| `IMMEDIATE` | ❌ No | ❌ Rolls back | ✅ Yes | ✅ Recommended |
| `ABORT` | ❌ No | ❌ No | ❌ No | ⚠️ Last resort |

```sql
-- Recommended for planned maintenance
SHUTDOWN IMMEDIATE;

-- Wait for all users to disconnect (can wait forever)
SHUTDOWN NORMAL;

-- Wait for current transactions to commit, then disconnect
SHUTDOWN TRANSACTIONAL;

-- Instant kill — database will need instance recovery on next start
SHUTDOWN ABORT;
```

!!! tip "Use IMMEDIATE for 99% of cases"
    `SHUTDOWN IMMEDIATE` is the DBA standard. It rolls back uncommitted transactions and cleanly closes files. `ABORT` is only for when the database is completely unresponsive.

---

## Check Current State

```sql
-- From SQL*Plus (connected as SYSDBA)
SELECT STATUS FROM V$INSTANCE;

-- Full instance info
SELECT INSTANCE_NAME, HOST_NAME, VERSION, STATUS, DATABASE_STATUS
FROM V$INSTANCE;
```

**Possible STATUS values:** `STARTED` (NOMOUNT) | `MOUNTED` | `OPEN`

---

## Restrict & Force Options

```sql
-- Only allow users with RESTRICTED SESSION privilege to connect
STARTUP RESTRICT;

-- Toggle restrict mode on a running DB
ALTER SYSTEM ENABLE RESTRICTED SESSION;
ALTER SYSTEM DISABLE RESTRICTED SESSION;

-- Force startup even with unreleased file locks
STARTUP FORCE;   -- equivalent to SHUTDOWN ABORT + STARTUP
```

---

## Linux OS Commands (Run as `oracle` user)

```bash
# Check if Oracle processes are running
ps -ef | grep pmon

# Set Oracle environment before using sqlplus
export ORACLE_SID=ORCL
export ORACLE_HOME=/u01/app/oracle/product/19.3.0/dbhome_1
export PATH=$ORACLE_HOME/bin:$PATH

# Connect as SYSDBA
sqlplus / as sysdba
```
