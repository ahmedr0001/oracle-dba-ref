---
tags: [architecture, adr, alertlog, diagnostics]
---

# Alert Log & ADR

## What Is the ADR?

The **Automatic Diagnostic Repository (ADR)** is Oracle's unified fault-diagnosability infrastructure — a directory tree that stores all diagnostic data: alert log, trace files, core dumps, incident packages.

```
ADR_BASE/
└── diag/
    └── rdbms/
        └── <db_name>/        ← database name (lowercase)
            └── <instance>/   ← instance name (SID)
                ├── alert/    ← alert_<SID>.log  ← THE main log
                ├── trace/    ← background process trace files
                ├── incident/ ← critical error dumps
                └── cdump/    ← core dumps
```

---

## Find the ADR Path

```sql
-- Method 1: Check the parameter (ADR base directory)
SHOW PARAMETER DIAGNOSTIC_DEST;

-- Or query directly
SELECT VALUE FROM V$PARAMETER WHERE NAME = 'diagnostic_dest';

-- Method 2: V$DIAG_INFO — shows all ADR paths
SELECT NAME, VALUE FROM V$DIAG_INFO;
```

**Key rows from `V$DIAG_INFO`:**

| NAME | VALUE example |
|---|---|
| `ADR Base` | `/u01/app/oracle` |
| `ADR Home` | `/u01/app/oracle/diag/rdbms/orcl/ORCL` |
| `Diag Alert` | `…/alert` ← alert log dir |
| `Diag Trace` | `…/trace` ← trace files dir |

---

## Find & Read the Alert Log

```bash
# Build the path from the query results above, then:
# Modern path (Oracle 11g+)
tail -f /u01/app/oracle/diag/rdbms/orcl/ORCL/alert/log.xml

# Legacy plain-text path (still generated in parallel)
tail -f /u01/app/oracle/diag/rdbms/orcl/ORCL/trace/alert_ORCL.log

# Search for ORA- errors only
grep "ORA-" /u01/app/oracle/diag/rdbms/orcl/ORCL/trace/alert_ORCL.log

# Last 100 lines
tail -100 /u01/app/oracle/diag/rdbms/orcl/ORCL/trace/alert_ORCL.log
```

!!! tip "Plain text is easier"
    The modern `log.xml` is XML-formatted. For quick reading, use the plain-text `alert_<SID>.log` in the `trace/` directory — same content, human-readable.

---

## ADRCI — ADR Command Interface

`adrci` is Oracle's command-line tool for the ADR (run from Linux shell as `oracle`):

```bash
# Launch ADRCI
adrci

# Inside ADRCI:
ADRCI> show homes                    -- list all ADR homes
ADRCI> set home diag/rdbms/orcl/ORCL
ADRCI> show alert                    -- display alert log
ADRCI> show alert -tail 50           -- last 50 lines
ADRCI> show alert -term              -- stream to terminal
ADRCI> show incident                 -- list critical incidents
ADRCI> show problem                  -- list problems (grouped incidents)
ADRCI> ips create package problem 1  -- create support package for problem #1
ADRCI> exit
```

---

## Useful Diagnostic Queries

```sql
-- Alert log via SQL (11gR2+): recent entries
SELECT ORIGINATING_TIMESTAMP, MESSAGE_TEXT
FROM   V$DIAG_ALERT_EXT
WHERE  MESSAGE_TEXT LIKE '%ORA-%'
ORDER  BY ORIGINATING_TIMESTAMP DESC
FETCH  FIRST 50 ROWS ONLY;

-- All active background trace files
SELECT * FROM V$DIAG_TRACE_FILE
WHERE  CHANGE_TIME > SYSDATE - 1   -- last 24 hours
ORDER  BY CHANGE_TIME DESC;

-- Instance alert log location shortcut
SELECT VALUE FROM V$DIAG_INFO WHERE NAME = 'Diag Alert';
```

---

## Legacy Path (Pre-11g or fallback)

```sql
-- Old parameter — still works and shows the trace directory
SHOW PARAMETER BACKGROUND_DUMP_DEST;
-- Alert log was at: <BACKGROUND_DUMP_DEST>/alert_<SID>.log
```

---

## What to Look For in the Alert Log

| Pattern | Meaning |
|---|---|
| `ORA-00600` | Internal Oracle error — critical, call Oracle Support |
| `ORA-07445` | OS-level process crash |
| `ORA-01555` | Snapshot too old (UNDO issues) |
| `ORA-04031` | Shared pool out of memory |
| `Checkpoint not complete` | Redo logs switching too fast — add log groups |
| `Thread 1 advanced to log sequence` | Normal log switch (informational) |
| `ALTER DATABASE OPEN` | Database was opened — useful for audit trail |
