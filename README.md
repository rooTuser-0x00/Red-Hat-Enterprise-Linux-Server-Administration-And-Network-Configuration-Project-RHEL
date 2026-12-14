# Red-Hat-Enterprise-Linux-Server-Administration-And-Network-Configuration-Project---RHEL


Complete RHEL Server Administration Project – Command Reference
Below is a consolidated command reference for your Red Hat Enterprise Linux Server Administration and Network Configuration Project. It covers the commands used or discussed throughout the project, explains what each command does, and shows where it fits into the project.

Your project covers:
1. RHEL system setup and verification
2. User, group and permission management
3. Network configuration and DNS
4. SSH remote administration
5. Firewall management
6. Apache web server
7. PostgreSQL database administration
8. Monitoring and troubleshooting
9. Backup and restore
10. GitHub and project publication
Important: This is a consolidated practical reference, not a claim that every command below was executed on your VM. Some commands were previously provided as instructions, while others are included to complete the documentation. I will identify commands that need you to replace example values with your actual VM settings.

The command examples are suitable for RHEL 9/10, although package availability and repository setup can differ. Your project descriptions have referred to both RHEL 9 and RHEL 10, so use the version actually installed on your server.

1. RHEL system information and verification
These commands identify your operating system, architecture, hostname and hardware resources.
Command	Purpose
cat /etc/redhat-release	Displays the installed RHEL version.
uname -a	Displays kernel and system information.
uname -m	Checks CPU architecture; Apple Silicon RHEL VM should report aarch64.
hostname	Displays the current hostname.
hostnamectl	Displays hostname and operating system information.
lscpu	Displays CPU details.
free -h	Displays RAM usage.
df -h	Displays disk space usage.
lsblk	Lists disks and partitions.
whoami	Displays the currently logged-in user.
id	Displays user ID and group memberships.
uptime	Displays system uptime and load averages.
date	Displays the current date and time.

Example:
cat /etc/redhat-release
uname -m
hostnamectl
free -h
df -h


2. Package management – DNF
DNF is the package manager used to install, update and remove software on RHEL.
Command	Purpose
sudo dnf repolist	Lists enabled software repositories.
sudo dnf check-update	Checks for available package updates.
sudo dnf update -y	Updates installed packages.
sudo dnf install -y package_name	Installs a package.
sudo dnf remove -y package_name	Removes a package.
sudo dnf search package_name	Searches for a package.
sudo dnf info package_name	Displays package information.
sudo dnf list installed	Lists installed packages.
sudo dnf clean all	Clears DNF cache.
sudo dnf makecache	Rebuilds repository metadata cache.

Example:
sudo dnf repolist
sudo dnf update -y
sudo dnf install -y vim curl wget net-tools


If repositories are unavailable, check registration and repository status before attempting installation:
sudo subscription-manager status
sudo subscription-manager register
sudo dnf repolist


register requires your Red Hat account credentials and an available subscription entitlement.

3. Hostname and server configuration
Command	Purpose
hostnamectl	Checks hostname settings.
sudo hostnamectl set-hostname rhel-server	Sets the server hostname.
hostname	Verifies the hostname.
sudo reboot	Restarts the server.

Example:
sudo hostnamectl set-hostname rhel-server
hostnamectl


Expected hostname:
Static hostname: rhel-server


4. Network configuration
These commands are important for configuring the RHEL VM's network connection.
Command	Purpose
ip addr	Displays network interfaces and IP addresses.
ip link	Displays network interface status.
ip route	Displays routing table and default gateway.
nmcli device status	Displays NetworkManager device status.
nmcli connection show	Lists network connections.
nmcli connection show --active	Lists active network connections.
nmcli device show	Displays detailed network configuration.
cat /etc/resolv.conf	Displays DNS resolver configuration.
ping -c 4 8.8.8.8	Tests IP connectivity.
ping -c 4 google.com	Tests DNS resolution and connectivity.
getent hosts google.com	Checks hostname resolution.
ss -tulnp	Displays listening TCP/UDP ports and processes.

Change the IP address using NetworkManager

First identify the connection name:
nmcli connection show


Then, for example, configure a static IP. Replace the connection name and IP details with your actual network settings:
sudo nmcli connection modify "Wired connection 1" \
ipv4.method manual \
ipv4.addresses 192.168.101.5/24 \
ipv4.gateway 192.168.101.1 \
ipv4.dns "8.8.8.8 1.1.1.1"


