---
tags: [home]
hide:
  - toc
---

<div class="hero-banner">
<h1>⚡ Oracle DBA1 Reference</h1>
<p>Every command, view, and concept — categorized, with real examples and use cases.</p>
</div>

<div class="card-grid">

<a class="card" href="01-architecture/">
<div class="card-icon">🏗️</div>
<h3>1 · Architecture & Diagnostics</h3>
<p>Startup/Shutdown, Archive Logging, Alert Log & ADR</p>
</a>

<a class="card" href="02-storage/">
<div class="card-icon">💾</div>
<h3>2 · Storage Management</h3>
<p>Tablespaces, Datafiles, Auto-Extend, Storage Views</p>
</a>

<a class="card" href="03-users/">
<div class="card-icon">👤</div>
<h3>3 · User Administration</h3>
<p>Create, Alter, Drop users, Quotas, Default Tablespaces</p>
</a>

<a class="card" href="04-security/">
<div class="card-icon">🔐</div>
<h3>4 · Security & Privileges</h3>
<p>System Privileges, Object Privileges, Roles, Profiles</p>
</a>

<a class="card" href="05-auth/">
<div class="card-icon">🔑</div>
<h3>5 · Advanced Authentication</h3>
<p>SYS/SYSTEM, OS Auth, SYSDBA, Password File</p>
</a>

<a class="card" href="06-networking/">
<div class="card-icon">🌐</div>
<h3>6 · Oracle Networking</h3>
<p>Listener, TNS, tnsnames.ora, Troubleshooting</p>
</a>

<a class="card" href="quick-reference/">
<div class="card-icon">⚡</div>
<h3>Quick Reference</h3>
<p>All essential commands on one page</p>
</a>

</div>

---

## How to Use This Site

- Use the **top tabs** to navigate between major topics
- Use **Search** (`/` or `S`) to find any command instantly
- Every code block has a **copy button** — hover to reveal it
- `-- annotation` comments explain what each line does

!!! tip "Connect to SQL*Plus"
    ```sql
    -- As DBA (local OS auth):
    sqlplus / as sysdba

    -- As specific user:
    sqlplus hr/hr@ORCL

    -- Connect to a different user while inside SQL*Plus:
    CONNECT sys/oracle AS SYSDBA
    ```
