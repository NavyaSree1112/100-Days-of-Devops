# Day 02 - Temporary User Setup with Expiry

Linux allows administrators to create user accounts with an expiry date. These accounts are useful when a person needs access to a server only for a limited period of time.

In this task, a user named **yousuf** was created on App Server 2 with an expiry date of **15 April 2027**. After this date, the account will automatically become inactive and cannot be used to access the system.

This concept is important in DevOps because temporary access is often provided to interns, contractors, vendors, and project team members. Instead of manually removing access later, an expiry date can be configured during account creation. This helps improve security and access management.

Command Used:

useradd -e 2027-04-15 yousuf

This command creates a user named **yousuf** and sets the account expiry date to **15 April 2027**.

Verification Command:

chage -l yousuf

This command displays account expiry information and confirms that the expiry date has been configured correctly.

Key Learning:

* Linux supports temporary user accounts.
* User accounts can be configured with expiry dates.
* Expired accounts automatically lose access.
* Temporary accounts improve server security.
* DevOps engineers use account expiry to manage access efficiently.
