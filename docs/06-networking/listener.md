---
tags: [networking, listener, lsnrctl]
---

# The Oracle Listener

## What Is the Listener?

The **Listener** (`tnslsnr`) is a background process that:

1. Waits on a TCP port (default **1521**) for incoming connection requests
2. Reads `listener.ora` to know what services to advertise
3. Hands off the connection to the appropriate Oracle instance

Without the Listener running, **no remote connections can reach the database**.

---

## lsnrctl — Listener Control Utility

Run all `lsnrctl` commands from the Linux shell as the `oracle` user:

```bash
# ── Status ───────────────────────────────────────────────
lsnrctl status              # full status: port, services, version
lsnrctl status LISTENER     # explicit (if you have multiple listeners)

# ── Start / Stop / Reload ────────────────────────────────
lsnrctl start               # start the default listener
lsnrctl stop                # stop gracefully
lsnrctl reload              # reload listener.ora without full restart

# ── Services registered with the listener ────────────────
lsnrctl services            # list all services and instances
lsnrctl services LISTENER   # explicit listener name

# ── Interactive mode ─────────────────────────────────────
lsnrctl
LSNRCTL> status
LSNRCTL> start
LSNRCTL> stop
LSNRCTL> set log_status on
LSNRCTL> exit
```

---

## listener.ora — Listener Configuration File

**Location:** `$ORACLE_HOME/network/admin/listener.ora`

```bash
# View and edit it:
cat $ORACLE_HOME/network/admin/listener.ora
vi  $ORACLE_HOME/network/admin/listener.ora
```

### Minimal listener.ora

```
LISTENER =
  (DESCRIPTION_LIST =
    (DESCRIPTION =
      (ADDRESS = (PROTOCOL = TCP)(HOST = dbserver.local)(PORT = 1521))
      (ADDRESS = (PROTOCOL = IPC)(KEY = EXTPROC1521))
    )
  )
```

### With Static Registration (explicit service)

```
LISTENER =
  (DESCRIPTION_LIST =
    (DESCRIPTION =
      (ADDRESS = (PROTOCOL = TCP)(HOST = dbserver.local)(PORT = 1521))
    )
  )

SID_LIST_LISTENER =
  (SID_LIST =
    (SID_DESC =
      (GLOBAL_DBNAME = ORCL)
      (ORACLE_HOME   = /u01/app/oracle/product/19.3.0/dbhome_1)
      (SID_NAME      = ORCL)
    )
  )
```

!!! info "Dynamic vs Static Registration"
    By default Oracle uses **dynamic registration** — the PMON background process registers the DB with the listener automatically when it starts. Static registration is needed when the DB is in NOMOUNT/MOUNT state (e.g. RMAN restore).

---

## Check Listener Log

```bash
# Listener log location
ls $ORACLE_BASE/diag/tnslsnr/$(hostname)/listener/trace/

# Tail the listener log
tail -f $ORACLE_BASE/diag/tnslsnr/$(hostname)/listener/trace/listener.log

# Or with ADRCI:
adrci
ADRCI> set home diag/tnslsnr/hostname/listener
ADRCI> show alert -tail 30
```

---

## Useful SQL — Services Registered

```sql
-- Services the DB is advertising to the listener
SELECT NAME, NETWORK_NAME, CREATION_DATE
FROM   V$SERVICES
ORDER  BY NAME;

-- Listener endpoints (from inside the DB)
SELECT ENDPOINT FROM V$LISTENER_NETWORK;

-- Check if listener registered (from DB)
SELECT STATUS FROM V$INSTANCE;   -- OPEN = DB is up; listener may still be down
```

---

## Auto-Start Listener on Boot

```bash
# Oracle provides dbstart/dbshut scripts
# Edit /etc/oratab first:
cat /etc/oratab
# ORCL:/u01/app/oracle/product/19.3.0/dbhome_1:Y   ← Y = auto start

# dbstart also starts the listener if ORACLE_HOME_LISTNER is set
# In /etc/rc.d/rc.local (or a systemd service):
su - oracle -c "lsnrctl start"
su - oracle -c "dbstart $ORACLE_HOME"
```
