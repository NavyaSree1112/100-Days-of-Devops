# KodeKloud Engineer – Day 9: MariaDB Troubleshooting

## Objective
The Nautilus application was unable to connect to the database because the MariaDB service on the Database Server (`stdb01`) was down. The goal was to troubleshoot the issue, identify the root cause, fix it, and bring the MariaDB service back online.

---

# Theory

## What is MariaDB?

MariaDB is an open-source Relational Database Management System (RDBMS). It stores application data and is a drop-in replacement for MySQL. Applications use MariaDB to perform CRUD (Create, Read, Update, Delete) operations. If MariaDB stops running, applications cannot connect to the database, leading to service failures.

---

# Troubleshooting Method

Whenever any Linux service fails:

1. Login to the server.
2. Become the root user.
3. Check the service status.
4. Attempt to start the service.
5. Read the logs.
6. Identify the actual ERROR.
7. Fix the root cause.
8. Restart the service.
9. Verify the service status.
10. Enable the service if required.

Never guess the issue—always verify it through logs.

---

# Login to Database Server

From the Jump Host:

```bash
ssh peter@stdb01
```

Accept the SSH fingerprint:

```bash
yes
```

Enter the password.

Become root:

```bash
sudo su -
```

---

# Check MariaDB Status

```bash
systemctl status mariadb
```

Possible outputs:

Service running:

```text
Active: active (running)
```

Service stopped:

```text
Active: inactive (dead)
```

Service failed:

```text
Active: failed
```

---

# Start MariaDB

```bash
systemctl start mariadb
```

If successful:

```bash
systemctl enable mariadb
```

If it fails:

```text
Job for mariadb.service failed because the control process exited with error code.
```

Proceed to check logs.

---

# View Logs

```bash
journalctl -xeu mariadb.service
```

or

```bash
journalctl -u mariadb -n 100 --no-pager
```

or

```bash
tail -50 /var/log/mariadb/mariadb.log
```

The logs reveal the exact cause of the failure.

---

# Investigation Commands

Check whether the mysql user exists:

```bash
id mysql
```

Check permissions of the MySQL data directory:

```bash
ls -ld /var/lib/mysql
```

View database files:

```bash
ls -l /var/lib/mysql
```

Reset the failed state:

```bash
systemctl reset-failed mariadb
```

Remove an old socket file:

```bash
rm -f /var/lib/mysql/mysql.sock
```

Restart the service:

```bash
systemctl start mariadb
```

---

# Root Cause

The MariaDB log displayed:

```text
[ERROR] mariadbd:
Can't create/write to file '/run/mariadb/...'
```

This means MariaDB could not create its runtime socket or PID file because the runtime directory `/run/mariadb` was missing or had incorrect ownership/permissions.

---

# Fix

Create the runtime directory:

```bash
mkdir -p /run/mariadb
```

Assign ownership:

```bash
chown mysql:mysql /run/mariadb
```

Set permissions:

```bash
chmod 755 /run/mariadb
```

Restart MariaDB:

```bash
systemctl start mariadb
```

Verify:

```bash
systemctl status mariadb
```

Expected output:

```text
Active: active (running)
```

Enable the service:

```bash
systemctl enable mariadb
```

---

# Errors Faced

## Error 1

```text
Active: inactive (dead)
```

Reason:
MariaDB was not running.

Solution:
Start the service.

---

## Error 2

```text
Job for mariadb.service failed because the control process exited with error code.
```

Reason:
MariaDB encountered a startup error.

Solution:
Inspect the logs using `journalctl` or `mariadb.log`.

---

## Error 3

```text
Need to be system 'mysql' user
```

Reason:
This is only an informational initialization message, **not** the real error.

Mistake:
Initially assumed this was the problem.

Lesson:
Continue reading until you reach the actual `[ERROR]` message.

---

## Error 4

```text
Can't create/write to file '/run/mariadb/...'
```

Reason:
The runtime directory was missing or had incorrect ownership.

Solution:

```bash
mkdir -p /run/mariadb
chown mysql:mysql /run/mariadb
chmod 755 /run/mariadb
```

---

# Mistakes I Made

### Mistake 1
Started troubleshooting without checking the logs.

**Correct Approach:**
Always inspect the logs first.

---

### Mistake 2
Stopped reading the logs after seeing informational messages.

**Correct Approach:**
Scroll until the actual `[ERROR]` line.

---

### Mistake 3
Assumed "Need to be system 'mysql' user" was the error.

**Correct Approach:**
It was only an informational message.

---

### Mistake 4
Focused only on `systemctl status`.

**Correct Approach:**
`systemctl status` tells **what** happened.
`journalctl` tells **why** it happened.

---

# Complete Commands Used

```bash
ssh peter@stdb01

sudo su -

systemctl status mariadb

systemctl start mariadb

systemctl enable mariadb

journalctl -xeu mariadb.service

journalctl -u mariadb -n 100 --no-pager

tail -50 /var/log/mariadb/mariadb.log

id mysql

ls -ld /var/lib/mysql

ls -l /var/lib/mysql

systemctl reset-failed mariadb

rm -f /var/lib/mysql/mysql.sock

mkdir -p /run/mariadb

chown mysql:mysql /run/mariadb

chmod 755 /run/mariadb

systemctl start mariadb

systemctl status mariadb

systemctl enable mariadb
```

---

# Troubleshooting Flow

```text
Application Cannot Connect
          │
          ▼
Check MariaDB Status
          │
          ▼
Try Starting MariaDB
          │
          ▼
Service Failed
          │
          ▼
Read Logs
          │
          ▼
Find Actual ERROR
          │
          ▼
Fix Root Cause
          │
          ▼
Restart MariaDB
          │
          ▼
Verify Status
          │
          ▼
Enable Service
```

---

# Key Learnings

- Never panic when a Linux service fails.
- Follow a structured troubleshooting process instead of guessing.
- `systemctl status` tells **what happened**.
- `journalctl` and log files tell **why it happened**.
- Ignore informational messages and focus on the actual `[ERROR]`.
- Check users, permissions, ownership, sockets, runtime directories, and logs while troubleshooting database services.
- Always follow the sequence: **Status → Start → Logs → Root Cause → Fix → Verify → Enable**.<img width="1693" height="817" alt="Screenshot 2026-07-08 225831" src="https://github.com/user-attachments/assets/1dc646ce-11ae-42b9-b3c5-9a61ba50d2dc" />
