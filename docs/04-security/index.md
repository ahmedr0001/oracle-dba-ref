---
tags: [security]
---

# 🔐 Security & Privileges

Controlling exactly what users are allowed to do.

```
Privilege Types
───────────────
SYSTEM PRIVILEGE  → right to perform an action (CREATE TABLE, CREATE SESSION)
OBJECT PRIVILEGE  → right to act on a specific object (SELECT ON hr.employees)
ROLE              → named bundle of privileges → granted to users
PROFILE           → resource & password policy → assigned to users
```

| Topic | What You'll Learn |
|---|---|
| [System & Object Privileges](privileges.md) | GRANT / REVOKE, WITH GRANT OPTION |
| [Role Administration](roles.md) | CREATE ROLE, bundle privileges, assign to users |
| [User Profiles](profiles.md) | Password policy, session limits, failed login limits |
