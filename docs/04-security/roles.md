---
tags: [security, roles]
---

# Role Administration

## What Is a Role?

A **Role** is a named container for privileges. Instead of granting 20 privileges to 50 users individually, you grant them to a role once and assign the role.

```
Privileges ──► ROLE ──► Users
                    └──► Other Roles
```

---

## Built-in Oracle Roles

| Role | Contains |
|---|---|
| `CONNECT` | CREATE SESSION (historically more, now just this) |
| `RESOURCE` | CREATE TABLE, CREATE SEQUENCE, CREATE PROCEDURE, etc. |
| `DBA` | Most system privileges — full database admin |
| `SELECT_CATALOG_ROLE` | SELECT on all data dictionary views |
| `EXP_FULL_DATABASE` | Privileges needed for full export |
| `IMP_FULL_DATABASE` | Privileges needed for full import |

!!! tip "Avoid granting DBA to normal users"
    `DBA` is essentially superuser. Grant specific privileges or create custom roles instead.

---

## Create & Manage Roles

```sql
-- Create a simple role (no authentication)
CREATE ROLE developer_role;

-- Create a role with password (user must SET ROLE with password to activate)
CREATE ROLE secure_role IDENTIFIED BY RolePass1;

-- Grant system privileges to the role
GRANT CREATE SESSION, CREATE TABLE, CREATE VIEW,
      CREATE SEQUENCE, CREATE PROCEDURE
  TO developer_role;

-- Grant object privileges to the role
GRANT SELECT, INSERT, UPDATE ON hr.employees  TO developer_role;
GRANT SELECT              ON hr.departments   TO developer_role;

-- Grant the role to users
GRANT developer_role TO ahmed;
GRANT developer_role TO sara;
GRANT developer_role TO PUBLIC;  -- all users

-- Grant a role to another role (role nesting)
GRANT developer_role TO senior_developer_role;

-- Revoke role from user
REVOKE developer_role FROM ahmed;

-- Drop role
DROP ROLE developer_role;
```

---

## Alter a Role

```sql
-- Add password to existing passwordless role
ALTER ROLE developer_role IDENTIFIED BY NewPass1;

-- Remove password from role
ALTER ROLE developer_role NOT IDENTIFIED;
```

---

## Default Roles

```sql
-- By default, ALL roles granted to a user are active on login.
-- You can restrict which roles are active by default:

-- Only developer_role active by default
ALTER USER ahmed DEFAULT ROLE developer_role;

-- All roles active by default (the default behavior)
ALTER USER ahmed DEFAULT ROLE ALL;

-- No roles active by default (user must SET ROLE manually)
ALTER USER ahmed DEFAULT ROLE NONE;

-- Activate a role in the current session
SET ROLE developer_role;
SET ROLE secure_role IDENTIFIED BY RolePass1;
SET ROLE ALL;
SET ROLE NONE;
```

---

## Check Roles

```sql
-- All roles in the database
SELECT ROLE, AUTHENTICATION_TYPE FROM DBA_ROLES ORDER BY ROLE;

-- Roles granted to a user
SELECT GRANTED_ROLE, ADMIN_OPTION, DEFAULT_ROLE
FROM DBA_ROLE_PRIVS
WHERE GRANTEE = 'AHMED';

-- Privileges inside a role
SELECT PRIVILEGE, ADMIN_OPTION
FROM ROLE_SYS_PRIVS
WHERE ROLE = 'DEVELOPER_ROLE';

-- Object privs inside a role
SELECT ROLE, OWNER, TABLE_NAME, PRIVILEGE
FROM ROLE_TAB_PRIVS
WHERE ROLE = 'DEVELOPER_ROLE';

-- Active roles in current session
SELECT * FROM SESSION_ROLES;

-- Full privilege chain for a user (recursive via roles)
SELECT PRIVILEGE FROM SESSION_PRIVS;  -- what current user effectively has
```
