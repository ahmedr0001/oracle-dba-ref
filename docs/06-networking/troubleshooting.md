---
tags: [networking, troubleshooting, ora-12541, hosts-file]
---

# Network Troubleshooting

## Error Quick Reference

| Error | Meaning | First Thing to Check |
|---|---|---|
| `ORA-12541: No listener` | Listener not running or wrong port | `lsnrctl status` |
| `ORA-12514: listener does not know of service` | Service not registered | Dynamic reg? Try static. `lsnrctl services` |
| `ORA-12505: listener does not currently know of SID` | SID not registered | Use SERVICE_NAME not SID, or add static entry |
| `ORA-12543: destination host unreachable` | Network/firewall issue | `ping hostname`, check firewall |
| `ORA-12154: TNS could not resolve alias` | Alias not in tnsnames.ora | Check TNS_ADMIN, check tnsnames.ora syntax |
| `ORA-01017: invalid username/password` | Wrong credentials | Check username/password, check EXPIRED status |
| `ORA-28000: account is locked` | Too many failed logins | `ALTER USER … ACCOUNT UNLOCK` |
| `ORA-12170: Connect timeout occurred` | Slow network or firewall dropping | Check port 1521 on firewall |

---

## Diagnostic Checklist (in order)

```bash
# 1. Is the listener process running?
ps -ef | grep tnslsnr
lsnrctl status

# 2. Is it listening on the right port?
netstat -tlnp | grep 1521
ss -tlnp | grep 1521

# 3. Can you reach the host?
ping dbserver.local
telnet dbserver.local 1521      # should connect (Ctrl+] then quit)
nc -vz dbserver.local 1521      # alternative to telnet

# 4. Does the alias resolve?
tnsping ORCL

# 5. Is the DB open?
sqlplus / as sysdba
SQL> SELECT STATUS FROM V$INSTANCE;

# 6. Is the service registered?
lsnrctl services
```

---

## The /etc/hosts Trap (Most Common Lab Issue)

### The Problem

When Linux hostname changes (or in VirtualBox with NAT + Bridged adapters), the Listener binds to the **old hostname** or **wrong IP**. Because `listener.ora` uses `HOST=hostname`, and that hostname now resolves to a different IP in `/etc/hosts`, connections silently fail.

```bash
# See what hostname resolves to:
hostname
hostname -f
cat /etc/hosts

# Listener log will show it tried to bind to wrong address:
tail -50 $ORACLE_BASE/diag/tnslsnr/$(hostname)/listener/trace/listener.log
```

### Fix: Update /etc/hosts

```bash
# As root:
vi /etc/hosts

# Make sure your line looks like:
# <server_IP>   <hostname>  <hostname.domain>
# Example:
192.168.56.101  dbserver  dbserver.local

# Then restart listener:
lsnrctl stop
lsnrctl start
lsnrctl status    # verify it shows the correct HOST
```

---

## VirtualBox NAT + Bridged Adapter Issue

### The Problem

VirtualBox VMs often have two network adapters:
- `eth0` → NAT (10.0.2.15) — internal VirtualBox network
- `eth1` → Bridged (192.168.1.x) — your real network

The Listener binds to whichever IP `/etc/hosts` maps the hostname to.
If it binds to the **NAT IP (10.0.2.x)**, external connections cannot reach it.

```bash
# Check all IPs:
ip addr show
ifconfig -a

# Check what the hostname resolves to:
nslookup $(hostname)
getent hosts $(hostname)
```

### Fix

```bash
# 1. Find your bridged IP (the one on your real network)
ip addr show eth1   # or enp0s8 — whatever the bridged adapter is

# 2. Edit /etc/hosts to point hostname at the bridged IP
sudo vi /etc/hosts
# Change: 10.0.2.15   dbserver
# To:     192.168.1.x  dbserver

# 3. Restart listener
lsnrctl stop && lsnrctl start

# 4. Update tnsnames.ora on your client with the bridged IP
```

---

## listener.ora HOST Mismatch

```bash
# Check what HOST is set to in listener.ora:
grep -i host $ORACLE_HOME/network/admin/listener.ora

# If it says HOST=old_hostname or wrong IP, edit and fix:
vi $ORACLE_HOME/network/admin/listener.ora
# Change HOST to: your current IP address or correct hostname

lsnrctl reload   # or stop+start
lsnrctl status   # verify the endpoint IP is correct
```

---

## Enable Listener Logging & Tracing

```bash
# Turn on detailed tracing (useful for diagnosing connection handshake issues)
lsnrctl
LSNRCTL> set log_status on
LSNRCTL> set trc_level support     # support = most verbose
LSNRCTL> set trc_file listener_trace
LSNRCTL> reload
LSNRCTL> exit

# Then try the connection, and check:
ls $ORACLE_BASE/diag/tnslsnr/$(hostname)/listener/trace/
```

---

## Force Service Registration

```sql
-- If service is not showing in lsnrctl services,
-- force PMON to re-register immediately:
ALTER SYSTEM REGISTER;

-- Then check:
-- lsnrctl services
```

---

## Firewall — Open Port 1521 (Linux)

```bash
# firewalld (RHEL/CentOS 7+):
firewall-cmd --permanent --add-port=1521/tcp
firewall-cmd --reload

# iptables (older):
iptables -A INPUT -p tcp --dport 1521 -j ACCEPT
service iptables save

# Verify port is open:
firewall-cmd --list-ports
```
