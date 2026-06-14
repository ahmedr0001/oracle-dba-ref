---
tags: [networking, tns, tnsnames, tnsping]
---

# TNS Configuration

## What Is TNS?

**Transparent Network Substrate (TNS)** is Oracle's network protocol layer.
`tnsnames.ora` is the client-side "phone book" — it maps a short **alias** (connect identifier) to the full network address of a database.

```
sqlplus hr/hr@ORCL
                ▲
                └─ alias defined in tnsnames.ora
```

---

## tnsnames.ora Location

```bash
# Standard location (client and server both):
$ORACLE_HOME/network/admin/tnsnames.ora

# Check which file is actually being used:
tnsping ORCL   # look at the "Used TNSNAMES adapter" line in output

# Other search locations (in order):
# 1. TNS_ADMIN environment variable (if set)
# 2. $ORACLE_HOME/network/admin/
# 3. /etc/  (some platforms)
```

---

## tnsnames.ora Structure

```
# Syntax template:
ALIAS_NAME =
  (DESCRIPTION =
    (ADDRESS =
      (PROTOCOL = TCP)
      (HOST     = <hostname or IP>)
      (PORT     = 1521)
    )
    (CONNECT_DATA =
      (SERVICE_NAME = <service_name>)
      -- OR --
      (SID          = <SID>)
    )
  )
```

### Real Examples

```
# Connect by SERVICE_NAME (preferred — modern)
ORCL =
  (DESCRIPTION =
    (ADDRESS = (PROTOCOL = TCP)(HOST = 192.168.1.100)(PORT = 1521))
    (CONNECT_DATA =
      (SERVICE_NAME = ORCL)
    )
  )

# Connect by SID (legacy)
ORCL_SID =
  (DESCRIPTION =
    (ADDRESS = (PROTOCOL = TCP)(HOST = dbserver.local)(PORT = 1521))
    (CONNECT_DATA =
      (SID = ORCL)
    )
  )

# Multiple addresses with failover
ORCL_HA =
  (DESCRIPTION =
    (FAILOVER = ON)
    (ADDRESS_LIST =
      (ADDRESS = (PROTOCOL = TCP)(HOST = db1.local)(PORT = 1521))
      (ADDRESS = (PROTOCOL = TCP)(HOST = db2.local)(PORT = 1521))
    )
    (CONNECT_DATA =
      (SERVICE_NAME = ORCL)
    )
  )
```

!!! tip "SERVICE_NAME vs SID"
    Always prefer `SERVICE_NAME` — it's the modern approach and supports load balancing. `SID` is the old way and refers directly to the instance.

---

## Check Service Name

```sql
-- From inside the database:
SELECT VALUE FROM V$PARAMETER WHERE NAME = 'service_names';
SHOW PARAMETER SERVICE_NAMES;

-- Or:
SELECT NAME FROM V$DATABASE;         -- DB name
SELECT INSTANCE_NAME FROM V$INSTANCE; -- SID
```

---

## tnsping — Test the TNS Alias

```bash
# Test if alias resolves and listener responds
tnsping ORCL

# Test with explicit count
tnsping ORCL 3

# Expected success output:
# Used TNSNAMES adapter to resolve the alias
# Attempting to contact (DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)...))
# OK (10 msec)

# Common failures:
# TNS-03505: Failed to resolve name       → alias not found in tnsnames.ora
# TNS-12541: No listener                  → listener not running on that host:port
# TNS-12543: Destination host unreachable → network/firewall issue
```

!!! warning "tnsping success ≠ DB is open"
    `tnsping` only proves the **listener** responded. The database itself could still be in MOUNT or SHUTDOWN state.

---

## Easy Connect (No tnsnames.ora Needed)

```bash
# sqlplus user/pass@//host:port/service
sqlplus hr/hr@//192.168.1.100:1521/ORCL

# Short form (default port 1521):
sqlplus hr/hr@//192.168.1.100/ORCL

# With protocol:
sqlplus hr/hr@"tcp://192.168.1.100:1521/ORCL"
```

---

## sqlnet.ora — Additional Client Settings

**Location:** `$ORACLE_HOME/network/admin/sqlnet.ora`

```
# Common sqlnet.ora settings:

# Set TNS name resolution method order
NAMES.DIRECTORY_PATH = (TNSNAMES, EZCONNECT, LDAP)

# Client timeout (seconds):
SQLNET.EXPIRE_TIME = 10

# Encryption (Oracle Advanced Security):
SQLNET.ENCRYPTION_CLIENT = REQUIRED
SQLNET.ENCRYPTION_TYPES_CLIENT = (AES256)

# Logging / tracing (for debugging):
TRACE_LEVEL_CLIENT = SUPPORT
TRACE_FILE_CLIENT  = sqlnet_client
TRACE_DIRECTORY_CLIENT = /tmp
```

---

## Environment Variables That Affect TNS

```bash
# Override tnsnames.ora location
export TNS_ADMIN=/custom/network/admin

# Set default SID for local connections
export ORACLE_SID=ORCL

# Verify current settings
env | grep -E "ORACLE|TNS"
```
