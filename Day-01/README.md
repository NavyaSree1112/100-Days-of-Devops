Day 01 - Linux User Setup with Non-Interactive Shell

Linux allows multiple users to exist on the same server. These users can be human users or application users. Human users are used by administrators and developers to access the server, while application users are used to run services and applications.

In this task, a user named james was created with a non-interactive shell. A non-interactive shell does not allow a user to log in to the server. The account exists, but direct access is restricted.

This concept is important in DevOps because many applications run on servers using dedicated user accounts. For example, Jenkins, MySQL, and Nginx often have their own users. These accounts need permissions to run services, but they should not be used for login. Restricting login access improves security and reduces the risk of unauthorized access.

Command Used:

useradd -s /sbin/nologin james

This command creates a user named james and assigns the non-interactive shell /sbin/nologin.

Key Learning:

- Linux supports multiple users.
- Not all users are meant for human login.
- Applications can run using dedicated user accounts.
- Non-interactive shells improve security.
- DevOps engineers use service accounts to run applications safely.
