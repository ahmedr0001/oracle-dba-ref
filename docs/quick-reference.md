---
tags: [quick-reference]
hide:
  - toc
---

# ⚡ Quick Reference

Everything on one page. Use `Ctrl+F` / `Cmd+F` to find fast.

---

## 🔌 Connect

```sql
sqlplus / as sysdba                          -- local OS auth (no password)
sqlplus sys/oracle as sysdba                 -- local with password
sqlplus sys/oracle@ORCL as sysdba            -- remote SYSDBA
sqlplus hr/hr@ORCL                           -- normal user
sqlplus hr/hr@//192.168.1.100:1521/ORCL      -- Easy Connect
CONNECT sys/oracle AS SYSDBA                 -- switch user inside SQL*Plus
```

---

## 🏗️ Startup & Shutdown

```sql
STARTUP;                    -- open fully
STARTUP NOMOUNT;            -- instance only
STARTUP MOUNT;              -- instance + controlfile
ALTER DATABASE MOUNT;       -- NOMOUNT → MOUNT
ALTER DATABASE OPEN;        -- MOUNT → OPEN
STARTUP RESTRICT;           -- open, DBA-only access
STARTUP FORCE;              -- ABORT + STARTUP

SHUTDOWN IMMEDIATE;         -- recommended: rollback + clean close
SHUTDOWN NORMAL;            -- wait for all sessions
SHUTDOWN TRANSACTIONAL;     -- wait for transactions
SHUTDOWN ABORT;             -- emergency kill

SELECT STATUS FROM V$INSTANCE;
```

---

## 📁 Archive Log

```sql
ARCHIVE LOG LIST;                                            -- check mode
SHUTDOWN IMMEDIATE; STARTUP MOUNT;
ALTER DATABASE ARCHIVELOG; ALTER DATABASE OPEN;              -- enable

ALTER SYSTEM SWITCH LOGFILE;                                 -- force log switch
ALTER SYSTEM ARCHIVE LOG ALL;                                -- archive all

SELECT SEQUENCE#, NAME, ARCHIVED FROM V$ARCHIVED_LOG ORDER BY SEQUENCE# DESC;
SELECT GROUP#, SEQUENCE#, STATUS FROM V$LOG;
```

---

## 🔍 Alert Log

```bash
# Find path:
# SQL> SELECT VALUE FROM V$DIAG_INFO WHERE NAME = 'Diag Trace';
tail -f /u01/app/oracle/diag/rdbms/orcl/ORCL/trace/alert_ORCL.log
grep "ORA-" /path/to/alert_ORCL.log
adrci                                         # interactive ADR tool
```

---

## 💾 Tablespaces

```sql
-- Create
CREATE TABLESPACE ts_data
  DATAFILE '/u01/oradata/ORCL/ts_data01.dbf' SIZE 500M
  AUTOEXTEND ON NEXT 100M MAXSIZE 10G;

-- Alter
ALTER TABLESPACE ts_data OFFLINE;
ALTER TABLESPACE ts_data ONLINE;
ALTER TABLESPACE ts_data READ ONLY;
ALTER TABLESPACE ts_data READ WRITE;
ALTER TABLESPACE ts_data ADD DATAFILE '/path/file02.dbf' SIZE 500M AUTOEXTEND ON;

-- Drop
DROP TABLESPACE ts_data INCLUDING CONTENTS AND DATAFILES CASCADE CONSTRAINTS;

-- Free space
SELECT t.TABLESPACE_NAME,
       ROUND(SUM(d.BYTES)/1048576,0) TOTAL_MB,
       ROUND(NVL(SUM(f.BYTES),0)/1048576,0) FREE_MB
FROM DBA_TABLESPACES t
JOIN DBA_DATA_FILES d ON t.TABLESPACE_NAME=d.TABLESPACE_NAME
LEFT JOIN DBA_FREE_SPACE f ON t.TABLESPACE_NAME=f.TABLESPACE_NAME
GROUP BY t.TABLESPACE_NAME ORDER BY 1;
```

---

## 📄 Datafiles

```sql
ALTER DATABASE DATAFILE '/path/file.dbf' RESIZE 2G;
ALTER DATABASE DATAFILE '/path/file.dbf' AUTOEXTEND ON NEXT 128M MAXSIZE 10G;
ALTER DATABASE DATAFILE '/path/file.dbf' AUTOEXTEND OFF;

SELECT FILE_NAME, TABLESPACE_NAME, ROUND(BYTES/1048576,0) MB,
       AUTOEXTENSIBLE, STATUS FROM DBA_DATA_FILES;
SELECT FILE#, NAME, STATUS, ROUND(BYTES/1048576,0) MB FROM V$DATAFILE;
```

