# Day 08 - Install Ansible using pip3 (KodeKloud Engineer)

## Objective

The task was to install **Ansible version 4.8.0** on the Jump Host using **pip3 only** and make sure the Ansible binary was available globally.

---

## Introduction

Ansible is an open-source automation and configuration management tool used to manage multiple Linux servers from a single machine. Instead of logging into every server manually, Ansible allows administrators to automate software installation, configuration changes, deployments, and many other administrative tasks.

In this lab, the goal was to install Ansible using **pip3** instead of the operating system package manager and configure it so that the `ansible` command could be executed globally.

---

## Commands Used

Install Ansible:

```bash
pip3 install --user ansible==4.8.0
```

Verify installation:

```bash
pip3 show ansible
```

Locate the executable:

```bash
which ansible
```

Create global binary directory:

```bash
sudo mkdir -p /usr/local/bin
```

Create symbolic link:

```bash
sudo ln -sf ~/.local/bin/ansible /usr/local/bin/ansible
```

Verify symbolic link:

```bash
ls -l /usr/local/bin/ansible
```

Verify installation:

```bash
ansible --version
```

---

# Problems Faced During the Lab

This was one of the most challenging labs I have completed. I attempted the task around **10–15 times** before successfully passing it.

### Problem 1 – Wrong Version

Initially, I installed the wrong Ansible version because I was following an older lab. The current task required **Ansible 4.8.0**, so I had to uninstall the previous version and install the correct one.

---

### Problem 2 – Symbolic Link Mistakes

While creating the symbolic link, I repeatedly forgot to leave spaces between the source and destination.

Wrong command:

```bash
sudo ln -sf~/.local/bin/ansible/usr/local/bin/ansible
```

Correct command:

```bash
sudo ln -sf ~/.local/bin/ansible /usr/local/bin/ansible
```

I learned that even a single missing space causes Linux commands to fail.

---

### Problem 3 – Incorrect Linux Commands

I made several typing mistakes such as:

```bash
ls -l/usr/local/bin
```

instead of

```bash
ls -l /usr/local/bin
```

and

```bash
cat -/.ssh/id_rsa.pub
```

instead of

```bash
cat ~/.ssh/id_rsa.pub
```

These mistakes helped me understand that Linux commands are very strict about syntax.

---

### Problem 4 – PATH Variable

While trying to make the Ansible command available globally, I accidentally modified the PATH variable incorrectly.

Because of this,

- python3 stopped working
- pip3 stopped working
- ls command also failed

Initially, I thought the entire lab environment was broken.

Later I restored the PATH variable correctly and all commands started working again.

This taught me that modifying PATH should always be done carefully.

---

### Problem 5 – Validation Failed Even Though Everything Looked Correct

This was the most confusing part.

The following commands showed everything correctly:

```bash
pip3 show ansible
```

Version:

```
4.8.0
```

```bash
which ansible
```

Output:

```
/usr/local/bin/ansible
```

```bash
ansible --version
```

Everything looked correct, but the KodeKloud validator still failed.

---

### Problem 6 – User vs Root Installation

After a long troubleshooting process, I discovered the real reason.

I had installed Ansible only for the **thor** user using:

```bash
pip3 install --user ansible==4.8.0
```

However, the validator checked the installation as the **root** user.

When I switched to root,

```bash
sudo su -
```

and checked,

```bash
pip3 show ansible
```

it displayed

```
Package not found
```

This meant root did not have Ansible installed.

Finally, I installed Ansible as root:

```bash
pip3 install ansible==4.8.0
```

After that,

```bash
ansible --version
```

worked correctly and the task passed successfully.

---

# What I Learned

- Ansible is an automation tool used to manage multiple Linux servers.
- pip3 can install Python packages such as Ansible.
- `pip3 install --user` installs software only for the current user.
- Root and normal users have separate Python package environments.
- Symbolic links are used to make executables globally accessible.
- Linux commands are very sensitive to spaces and syntax.
- Always verify installations using:
  - `pip3 show`
  - `which`
  - `ansible --version`
- Troubleshooting is an important part of learning DevOps.

---

# Outcome

Successfully installed **Ansible 4.8.0** using pip3, created the global executable, understood the difference between user and root installations, fixed PATH issues, corrected symbolic link errors, and finally completed the KodeKloud Engineer lab after extensive troubleshooting.
