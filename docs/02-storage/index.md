---
tags: [storage]
---

# 💾 Storage Management

How Oracle maps logical containers (Tablespaces) to physical files (Datafiles) on disk.

```
Oracle Storage Hierarchy
────────────────────────
DATABASE
 └── TABLESPACE  (logical — e.g. USERS, SYSTEM, SYSAUX)
      └── DATAFILE (.dbf file on disk)
           └── SEGMENT (table, index, LOB…)
                └── EXTENT (contiguous blocks)
                     └── BLOCK (smallest unit, default 8KB)
```

| Topic | What You'll Learn |
|---|---|
| [Tablespace Admin](tablespaces.md) | CREATE / ALTER / DROP tablespace |
| [Datafile Management](datafiles.md) | ADD / RESIZE / AUTO-EXTEND datafiles |
| [Storage Views](storage-views.md) | DBA_TABLESPACES, DBA_DATA_FILES, V$DATAFILE |
