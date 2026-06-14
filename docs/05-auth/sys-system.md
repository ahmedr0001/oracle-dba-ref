---
tags: [authentication, sys, system]
---

# SYS & SYSTEM Accounts

## The Two Built-in Superusers

| Attribute | SYS | SYSTEM |
|---|---|---|
| **Role** | Ultimate DB owner | Secondary admin |
| **Owns** | All data dictionary (X$, V$, DBA_*) | Additional tools (DBMS_*, Oracle tools) |
| **Connect as** | Must use `AS SYSDBA` or `AS SYSOPER` | Normal connect |
| **Default password** | Set during install (`change_on_install`) | Set during install (`manager`) |
| **Can create DB** | ✅ Yes | ❌ No |
| **Can drop DB** | ✅ Yes | ❌ No |
| **Profile** | Usually `DEFAULT` | Usually `DEFAULT` |

!!! danger "Never use SYS for normal DBA work"
    All standard DBA tasks should be done as SYSTEM or a named DBA account. SYS is needed only for startup, shutdown, and structural operations.

---

## Connect as SYS

```sql
-- From Linux OS (requires being in dba OS group)
sqlplus / as sysdba

-- With password
sqlplus sys/oracle as sysdba

-- From remote / through listener
sqlplus sys/oracle@ORCL as sysdba

-- SYSOPER: limited admin (startup/shutdown but NO data access)
sqlplus sys/oracle as sysoper
```

---

## SYSDBA vs SYSOPER Privileges

| Action | SYSDBA | SYSOPER |
|---|---|---|
| STARTUP / SHUTDOWN | ✅ | ✅ |
| ALTER DATABASE OPEN | ✅ | ✅ |
| ALTER DATABASE MOUNT | ✅ | ✅ |
| ARCHIVELOG / NOARCHIVELOG | ✅ | ✅ |
| RESTRICTED SESSION | ✅ | ✅ |
| Recover database | ✅ | ✅ (no UNTIL) |
| CREATE DATABASE | ✅ | ❌ |
| DROP DATABASE | ✅ | ❌ |
| Query any schema data | ✅ | ❌ |

---

## Reset SYS/SYSTEM Password

```sql
-- Connect as SYSDBA first, then:
ALTER USER sys    IDENTIFIED BY NewSysPass;
ALTER USER system IDENTIFIED BY NewSysPass;
```

Or from Linux OS (without knowing current password):
```bash
# As oracle OS user
sqlplus / as sysdba
SQL> ALTER USER sys IDENTIFIED BY oracle;
```

---

## Verify Who You Are

```sql
SELECT USER FROM DUAL;                  -- current schema
SHOW USER;                              -- SQL*Plus shortcut

SELECT SYS_CONTEXT('USERENV','SESSION_USER')    AS SESSION_USER,
       SYS_CONTEXT('USERENV','CURRENT_USER')    AS CURRENT_USER,
       SYS_CONTEXT('USERENV','AUTHENTICATION_TYPE') AS AUTH_TYPE
FROM DUAL;
```
