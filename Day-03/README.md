# Day 03 - Secure Root SSH Access

Linux servers are usually managed remotely using SSH (Secure Shell). By default, the root user has complete control over the server. Allowing direct SSH login as the root user is a security risk because anyone who knows the root password can access the entire system.

In this task, direct root SSH login was disabled on all application servers by modifying the SSH configuration file. This allows administrators to log in using a normal user account first and then switch to the root user using `sudo`. This improves server security and follows DevOps best practices.

## Commands Used

```bash
ssh tony@stapp01
sudo su -
vi /etc/ssh/sshd_config
systemctl restart sshd
```

The same steps were repeated on all application servers.

## Configuration Changed

```text
PermitRootLogin no
```

## Key Learning

- SSH is used to access Linux servers remotely.
- The root user has full administrative privileges.
- Direct root login should be disabled for better security.
- Administrators should log in with a normal user and use `sudo` when required.
- DevOps engineers follow this practice to secure production servers.
