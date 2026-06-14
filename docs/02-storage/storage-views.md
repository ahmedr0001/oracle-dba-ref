---
tags: [storage, views, data-dictionary]
---

# Storage Dictionary Views

## Quick Reference Map

| View | What It Shows |
|---|---|
| `DBA_TABLESPACES` | All tablespaces and their settings |
| `DBA_DATA_FILES` | Permanent datafiles (path, size, autoextend) |
| `DBA_TEMP_FILES` | Tempfiles |
| `DBA_FREE_SPACE` | Free extents inside tablespaces |
| `DBA_SEGMENTS` | All segments (tables, indexes) and which tablespace they're in |
| `DBA_EXTENTS` | Individual extents allocated to segments |
| `V$TABLESPACE` | Runtime view of tablespace info |
| `V$DATAFILE` | Runtime view of datafiles with status |
| `V$TEMPFILE` | Runtime view of tempfiles |

---

## DBA_TABLESPACES

```sql
-- All tablespaces and key attributes
SELECT
    TABLESPACE_NAME,
    BLOCK_SIZE,
    EXTENT_MANAGEMENT,   -- LOCAL or DICTIONARY
    SEGMENT_SPACE_MANAGEMENT, -- AUTO or MANUAL
    STATUS,              -- ONLINE, OFFLINE, READ ONLY
    CONTENTS,            -- PERMANENT, TEMPORARY, UNDO
    LOGGING              -- LOGGING or NOLOGGING
FROM DBA_TABLESPACES
ORDER BY TABLESPACE_NAME;
```

---

## DBA_DATA_FILES

```sql
-- Full picture of datafiles
SELECT
    TABLESPACE_NAME,
    FILE_NAME,
    ROUND(BYTES/1024/1024, 0)    AS CURRENT_MB,
    AUTOEXTENSIBLE               AS AUTOEXT,
    ROUND(MAXBYTES/1024/1024, 0) AS MAX_MB,
    STATUS
FROM DBA_DATA_FILES
ORDER BY TABLESPACE_NAME, FILE_ID;
```

---

## Free Space: How Full Is Each Tablespace?

```sql
-- Single query: total, used, free, % used
SELECT
    ts.TABLESPACE_NAME,
    ROUND(SUM(df.BYTES)/1024/1024, 0)         AS TOTAL_MB,
    ROUND(SUM(df.BYTES)/1024/1024, 0)
      - ROUND(NVL(SUM(fs.BYTES),0)/1024/1024,0) AS USED_MB,
    ROUND(NVL(SUM(fs.BYTES),0)/1024/1024, 0)  AS FREE_MB,
    ROUND(
      (1 - NVL(SUM(fs.BYTES),0)/SUM(df.BYTES)) * 100
    , 1)                                        AS PCT_USED
FROM
    DBA_TABLESPACES  ts
    JOIN DBA_DATA_FILES df ON ts.TABLESPACE_NAME = df.TABLESPACE_NAME
    LEFT JOIN DBA_FREE_SPACE fs ON ts.TABLESPACE_NAME = fs.TABLESPACE_NAME
GROUP BY ts.TABLESPACE_NAME
ORDER BY PCT_USED DESC NULLS LAST;
```

---

## DBA_SEGMENTS — Who Is Using the Space?

```sql
-- Top 20 largest objects in the database
SELECT
    OWNER,
    SEGMENT_NAME,
    SEGMENT_TYPE,
    TABLESPACE_NAME,
    ROUND(BYTES/1024/1024, 2) AS SIZE_MB
FROM DBA_SEGMENTS
ORDER BY BYTES DESC
FETCH FIRST 20 ROWS ONLY;

-- Total space used by each schema (user)
SELECT
    OWNER,
    ROUND(SUM(BYTES)/1024/1024, 2) AS TOTAL_MB
FROM DBA_SEGMENTS
GROUP BY OWNER
ORDER BY TOTAL_MB DESC;
```

---

## V$DATAFILE — Live Status

```sql
-- Real-time datafile status and size
SELECT
    FILE#,
    NAME,
    STATUS,
    ROUND(BYTES/1024/1024, 0) AS SIZE_MB,
    CHECKPOINT_CHANGE#,
    LAST_CHANGE#
FROM V$DATAFILE
ORDER BY FILE#;
```

---

## V$TABLESPACE — Live Tablespace

```sql
SELECT TS#, NAME, BIGFILE, FLASHBACK_ON
FROM V$TABLESPACE;
```

---

## Common Use-Cases

=== "Check before adding datafile"
    ```sql
    -- Is tablespace over 85% full?
    SELECT TABLESPACE_NAME,
           ROUND((1-SUM(FREE)/SUM(TOTAL))*100,1) AS PCT_USED
    FROM (
        SELECT TABLESPACE_NAME, BYTES TOTAL, 0 FREE FROM DBA_DATA_FILES
        UNION ALL
        SELECT TABLESPACE_NAME, 0, BYTES FROM DBA_FREE_SPACE
    )
    GROUP BY TABLESPACE_NAME
    HAVING ROUND((1-SUM(FREE)/SUM(TOTAL))*100,1) > 85;
    ```

=== "Find orphan large segments"
    ```sql
    -- Segments larger than 500MB
    SELECT OWNER, SEGMENT_NAME, SEGMENT_TYPE,
           ROUND(BYTES/1024/1024,0) AS MB
    FROM DBA_SEGMENTS
    WHERE BYTES > 500*1024*1024
    ORDER BY BYTES DESC;
    ```
