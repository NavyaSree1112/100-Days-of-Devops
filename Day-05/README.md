Day 5 – SELinux Installation and Configuration

Objective

Install the required SELinux packages and permanently disable SELinux by modifying the configuration file without rebooting the server.

Steps Performed

1. Connected to App Server 2.
2. Switched to the root user.
3. Installed the required SELinux packages.
4. Verified that the SELinux configuration file existed.
5. Edited "/etc/selinux/config".
6. Changed:
   SELINUX=enforcing
   to:
   SELINUX=disabled
7. Saved the file and verified the configuration.

Commands Used

ssh steve@stapp02
sudo su -

yum install -y selinux-policy selinux-policy-targeted policycoreutils --nobest

ls /etc/selinux/config

vi /etc/selinux/config

grep '^SELINUX=' /etc/selinux/config

What I Learned

- SELinux (Security-Enhanced Linux) provides an additional layer of security by enforcing access control policies.
- SELinux has three modes:
  - Enforcing – Policies are enforced.
  - Permissive – Policies are not enforced but violations are logged.
  - Disabled – SELinux is turned off.
- The SELinux configuration file is located at:
  /etc/selinux/config
- Changes to this file take effect after the next system reboot.

Errors Faced

- Dependency conflicts occurred while installing SELinux packages.
- The configuration file "/etc/selinux/config" was initially missing because the required packages were not installed.
- Installing the necessary packages resolved the issue.

Outcome

Successfully installed the SELinux packages, configured SELinux to disabled mode, verified the changes, and completed the KodeKloud Day 5 task.
