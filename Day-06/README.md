Day 6 – Create a Cron Job
Today I learned how to automate repetitive tasks in Linux using Cron. Cron is a scheduling service that executes commands or scripts automatically at specified times without manual intervention. It is widely used in DevOps and System Administration for automating backups, log cleanup, monitoring, report generation, and other routine tasks.
What I Learned
Installed the cronie package, which provides the Cron service.
Started and enabled the crond service so it runs now and automatically after every reboot.
Created a cron job for the root user using crontab -e.
Scheduled a command to run every 5 minutes.
Verified the cron entry using crontab -l.
Configured the same setup on all three application servers.
Commands Used
Bash
sudo su -
yum install -y cronie
systemctl enable --now crond
crontab -e
Add the following cron entry:
Cron
*/5 * * * * echo hello > /tmp/cron_text
Verify:
Bash
crontab -l
systemctl is-active crond
Key Concepts
Cron: A Linux scheduler that runs commands automatically.
cronie: Package that provides the Cron service.
crond: Background service that executes scheduled jobs.
crontab: File where scheduled jobs are stored.
*/5 * * * * → Runs the command every 5 minutes.
Why This Is Important in DevOps
Automation is one of the core principles of DevOps. Cron helps automate repetitive administrative tasks, reducing manual work and ensuring tasks run consistently. It is commonly used for backups, log rotation, health checks, monitoring, and scheduled maintenance.
Status: ✅ Completed Day 6 – Create a Cron Job. 🚀![Uploading Screenshot 2026-07-01 214115.png…]()
<img width="1677" height="833" alt="Screenshot 2026-07-01 214115" src="https://github.com/user-attachments/assets/de8c5241-61e8-4e3b-839f-195ff5b00894" />
