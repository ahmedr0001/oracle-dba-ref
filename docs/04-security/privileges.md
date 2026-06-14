---
tags: [security, privileges, grant, revoke]
---

# System & Object Privileges

## System Privileges

System privileges grant the right to perform a **type of action** across the whole database.

### Common System Privileges

| Privilege | Allows |
|---|---|
| `CREATE SESSION` | Connect to the database |
| `CREATE TABLE` | Create tables in own schema |
| `CREATE ANY TABLE` | Create tables in ANY schema |
| `CREATE VIEW` | Create views in own schema |
| `CREATE SEQUENCE` | Create sequences |
| `CREATE PROCEDURE` | Create stored procedures / functions |
| `CREATE TRIGGER` | Create triggers |
| `CREATE USER` | Create database users |
| `DROP USER` | Drop database users |
| `ALTER USER` | Modify user accounts |
| `CREATE TABLESPACE` | Create tablespaces |
| `DROP ANY TABLE` | Drop any table (very powerful) |
| `SELECT ANY TABLE` | Query any table |
| `UNLIMITED TABLESPACE` | No quota limits anywhere |
| `DBA` | Full DBA role (huge bundle) |
| `SYSDBA` | Full administrative power (not a regular privilege) |

---

### GRANT System Privileges

```sql
-- Basic: allow user to connect
GRANT CREATE SESSION TO ahmed;

-- Multiple privileges at once
GRANT CREATE SESSION, CREATE TABLE, CREATE VIEW, CREATE SEQUENCE
  TO ahmed;

-- WITH ADMIN OPTION: user can re-grant this privilege to others
GRANT CREATE TABLE TO ahmed WITH ADMIN OPTION;

-- Grant to a role
GRANT CREATE TABLE TO developer_role;

-- Grant to PUBLIC (all users — use sparingly)
GRANT CREATE SESSION TO PUBLIC;
```

---

### REVOKE System Privileges

```sql
-- Revoke specific privilege
REVOKE CREATE TABLE FROM ahmed;

-- Revoke multiple
REVOKE CREATE VIEW, CREATE SEQUENCE FROM ahmed;
```

!!! info "REVOKE does NOT cascade (system privileges)"
    If Ahmed was granted `CREATE TABLE WITH ADMIN OPTION` and re-granted it to Sara, revoking from Ahmed does NOT revoke from Sara.

---

## Object Privileges

Object privileges grant rights on a **specific object** owned by someone else.

### Common Object Privileges

| Privilege | Applies To |
|---|---|
| `SELECT` | Table, View, Sequence |
| `INSERT` | Table, View |
| `UPDATE` | Table, View (optionally specific columns) |
| `DELETE` | Table, View |
| `ALTER` | Table, Sequence |
| `EXECUTE` | Procedure, Function, Package |
| `REFERENCES` | Table (for foreign keys) |
| `INDEX` | Table (create index on it) |
| `ALL` | All applicable privileges on the object |

---

### GRANT Object Privileges

```sql
-- Allow ahmed to query hr's employees table
GRANT SELECT ON hr.employees TO ahmed;

-- Allow insert and update
GRANT INSERT, UPDATE ON hr.employees TO ahmed;

-- Allow update on specific columns only
GRANT UPDATE (salary, commission_pct) ON hr.employees TO ahmed;

-- Grant all object privileges
GRANT ALL ON hr.employees TO ahmed;

-- WITH GRANT OPTION: ahmed can re-grant to others
GRANT SELECT ON hr.employees TO ahmed WITH GRANT OPTION;

-- Grant to all users
GRANT SELECT ON hr.employees TO PUBLIC;

-- Grant EXECUTE on a procedure
GRANT EXECUTE ON hr.add_employee TO ahmed;
```

---

### REVOKE Object Privileges

```sql
REVOKE SELECT ON hr.employees FROM ahmed;
REVOKE ALL ON hr.employees FROM ahmed;
```

!!! warning "REVOKE cascades for object privileges"
    If Ahmed granted SELECT to Sara using `WITH GRANT OPTION`, revoking from Ahmed **also revokes from Sara**.

---

## Check Granted Privileges

```sql
-- System privileges granted to a user
SELECT GRANTEE, PRIVILEGE, ADMIN_OPTION
FROM DBA_SYS_PRIVS
WHERE GRANTEE = 'AHMED'
ORDER BY PRIVILEGE;

-- Object privileges granted TO a user
SELECT OWNER, TABLE_NAME, PRIVILEGE, GRANTABLE
FROM DBA_TAB_PRIVS
WHERE GRANTEE = 'AHMED';

-- Object privileges granted BY a user (as grantor)
SELECT GRANTEE, OWNER, TABLE_NAME, PRIVILEGE
FROM DBA_TAB_PRIVS
WHERE GRANTOR = 'HR';

-- Column-level privileges
SELECT GRANTEE, OWNER, TABLE_NAME, COLUMN_NAME, PRIVILEGE
FROM DBA_COL_PRIVS
WHERE GRANTEE = 'AHMED';

-- What the current session can do
SELECT * FROM SESSION_PRIVS;
SELECT * FROM SESSION_ROLES;
```