Activate the configuration:
sudo nmcli connection up "Wired connection 1"


Check the result:
ip addr
ip route


Important
 Do not copy the example IP address blindly. UTM network mode and DHCP settings determine the correct IP, gateway and subnet for your VM.
5. User and group administration
Linux administrators create users and groups to control access to the server.
Command	Purpose
sudo useradd username	Creates a new user.
sudo passwd username	Sets or changes a user's password.
sudo groupadd groupname	Creates a group.
sudo usermod -aG groupname username	Adds a user to an additional group.
id username	Displays the user's UID and group memberships.
getent group groupname	Displays group information.
getent passwd username	Displays account information.
su - username	Switches to another user.
who	Displays logged-in users.
w	Displays logged-in users and their activity.
last	Displays login history.
sudo userdel username	Deletes a user account.
sudo groupdel groupname	Deletes a group.

Example: create a user and group
sudo groupadd linuxadmins
sudo useradd aman
sudo passwd aman
sudo usermod -aG linuxadmins aman
id aman
getent group linuxadmins


Give a user sudo access

On RHEL, the wheel group is commonly used for sudo privileges.
sudo usermod -aG wheel aman


Verify:
id aman


Switch to the user and test:
su - aman
sudo whoami


Expected result:
root


Check sudo configuration
sudo visudo


This opens the sudoers configuration safely and checks its syntax when saving. The usual RHEL wheel-group rule is:
%wheel ALL=(ALL) ALL


Do not edit /etc/sudoers with an ordinary text editor.
6. File and directory permissions
These commands manage ownership and access permissions.
Command	Purpose
pwd	Displays the current directory.
ls -l	Lists files and their permissions.
ls -la	Lists all files, including hidden files.
mkdir directory	Creates a directory.
touch file.txt	Creates an empty file.
cp source destination	Copies files.
mv source destination	Moves or renames files.
rm file.txt	Deletes a file.
chown user file	Changes file ownership.
chown user:group file	Changes owner and group.
chmod 755 file	Sets read/write/execute permissions.
chmod 2770 directory	Sets group inheritance (setgid) and owner/group access.
umask	Displays the default permission mask.

Example:
sudo mkdir /opt/project
sudo groupadd projectteam
sudo usermod -aG projectteam aman
sudo chown root:projectteam /opt/project
sudo chmod 2770 /opt/project
ls -ld /opt/project


The 2770 permission means:
- 2 – Setgid: new files and directories inherit the directory's group.
- 7 – Owner: read, write and execute.
- 7 – Group: read, write and execute.
- 0 – Others: no permissions.
7. SSH remote administration
SSH allows an administrator to access the RHEL server remotely.
Command	Purpose
sudo dnf install -y openssh-server	Installs the SSH server package.
sudo systemctl enable --now sshd	Enables and starts SSH.
sudo systemctl status sshd	Checks SSH service status.
sudo systemctl restart sshd	Restarts the SSH service.
sudo firewall-cmd --permanent --add-service=ssh	Allows SSH through firewalld.
sudo firewall-cmd --reload	Reloads firewall rules.
ss -tulnp	Checks whether SSH is listening.
ssh username@server_ip	Connects to the RHEL server remotely.
ssh-keygen	Generates an SSH key pair.
ssh-copy-id username@server_ip	Copies a public key to the remote server, if available on the client.

Configure SSH:
sudo dnf install -y openssh-server
sudo systemctl enable --now sshd
sudo systemctl status sshd
sudo firewall-cmd --permanent --add-service=ssh
sudo firewall-cmd --reload


Check port 22:
sudo ss -tulnp | grep ':22'


Connect from your Mac terminal:
ssh aman@192.168.101.5


Replace the username and IP address with your actual server details.
8. Firewall management – firewalld
firewalld controls which network services can receive connections.
Command	Purpose
sudo systemctl status firewalld	Checks firewall service status.
sudo systemctl enable --now firewalld	Enables and starts firewalld.
sudo firewall-cmd --state	Checks whether the firewall is running.
sudo firewall-cmd --get-active-zones	Displays active firewall zones.
sudo firewall-cmd --list-all	Lists current firewall rules.
sudo firewall-cmd --get-services	Lists predefined firewall services.
sudo firewall-cmd --permanent --add-service=http	Allows HTTP traffic.
sudo firewall-cmd --permanent --add-service=https	Allows HTTPS traffic.
sudo firewall-cmd --permanent --add-service=ssh	Allows SSH traffic.
sudo firewall-cmd --reload	Applies permanent firewall changes.
sudo firewall-cmd --query-service=http	Checks whether HTTP is allowed.

