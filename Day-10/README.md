# Day 10 - Linux Bash Scripting & Website Archive Automation (KodeKloud Engineer)

## Objective

The goal of this lab was to create a Bash script that automatically creates a ZIP archive of a website directory and securely copies it to a Storage Server using passwordless SSH authentication.

This lab introduced Bash scripting, SSH key-based authentication, ZIP archiving, SCP file transfer, and Linux automation.

---

# What is Bash?

Bash (Bourne Again Shell) is the default command-line shell in Linux. It accepts Linux commands from the user and executes them through the operating system.

Instead of executing commands one by one manually, we can write multiple commands inside a file called a **Bash Script** and execute them together.

File extension:

```
.sh
```

Example:

```
backup.sh
```

---

# Why Bash Scripting?

Bash scripts are used to automate repetitive tasks.

Examples include:

- Creating backups
- Restarting services
- Monitoring servers
- Creating users
- Installing software
- Copying files between servers
- Scheduling jobs using Cron

Automation reduces manual work, saves time, and minimizes errors.

---

# Lab Scenario

Create a Bash script that:

- Compresses the website directory.
- Creates a ZIP archive.
- Stores it inside `/archives`.
- Copies the archive to the Storage Server.
- Uses passwordless SSH authentication.
- Does not use `sudo` inside the script.

---

# Infrastructure

Application Server

```
stapp01
```

User

```
tony
```

Storage Server

```
ststor01
```

User

```
natasha
```

---

# Step 1 - Install ZIP Package

```bash
dnf install -y zip
```

Purpose:

Installs the ZIP utility required to compress files and directories.

---

# Step 2 - Create Required Directories

```bash
mkdir -p /scripts

mkdir -p /archives
```

Purpose:

- `/scripts` stores Bash scripts.
- `/archives` stores backup ZIP files.

---

# Step 3 - Generate SSH Key Pair

```bash
ssh-keygen -t rsa
```

During execution:

```
Enter file to save key:
```

Press Enter.

```
Enter passphrase:
```

Press Enter.

```
Confirm passphrase:
```

Press Enter.

Generated files:

```
~/.ssh/id_rsa

~/.ssh/id_rsa.pub
```

Purpose:

Creates a public/private RSA key pair used for secure passwordless authentication.

---

# Step 4 - Copy Public Key to Storage Server

```bash
ssh-copy-id natasha@ststor01
```

Enter Natasha's password only once.

Purpose:

Copies the public key to the Storage Server so future SSH logins no longer require a password.

---

# Step 5 - Verify Passwordless Login

```bash
ssh natasha@ststor01
```

If login succeeds without asking for a password:

```bash
exit
```

Purpose:

Confirms SSH key authentication has been configured correctly.

---

# Step 6 - Create Bash Script

```bash
vi /scripts/beta_archive.sh
```

Script contents:

```bash
#!/bin/bash

zip -r /archives/xfusioncorp_beta.zip /var/www/html/beta

scp /archives/xfusioncorp_beta.zip natasha@ststor01:/archives/
```

Explanation:

- `#!/bin/bash` → Executes the script using Bash.
- `zip -r` → Compresses the website directory recursively.
- `scp` → Securely copies the ZIP archive to the Storage Server.

---

# Step 7 - Give Execute Permission

```bash
chmod +x /scripts/beta_archive.sh
```

Purpose:

Allows the script to be executed.

---

# Step 8 - Execute the Script

```bash
/scripts/beta_archive.sh
```

Expected output:

```
adding: var/www/html/beta/
adding: var/www/html/beta/index.html
adding: var/www/html/beta/.gitkeep
```

Purpose:

Creates the ZIP archive and copies it to the Storage Server.

---

# Step 9 - Verify Archive on Application Server

```bash
ls -l /archives
```

Expected:

```
xfusioncorp_beta.zip
```

---

# Step 10 - Verify Archive on Storage Server

