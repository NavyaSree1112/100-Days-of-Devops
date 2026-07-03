Day 07 – Linux SSH Authentication
Objective

Configure passwordless SSH authentication from the jump host to all Nautilus application servers using SSH key authentication.

What I Learned

SSH (Secure Shell) is a secure protocol used to remotely access Linux servers. Instead of using passwords every time, SSH key authentication allows secure passwordless login using a public and private key pair.

SSH key authentication is more secure than password authentication and is widely used in DevOps for server management, cloud infrastructure, automation, CI/CD pipelines, and configuration management tools like Ansible.

Steps Performed
Generated an SSH key pair on the jump host.
Copied the public key to all application servers.
Created the .ssh directory and authorized_keys file on each server.
Added the public key to the authorized_keys file.
Set the required permissions.
Verified passwordless SSH login.
Commands Used
ssh-keygen -t rsa

cat ~/.ssh/id_rsa.pub

ssh tony@stapp01
ssh steve@stapp02
ssh banner@stapp03

mkdir -p ~/.ssh
chmod 700 ~/.ssh
touch ~/.ssh/authorized_keys
vi ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
What I Learned
SSH is used for secure remote login.
SSH Key Authentication uses a public and private key pair.
The private key remains on the client machine.
The public key is copied to the remote server.
The authorized_keys file stores trusted public keys.
Passwordless login improves security and automation.
SSH authentication is commonly used in DevOps and Cloud environments.
Outcome

Successfully configured passwordless SSH authentication between the jump host and all application servers.<img width="1622" height="841" alt="Screenshot 2026-07-03 123127" src="https://github.com/user-attachments/assets/ab4ca4e6-90d2-4ef4-ba7f-f4d67f8051ee" />