Configure the firewall:
sudo systemctl enable --now firewalld

sudo firewall-cmd --permanent --add-service=ssh
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https

sudo firewall-cmd --reload
sudo firewall-cmd --list-all


Only open services your project needs. Do not expose PostgreSQL port 5432 to the public internet.
9. Apache HTTP Server
Apache is used to host a website on your RHEL server.
Command	Purpose
sudo dnf install -y httpd	Installs Apache HTTP Server.
sudo systemctl enable --now httpd	Enables and starts Apache.
sudo systemctl status httpd	Checks Apache service status.
sudo systemctl restart httpd	Restarts Apache.
sudo systemctl stop httpd	Stops Apache.
sudo systemctl start httpd	Starts Apache.
sudo apachectl configtest	Tests Apache configuration syntax.
curl http://localhost	Tests the local website.
sudo ss -tulnp \| grep ':80'	Checks whether port 80 is listening.
sudo journalctl -u httpd	Displays Apache service logs.
sudo tail -f /var/log/httpd/access_log	Watches Apache access logs.
sudo tail -f /var/log/httpd/error_log	Watches Apache error logs.

Install and start Apache:
sudo dnf install -y httpd
sudo systemctl enable --now httpd
sudo systemctl status httpd


Allow website traffic:
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload


Create your website:
cd /var/www/html
sudo vi index.html


Example HTML content:
<!DOCTYPE html>
<html>
<head>
    <title>RHEL Server Project</title>
</head>
<body>
    <h1>Apache Web Server is Working !!!</h1>
    <p>Red Hat Enterprise Linux Server Administration Project</p>
</body>
</html>


Save the file, then test:
sudo apachectl configtest
curl http://localhost


From your Mac browser, visit:
http://192.168.101.5


Use your actual VM IP address.
10. PostgreSQL database administration
PostgreSQL is the relational database used for creating databases, managing roles, executing SQL queries and performing backups.
A. Installation and initialization
Command	Purpose
sudo dnf install -y postgresql-server postgresql	Installs PostgreSQL server and client tools.
sudo postgresql-setup --initdb	Initializes the PostgreSQL database cluster.
sudo systemctl enable --now postgresql	Enables and starts PostgreSQL.
sudo systemctl status postgresql	Checks database service status.
sudo -iu postgres psql	Opens the PostgreSQL command-line interface as the postgres user.
psql --version	Displays the installed PostgreSQL client version.

Run:
sudo dnf install -y postgresql-server postgresql
sudo postgresql-setup --initdb
sudo systemctl enable --now postgresql
sudo systemctl status postgresql


B. Database and user creation
Inside PostgreSQL, run SQL commands:
CREATE ROLE dbadmin WITH LOGIN PASSWORD 'ChangeThisPassword';
CREATE DATABASE serverlab OWNER dbadmin;


Purpose:
- CREATE ROLE – Creates a PostgreSQL role.
- LOGIN – Allows the role to log in.
- PASSWORD – Sets its password.
- CREATE DATABASE – Creates a database.
- OWNER – Assigns the database owner.
C. Connect to the database
Exit the PostgreSQL shell:
\q


Connect as your new user:
psql -h localhost -U dbadmin -d serverlab


D. Create a table and insert records
Run these SQL statements inside psql:
CREATE TABLE employees (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100),
    department VARCHAR(100),
    salary NUMERIC(10,2)
);

INSERT INTO employees (name, department, salary)
VALUES
('Aman', 'IT', 50000),
('John', 'Networking', 45000),
('David', 'Administration', 48000);

SELECT * FROM employees;


E. Useful PostgreSQL commands
Command	Purpose
\l	Lists databases.
\du	Lists roles and users.
\c serverlab	Connects to a database.
\dt	Lists tables.
\d employees	Displays table structure.
SELECT * FROM employees;	Displays table records.
\q	Exits PostgreSQL.

F. Database backup and restore
Create a backup:
pg_dump -U dbadmin -h localhost -d serverlab -F c -f serverlab_backup.dump


Restore into a new database:
createdb -U dbadmin -h localhost serverlab_restore
pg_restore -U dbadmin -h localhost -d serverlab_restore serverlab_backup.dump


Verify the restored database:
psql -U dbadmin -h localhost -d serverlab_restore


Then:
\dt
SELECT * FROM employees;


