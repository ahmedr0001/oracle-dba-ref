---
tags: [security, profiles, password-policy]
---

# User Profiles

## What Is a Profile?

A **Profile** is a named set of resource limits and password policies assigned to users.
Every user has exactly one profile (default: `DEFAULT`).

```
Profile controls:
  Password Policy   → expiry, history, complexity, lockout
  Resource Limits   → CPU, sessions, idle time (requires RESOURCE_LIMIT=TRUE)
```

---

## The DEFAULT Profile

```sql
-- See the DEFAULT profile settings
SELECT RESOURCE_NAME, LIMIT
FROM DBA_PROFILES
WHERE PROFILE = 'DEFAULT'
ORDER BY RESOURCE_TYPE, RESOURCE_NAME;
```

---

## Create a Profile

```sql
CREATE PROFILE developer_profile LIMIT
  -- ── Password Policy ──────────────────────────────
  FAILED_LOGIN_ATTEMPTS   5          -- lock after 5 wrong passwords
  PASSWORD_LOCK_TIME      1/24       -- lock for 1 hour (fraction of a day)
  PASSWORD_LIFE_TIME      90         -- password expires after 90 days
  PASSWORD_GRACE_TIME     7          -- 7-day grace period before hard lock
  PASSWORD_REUSE_TIME     365        -- can't reuse password for 365 days
  PASSWORD_REUSE_MAX      10         -- can't reuse last 10 passwords
  PASSWORD_VERIFY_FUNCTION ora12c_strong_verify_function  -- complexity check

  -- ── Resource Limits (need RESOURCE_LIMIT=TRUE) ───
  SESSIONS_PER_USER       3          -- max 3 simultaneous sessions
  CPU_PER_SESSION         UNLIMITED
  CPU_PER_CALL            UNLIMITED
  CONNECT_TIME            480        -- max 8 hours per session (minutes)
  IDLE_TIME               30         -- disconnect after 30 min idle
  LOGICAL_READS_PER_SESSION UNLIMITED;
```

---

## Common Profile Parameters

=== "Password Parameters"
    | Parameter | Description | Common Value |
    |---|---|---|
    | `FAILED_LOGIN_ATTEMPTS` | Failed logins before lockout | 5–10 |
    | `PASSWORD_LOCK_TIME` | How long account stays locked | `1/24` (1 hour) or `UNLIMITED` |
    | `PASSWORD_LIFE_TIME` | Days until password expires | 90 or 180 |
    | `PASSWORD_GRACE_TIME` | Days of grace after expiry | 7 |
    | `PASSWORD_REUSE_TIME` | Days before password can be reused | 365 |
    | `PASSWORD_REUSE_MAX` | Number of unique passwords before reuse | 10 |
    | `PASSWORD_VERIFY_FUNCTION` | PL/SQL function to enforce complexity | `ora12c_strong_verify_function` |

=== "Resource Parameters"
    | Parameter | Description |
    |---|---|
    | `SESSIONS_PER_USER` | Max concurrent sessions |
    | `CPU_PER_SESSION` | CPU time per session (hundredths of seconds) |
    | `CPU_PER_CALL` | CPU time per SQL call |
    | `CONNECT_TIME` | Max session duration (minutes) |
    | `IDLE_TIME` | Max idle time (minutes) before disconnect |
    | `LOGICAL_READS_PER_SESSION` | Max block reads per session |

---

## Enable Resource Limits

```sql
-- Resource limits are OFF by default. Enable them:
ALTER SYSTEM SET RESOURCE_LIMIT = TRUE SCOPE = BOTH;

-- Check current setting
SHOW PARAMETER RESOURCE_LIMIT;
```

---

## Assign Profile to User

```sql
-- Assign on create
CREATE USER sara IDENTIFIED BY pass DEFAULT TABLESPACE ts_app;
ALTER USER sara PROFILE developer_profile;

-- Or at create time
CREATE USER sara
    IDENTIFIED BY pass
    PROFILE developer_profile;
```

---

## Alter & Drop Profile

```sql
-- Change a specific limit in an existing profile
ALTER PROFILE developer_profile LIMIT
    PASSWORD_LIFE_TIME 60
    FAILED_LOGIN_ATTEMPTS 3;

-- Reset a parameter back to DEFAULT
ALTER PROFILE developer_profile LIMIT
    IDLE_TIME DEFAULT;

-- Drop profile (reassigns its users to DEFAULT profile)
DROP PROFILE developer_profile;

-- Drop profile AND all users get DEFAULT (CASCADE not needed but available)
DROP PROFILE developer_profile CASCADE;
```

---

## Check Profiles

```sql
-- All profiles and limits
SELECT PROFILE, RESOURCE_NAME, RESOURCE_TYPE, LIMIT
FROM DBA_PROFILES
ORDER BY PROFILE, RESOURCE_TYPE, RESOURCE_NAME;

-- Which users are on which profile
SELECT USERNAME, PROFILE, ACCOUNT_STATUS, EXPIRY_DATE
FROM DBA_USERS
ORDER BY PROFILE, USERNAME;

-- Available built-in password verify functions
SELECT OBJECT_NAME FROM DBA_OBJECTS
WHERE OBJECT_TYPE = 'FUNCTION'
  AND OWNER = 'SYS'
  AND OBJECT_NAME LIKE '%VERIFY%';
```

---

## Manually Unlock a Locked Account

```sql
-- Unlock without resetting password
ALTER USER ahmed ACCOUNT UNLOCK;

-- Unlock and reset password at same time
ALTER USER ahmed IDENTIFIED BY NewPass1 ACCOUNT UNLOCK;
```