---

## 👤 Users

```sql
-- Create
CREATE USER ahmed IDENTIFIED BY pass
  DEFAULT TABLESPACE ts_data TEMPORARY TABLESPACE temp
  QUOTA 500M ON ts_data;

-- Alter
ALTER USER ahmed IDENTIFIED BY newpass;
ALTER USER ahmed ACCOUNT UNLOCK;
ALTER USER ahmed ACCOUNT LOCK;
ALTER USER ahmed PASSWORD EXPIRE;
ALTER USER ahmed DEFAULT TABLESPACE ts_new;
ALTER USER ahmed QUOTA UNLIMITED ON ts_data;
ALTER USER ahmed QUOTA 0 ON ts_data;
ALTER USER ahmed PROFILE myprofile;

-- Drop
DROP USER ahmed;
DROP USER ahmed CASCADE;          -- removes all schema objects too

-- Unlock sample schemas
ALTER USER hr    IDENTIFIED BY hr    ACCOUNT UNLOCK;
ALTER USER scott IDENTIFIED BY tiger ACCOUNT UNLOCK;

-- List
SELECT USERNAME, ACCOUNT_STATUS, DEFAULT_TABLESPACE, PROFILE
FROM DBA_USERS ORDER BY USERNAME;

SELECT USERNAME, SID, SERIAL#, STATUS FROM V$SESSION WHERE TYPE='USER';
ALTER SYSTEM KILL SESSION '27,392' IMMEDIATE;   -- kill session
```

---

## 🔐 Privileges

```sql
-- System
GRANT CREATE SESSION TO ahmed;
GRANT CREATE TABLE, CREATE VIEW, CREATE SEQUENCE TO ahmed;
GRANT CREATE TABLE TO ahmed WITH ADMIN OPTION;
REVOKE CREATE TABLE FROM ahmed;

-- Object
GRANT SELECT ON hr.employees TO ahmed;
GRANT INSERT, UPDATE ON hr.employees TO ahmed;
GRANT UPDATE (salary) ON hr.employees TO ahmed;  -- column level
GRANT ALL ON hr.employees TO ahmed;
GRANT SELECT ON hr.employees TO ahmed WITH GRANT OPTION;
REVOKE SELECT ON hr.employees FROM ahmed;

-- Check
SELECT PRIVILEGE FROM DBA_SYS_PRIVS  WHERE GRANTEE='AHMED';
SELECT OWNER,TABLE_NAME,PRIVILEGE FROM DBA_TAB_PRIVS WHERE GRANTEE='AHMED';
SELECT * FROM SESSION_PRIVS;
```

---

## 🎭 Roles

```sql
CREATE ROLE dev_role;
GRANT CREATE SESSION, CREATE TABLE, CREATE VIEW TO dev_role;
GRANT SELECT ON hr.employees TO dev_role;
GRANT dev_role TO ahmed;
REVOKE dev_role FROM ahmed;
DROP ROLE dev_role;

ALTER USER ahmed DEFAULT ROLE dev_role;
ALTER USER ahmed DEFAULT ROLE ALL;
ALTER USER ahmed DEFAULT ROLE NONE;
SET ROLE dev_role;

SELECT ROLE FROM DBA_ROLES;
SELECT GRANTED_ROLE,DEFAULT_ROLE FROM DBA_ROLE_PRIVS WHERE GRANTEE='AHMED';
SELECT PRIVILEGE FROM ROLE_SYS_PRIVS WHERE ROLE='DEV_ROLE';
```

---

## 📋 Profiles

```sql
CREATE PROFILE dev_profile LIMIT
  FAILED_LOGIN_ATTEMPTS 5
  PASSWORD_LOCK_TIME    1/24
  PASSWORD_LIFE_TIME    90
  PASSWORD_GRACE_TIME   7
  PASSWORD_REUSE_TIME   365
  PASSWORD_REUSE_MAX    10
  SESSIONS_PER_USER     3
  IDLE_TIME             30
  CONNECT_TIME          480;

ALTER USER ahmed PROFILE dev_profile;
ALTER PROFILE dev_profile LIMIT PASSWORD_LIFE_TIME 60;
DROP PROFILE dev_profile;

ALTER SYSTEM SET RESOURCE_LIMIT = TRUE SCOPE = BOTH;

SELECT PROFILE, RESOURCE_NAME, LIMIT FROM DBA_PROFILES WHERE PROFILE='DEV_PROFILE';
SELECT USERNAME, PROFILE FROM DBA_USERS;
```