```bash
ssh natasha@ststor01

ls -l /archives

exit
```

Expected:

```
xfusioncorp_beta.zip
```

---

# Commands Learned

Current directory

```bash
pwd
```

List files

```bash
ls
```

Detailed list

```bash
ls -l
```

Create directory

```bash
mkdir
```

Create directories recursively

```bash
mkdir -p
```

Display file contents

```bash
cat filename
```

Example

```bash
cat /scripts/beta_archive.sh
```

Edit file

```bash
vi filename
```

Create ZIP archive

```bash
zip -r archive.zip directory
```

Securely copy files

```bash
scp source destination
```

SSH login

```bash
ssh user@hostname
```

Generate SSH key

```bash
ssh-keygen -t rsa
```

Copy SSH key

```bash
ssh-copy-id user@hostname
```

Change permissions

```bash
chmod +x filename
```

---

# Important Concepts

## Bash Script

A Bash Script is a text file containing Linux commands that execute automatically in sequence.

---

## SSH

SSH (Secure Shell) provides secure remote access to Linux servers.

Example:

```bash
ssh tony@stapp01
```

---

## SSH Key Authentication

Instead of passwords, SSH keys are used for secure authentication.

Advantages:

- More secure
- Faster login
- Required for automation
- Used by DevOps tools like Ansible and Jenkins

---

## SCP

SCP (Secure Copy) transfers files securely between Linux servers using SSH.

Example:

```bash
scp file user@server:/destination
```

---

## ZIP

The ZIP utility compresses files and directories.

Benefits:

- Saves storage
- Faster file transfer
- Useful for backups

---

# Common Errors

## Permission Denied

Cause:

SSH key not copied or incorrect password.

Solution:

```bash
ssh-copy-id natasha@ststor01
```

---

## ZIP Command Not Found

Cause:

ZIP package not installed.

Solution:

```bash
dnf install -y zip
```

---

## Permission Denied While Executing Script

Cause:

Execute permission missing.

Solution:

```bash
chmod +x script.sh
```

---

## No Such File or Directory

Cause:

Incorrect file path.

Verify using:

```bash
pwd

ls
```

---

## SCP Asking for Password Every Time

Cause:

SSH key authentication not configured.

Solution:

```bash
ssh-keygen -t rsa

ssh-copy-id natasha@ststor01
```

---

# Interview Questions

### What is Bash?

Bash is the default Linux shell used to execute commands and automate tasks through Bash scripts.

### What is a Bash Script?

A Bash Script is a file containing Linux commands executed automatically in sequence.

### Why is `#!/bin/bash` used?

It tells Linux to execute the script using the Bash interpreter.

### Why is `chmod +x` required?

It grants execute permission to the script.

### What is `cat` used for?

It displays the contents of a file.

### What is SCP?

SCP securely transfers files between Linux servers using SSH.

### Why is passwordless SSH important?

It allows scripts and automation tools to connect to remote servers without manual password entry.

---

# Key Learnings

- Learned Bash scripting fundamentals.
- Automated website backup using Bash.
- Created ZIP archives using the `zip` command.
- Used SCP to transfer files securely.
- Configured passwordless SSH using `ssh-keygen` and `ssh-copy-id`.
- Learned the purpose of `cat`, `chmod`, `vi`, and `mkdir`.
- Understood Linux automation using Bash scripts.
- Practiced a real-world DevOps backup automation task.

---

# Summary

This lab demonstrated how Bash scripting simplifies Linux administration by automating repetitive tasks. A Bash script was created to archive a website directory, store the archive locally, and securely transfer it to another server using passwordless SSH authentication. These concepts are widely used in Linux system administration, DevOps, Cloud Engineering, CI/CD pipelines, and Infrastructure Automation.<img width="1732" height="868" alt="Screenshot 2026-07-10 162325" src="https://github.com/user-attachments/assets/49500340-b2e2-49cd-918a-ba8860213383" />
