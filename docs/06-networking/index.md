---
tags: [networking]
---

# 🌐 Oracle Networking

How clients connect to the Oracle database over a network.

```
Client App
    │
    │  TCP/IP (port 1521)
    ▼
 LISTENER  ←── listener.ora  (what to listen on)
    │
    │  hands off to Oracle process
    ▼
 DATABASE  ←── tnsnames.ora  (client-side: where to connect)
```

| Topic | What You'll Learn |
|---|---|
| [The Listener](listener.md) | lsnrctl commands, listener.ora, status checks |
| [TNS Configuration](tns-config.md) | tnsnames.ora structure, tnsping, service names |
| [Troubleshooting](troubleshooting.md) | ORA-12541, /etc/hosts, NAT/Bridged, common fixes |

---

## Local vs Network Connection

| Type | Connection String | Goes Through Listener? | Needs Password File? |
|---|---|---|---|
| **Local / OS auth** | `sqlplus / as sysdba` | ❌ No | ❌ No |
| **Local with password** | `sqlplus sys/pass as sysdba` | ❌ No (bequeath) | ❌ No |
| **Network** | `sqlplus user/pass@ORCL` | ✅ Yes | ✅ For SYSDBA |
| **Network full string** | `sqlplus user/pass@//host:1521/ORCL` | ✅ Yes | ✅ For SYSDBA |