The -F c option creates a custom-format backup, which is suitable for pg_restore.

Security
 Use a secure password rather than the example password. Do not put real database passwords in public GitHub files or scripts.

11. Service management – systemd
systemctl is one of the most important RHEL administration commands. It controls services such as Apache, SSH, PostgreSQL and firewalld.
Command	Purpose
systemctl list-units --type=service	Lists active service units.
systemctl list-units --type=service --state=running	Lists running services.
systemctl list-unit-files --type=service	Lists installed service unit files.
sudo systemctl start httpd	Starts Apache.
sudo systemctl stop httpd	Stops Apache.
sudo systemctl restart httpd	Restarts Apache.
sudo systemctl reload httpd	Reloads configuration if supported.
sudo systemctl enable httpd	Enables Apache at boot.
sudo systemctl disable httpd	Disables automatic startup.
sudo systemctl status httpd	Checks Apache status.
systemctl is-active httpd	Checks whether Apache is active.
systemctl is-enabled httpd	Checks whether Apache is enabled at boot.

Check all running services:
systemctl list-units --type=service --state=running


Count running services:
systemctl list-units --type=service --state=running --no-legend | wc -l


12. System monitoring and resource usage
These commands help administrators monitor CPU, memory, disk, processes and network activity.
Command	Purpose
top	Live CPU and memory monitoring.
ps aux	Displays running processes.
ps -ef	Displays detailed process information.
free -h	Displays memory usage.
df -h	Displays filesystem disk usage.
du -sh /var/log	Displays the size of a directory.
uptime	Displays uptime and system load.
vmstat 1 5	Displays memory, process and CPU statistics at intervals.
iostat	Displays disk and CPU statistics, if sysstat is installed.
ss -tulnp	Displays listening ports and network sockets.
ip -s link	Displays network interface traffic statistics.
who	Displays logged-in users.
w	Displays active user sessions.
last	Displays historical login records.

Install additional monitoring tools if needed:
sudo dnf install -y sysstat


Examples:
top
free -h
df -h
uptime
vmstat 1 5
iostat
ip -s link


13. Logs and troubleshooting
System logs are important for identifying errors and investigating service failures.
Command	Purpose
journalctl	Displays system journal logs.
journalctl -xe	Displays recent journal errors and context.
journalctl -u httpd	Displays Apache logs.
journalctl -u sshd	Displays SSH service logs.
journalctl -u postgresql	Displays PostgreSQL service logs.
journalctl -f	Follows new system log entries.
journalctl --since today	Displays today's journal entries.
dmesg	Displays kernel messages.
tail -f /var/log/messages	Follows the general system log, when configured.
grep -i error /var/log/messages	Searches for error entries.

Example: troubleshoot an Apache outage

First, check the service:
sudo systemctl status httpd


Check its logs:
sudo journalctl -u httpd -n 50


Check the configuration:
sudo apachectl configtest


Check whether port 80 is listening:
sudo ss -tulnp | grep ':80'


Test the website:
curl -I http://localhost


Restart Apache if the cause has been identified and corrected:
sudo systemctl restart httpd


Verify:
sudo systemctl status httpd
curl -I http://localhost


14. Bash scripting and automation
Bash allows administrators to automate repetitive server checks.
Command	Purpose
bash --version	Displays Bash version.
vi monitor.sh	Creates or edits a monitoring script.
chmod +x monitor.sh	Makes a script executable.
./monitor.sh	Executes the script.
bash monitor.sh	Executes a script through Bash.
date	Gets the current date and time.
echo	Prints output.
if	Runs conditional logic.
df -h	Checks disk usage.
free -h	Checks memory usage.
systemctl is-active httpd	Checks Apache status.

Example: create a basic server health monitoring script
mkdir -p ~/rhel-monitoring
cd ~/rhel-monitoring
vi monitor.sh


Script:
#!/bin/bash

echo "===== RHEL SERVER HEALTH REPORT ====="
echo "Date: $(date)"
echo

echo "Hostname:"
hostname
echo

echo "CPU and Load:"
uptime
echo

echo "Memory Usage:"
free -h
echo

echo "Disk Usage:"
df -h
echo

echo "Apache Service:"
systemctl is-active httpd

echo "PostgreSQL Service:"
systemctl is-active postgresql

echo "SSH Service:"
systemctl is-active sshd

echo "===== REPORT COMPLETED ====="


Save and run:
chmod +x monitor.sh
./monitor.sh