---

## 🔑 SYSDBA & Password File

```bash
orapwd file=$ORACLE_HOME/dbs/orapwORCL password=oracle entries=10 force=y
```
```sql
GRANT SYSDBA  TO ahmed;
GRANT SYSOPER TO sara;
REVOKE SYSDBA FROM ahmed;
SELECT * FROM V$PWFILE_USERS;
SHOW PARAMETER REMOTE_LOGIN_PASSWORDFILE;
ALTER SYSTEM SET REMOTE_LOGIN_PASSWORDFILE=EXCLUSIVE SCOPE=SPFILE;
```

---

## 🌐 Networking

```bash
# Listener
lsnrctl status
lsnrctl start
lsnrctl stop
lsnrctl reload
lsnrctl services

# Test connection alias
tnsping ORCL

# Check what's listening on 1521
ss -tlnp | grep 1521
netstat -tlnp | grep 1521

# /etc/hosts — fix hostname resolution
sudo vi /etc/hosts     # ensure correct IP → hostname mapping

# Key config files:
# $ORACLE_HOME/network/admin/listener.ora   ← server side
# $ORACLE_HOME/network/admin/tnsnames.ora   ← client side
# $ORACLE_HOME/network/admin/sqlnet.ora     ← behavior settings
```
```sql
ALTER SYSTEM REGISTER;                        -- force service re-registration
SELECT NAME FROM V$SERVICES;
SELECT ENDPOINT FROM V$LISTENER_NETWORK;
```

---

## 🛠️ Essential V$ and DBA Views

| View | Shows |
|---|---|
| `V$INSTANCE` | Instance name, status, startup time |
| `V$DATABASE` | DB name, log mode, platform |
| `V$SESSION` | Active sessions |
| `V$PROCESS` | OS processes for Oracle |
| `V$LOG` | Online redo log groups |
| `V$LOGFILE` | Physical redo log files |
| `V$ARCHIVED_LOG` | Archived log history |
| `V$DATAFILE` | Datafiles — live status |
| `V$TABLESPACE` | Tablespaces — live |
| `V$PARAMETER` | All instance parameters |
| `V$PWFILE_USERS` | Users with SYSDBA/SYSOPER |
| `V$DIAG_INFO` | ADR paths |
| `DBA_USERS` | All database users |
| `DBA_TABLESPACES` | All tablespaces |
| `DBA_DATA_FILES` | All datafiles |
| `DBA_FREE_SPACE` | Free extents in tablespaces |
| `DBA_SEGMENTS` | All objects and their size |
| `DBA_SYS_PRIVS` | Granted system privileges |
| `DBA_TAB_PRIVS` | Granted object privileges |
| `DBA_COL_PRIVS` | Column-level privileges |
| `DBA_ROLE_PRIVS` | Roles granted to users |
| `DBA_ROLES` | All roles |
| `DBA_PROFILES` | Profile definitions |
| `DBA_TS_QUOTAS` | Tablespace quotas per user |

---

## 🔧 Linux Shell Quick Hits

```bash
export ORACLE_SID=ORCL
export ORACLE_HOME=/u01/app/oracle/product/19.3.0/dbhome_1
export PATH=$ORACLE_HOME/bin:$PATH

ps -ef | grep pmon                   # check if instance is running
ps -ef | grep tnslsnr                # check if listener is running
id oracle                            # check oracle user's groups
cat /etc/oratab                      # registered instances

# File locations
$ORACLE_HOME/dbs/orapwORCL           # password file
$ORACLE_HOME/dbs/initORCL.ora        # PFILE (text init)
$ORACLE_HOME/dbs/spfileORCL.ora      # SPFILE (binary init)
$ORACLE_HOME/network/admin/          # listener.ora, tnsnames.ora, sqlnet.ora
$ORACLE_BASE/oradata/ORCL/           # datafiles (.dbf)
$ORACLE_BASE/fast_recovery_area/     # FRA (archived logs, backups)
```