What this script does: It collects basic server information, memory usage, disk usage and the status of three important services.
15. Cron job scheduling
Cron is used to schedule recurring scripts.
Command	Purpose
crontab -l	Lists the current user's scheduled jobs.
crontab -e	Edits the current user's scheduled jobs.
crontab -r	Removes the current user's scheduled jobs.
sudo systemctl status crond	Checks the cron service.
sudo systemctl enable --now crond	Enables and starts cron.

For example, to run the monitoring script every five minutes:
crontab -e


Add:
*/5 * * * * /home/aman/rhel-monitoring/monitor.sh >> /home/aman/rhel-monitoring/monitor.log 2>&1


Check the scheduled job:
crontab -l


Check the output:
tail -f ~/rhel-monitoring/monitor.log


Replace /home/aman if your actual Linux username or home directory is different.
16. Backup and restore – files and directories
In addition to PostgreSQL backups, Linux administrators should understand file-level backup.
Command	Purpose
mkdir backup	Creates a backup directory.
cp file backup/	Copies a file into the backup directory.
tar -cvf backup.tar directory/	Creates a tar archive.
tar -czvf backup.tar.gz directory/	Creates a compressed archive.
tar -tvf backup.tar	Lists archive contents.
tar -xzvf backup.tar.gz	Extracts a compressed archive.
ls -lh backup.tar.gz	Checks backup file size.

Example:
mkdir -p ~/backup
tar -czvf ~/backup/rhel-project-backup.tar.gz ~/rhel-monitoring
ls -lh ~/backup


Extract the backup:
mkdir -p ~/restore
tar -xzvf ~/backup/rhel-project-backup.tar.gz -C ~/restore


17. Cloudflare Tunnel – temporary public Apache demo
You previously ran this command successfully to make your local Apache webpage accessible through a temporary public URL:
cloudflared tunnel --url http://192.168.101.5:80


Command	Purpose
cloudflared --version	Checks the installed Cloudflare Tunnel version.
cloudflared tunnel --url http://192.168.101.5:80	Creates a temporary Quick Tunnel to Apache.
curl http://localhost	Tests Apache locally before creating the tunnel.

Your previously generated Quick Tunnel URL was:

https://meat-ontario-remaining-process.trycloudflare.com

This is a temporary demonstration URL, not a permanent project URL. The tunnel requires your VM, Apache service and tunnel process to remain running.

Keep SSH and PostgreSQL private. Do not expose port 22 or 5432 through the public tunnel.
18. Git and GitHub project documentation
These commands are useful for publishing your project documentation, screenshots and README file.
Command	Purpose
git --version	Checks Git installation.
git init	Initializes a local Git repository.
git status	Displays changed files.
git add .	Stages project files.
"git commit -m ""Initial project upload"""	Creates a commit.
git branch -M main	Renames the branch to main.
git remote add origin URL	Connects to a GitHub repository.
git push -u origin main	Uploads the branch to GitHub.
git pull	Retrieves remote updates.
git log --oneline	Displays commit history.

Example:
git --version
git init
git status
git add .
git commit -m "RHEL Server Administration Project"
git branch -M main
git remote add origin https://github.com/USERNAME/REPOSITORY.git
git push -u origin main


Replace USERNAME and REPOSITORY with your actual GitHub details. GitHub Pages is used for the static portfolio website; it does not host your live RHEL VM or PostgreSQL server.

19. Important commands for daily RHEL administration
These are the commands I recommend knowing well for your Linux System Administrator interview.
Command	Main use
systemctl	Manage Linux services
nmcli	Configure network connections
ip addr	Check IP addresses
ss -tulnp	Check listening ports
firewall-cmd	Configure firewall
journalctl	Investigate system logs
dnf	Install and update software
chmod	Change file permissions
chown	Change file ownership
usermod	Modify user accounts
id	Check user and group membership
top	Monitor system processes
df -h	Check disk space
free -h	Check memory
psql	Manage PostgreSQL
pg_dump	Back up PostgreSQL databases
curl	Test HTTP connectivity
ssh	Remotely access a server

20. Project verification checklist
Run these commands together before taking screenshots for your project documentation.
# Operating system
cat /etc/redhat-release
uname -m

# Hostname and network
hostnamectl
ip addr
ip route

# User administration
id
getent group wheel

# Services
systemctl is-active sshd
systemctl is-active firewalld
systemctl is-active httpd
systemctl is-active postgresql

# Firewall
sudo firewall-cmd --list-all
