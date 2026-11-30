## User & Group Administration
`usermod -aG devops sakshi`  → Adds user sakshi to group devops.  
`userdel -r sakshi` → Delete with home directory  
`groups sakshi` → Sho Show UID, GID, groups.w groups a user belongs to.  
`id sakshi` → Show UID, GID, groups.  
`sudo systemctl restart nginx` →  Run command as sudo  

/etc/passwd: Stores user account information.Contains: Username, UID, GID, Home directory and Login shell  
/etc/shadow: Stores encrypted passwords.Only root can read.  
/etc/group: Stores group information.

## Process Management
`ps -ef` → List all running processes.  
`top` → Real-time process monitoring. Shows:CPU, Memory, Load   
`htop` → Enhanced version of top.Easier to read.  
`kill PID` → Gracefully terminate process. (SIGTERM (15))  
`kill -9 PID` → Force kill process. (SIGTERM (9))  
`pgrep java` → Find PID by name.  
`jobs` → Show background jobs.  
`bg %1` → Move stopped job to background.   
`fg %1` → Bring background job to foreground.  
`nice -n 10 command` → Start process with priority. Higher number = lower priority.  
`renice 10 -p 1234` → Change priority of running process.

Service Management
`systemctl status nginx` → Check the status of the Nginx service.
`systemctl start nginx` → Start the Nginx service.
`systemctl stop nginx` → Stop the Nginx service.
`systemctl restart nginx` → Restart the Nginx service.
`systemctl enable nginx` → Enable the Nginx service to start automatically at boot.
`systemctl disable nginx` → Disable the Nginx service from starting at boot.
`systemctl reload nginx` → Reload the Nginx configuration without interrupting the service.
`systemctl list-units --type=service` → List all currently loaded service units.

### diff start and enable the service
systemctl start nginx → Start the Nginx service immediately. It runs now, but after a reboot it will not automatically start (unless already enabled).  
systemctl enable nginx → Configure the Nginx service to start automatically at system boot. It does not start the service right now.  

start = "Run it now"  
enable = "Run it after reboot"  
stop = "Stop it now"  
disable = "Don't start after reboot"  



## A Linux server shows space is 100% full. What commands would you run to identify which directory or file is consuming the space?
df -h = Check which filesystem is full.  
Then: du -sh /* = Find large directories.  
Then: find / -type f -size +1G = Find large files.  

## A Java application is consuming high CPU. How would you: Find its PID, Check its CPU usage, Terminate it gracefully and Force kill it if needed?
pgrep java  
top  
kill PID  
kill -9 PID  

## An Nginx service is not responding. Which commands would you use to Check status, Start service, Restart service and View service logs
systemctl status nginx  
systemctl start nginx  
systemctl restart nginx  
journalctl -u nginx  


## Explain the purpose of: id_rsa, id_rsa.pub and authorized_keys, aslo explain How does passwordless SSH work?
`id_rsa`: Private key. Never share.  
`id_rsa.pub`: Public key.Copied to remote server.  
`authorized_keys`: Stored on target server: `~/.ssh/authorized_keys` Contains trusted public keys.  

Passwordless SSH
Generate keys: ssh-keygen  
Copy public key to server: ssh-copy-id user@server  
Server validates public key.Client proves identity using private key. SSH login succeeds without password.

## How would you verify whether port 443 is open on a remote server?Give at least two commands.
telnet host 443  
nc -zv host 443  
curl https://host

## What is the difference between: rpm, yum and dnf
**rpm**: Low-level package manager Installs package directly. Does not automatically resolve dependencies.
`rpm -ivh package.rpm`   
**yum:** Higher-level package manager. Automatically resolves dependencies.Used commonly in RHEL 7.  
yum install nginx  
**dnf:** Modern replacement for yum. Used in RHEL 8+. More efficient dependency handling. 


## You need to find all lines containing the word "ERROR" in: /var/log/app.log . Then continuously monitor the file for new entries.
grep ERROR /var/log/app.log  
tail -f /var/log/app.log  

----
User & Group Administration
useradd
How do you create a new user named devops?
What files get updated when a new user is created?
What is the default home directory of a user?
usermod
How do you add user sakshi to group devops?
What's the difference between useradd and usermod?
How do you change a user's login shell?
userdel
How do you delete a user?
How do you delete a user along with the home directory?
passwd
How do you set a password for a user?
Where is the password stored in Linux?
groups / id
How do you check which groups a user belongs to?
What's the difference between groups and id?
sudo / su
Difference between sudo and su -?
Which is preferred in production and why?
/etc/passwd
What information does /etc/passwd contain?
Explain this entry:
Plain Text
sakshi:x:1001:1001::/home/sakshi:/bin/bash
/etc/shadow
Why is /etc/shadow more secure than /etc/passwd?
Who can read /etc/shadow?
/etc/group
What information is stored in /etc/group?
How do you view all groups in a system?
Process Management
ps -ef
How do you list all running processes?
How would you find all Java processes?
top / htop
Difference between ps -ef and top?
What information can you see in top?
pgrep
How do you find the PID of a process named java?
kill
Difference between kill and kill -9?
When would you use kill -9?
jobs / bg / fg
What does jobs display?
What is the purpose of bg?
What is the purpose of fg?
nice / renice
What is process priority?
Difference between nice and renice?
Service Management (systemd)
systemctl status
How do you check if Nginx is running?
systemctl start/stop
How do you start a service?
How do you stop a service?
systemctl restart
When would you restart a service rather than reload it?
systemctl enable/disable
What is the difference between start and enable?
Does enable start the service immediately?
systemctl reload
What is the difference between reload and restart?
systemctl list-units
How do you list all running services?
Logs & Troubleshooting
journalctl
How do you view logs for the nginx service?
How do you view the latest 100 log entries?
tail -f
How do you monitor a log file in real time?
Why is tail -f useful in production?
grep
How do you search for all ERROR messages in a log file?
What does grep -i do?
less
Why would you use less instead of cat?
/var/log/messages
What kind of logs are stored here?
/var/log/secure
Where would you check failed SSH login attempts?
/var/log/cron
Where would you troubleshoot a cron job failure?
Package Management
yum
How do you install nginx?
How do you update all packages?
dnf
What is the difference between yum and dnf?
rpm
How do you query whether a package is installed?
Why is yum generally preferred over rpm?
Memory, CPU & Performance
free -m
How do you check memory usage?
How do you check swap usage?
top
How do you identify a process consuming high CPU?
vmstat
What information does vmstat provide?
uptime
What is load average?
What do these values represent?
Plain Text
1.20 0.80 0.50
CPU Utilization
How would you check CPU usage on Linux?
Memory Utilization
What command would you use to check memory utilization?
Swap Usage
What is swap?
Why is heavy swap usage usually bad?
Disk Management
df -h
What does df -h show?
du -sh
What does du -sh /var/log show?
Disk Full Troubleshooting
Filesystem is 100% full. What are the first three commands you would run?
Mount Points
How do you see mounted filesystems?
/etc/fstab
What is /etc/fstab used for?
What happens if there is a wrong entry in fstab?
Networking
ping
What does ping verify?
traceroute
What information does traceroute provide?
curl
How would you test a REST API endpoint?
wget
How would you download a file from Linux?
nslookup
How do you check DNS resolution for google.com?
dig
Difference between nslookup and dig?
hostname
How do you check the hostname of a server?
netstat / ss
Which command is preferred nowadays?
How do you check listening ports?
telnet
How would you test connectivity to port 443?
nc (netcat)
Why is nc often preferred over telnet?
SSH
SSH Authentication
How do you connect to a remote Linux server?
SSH Keys
Why are SSH keys preferred over passwords?
authorized_keys
What is the purpose of the authorized_keys file?
SSH Troubleshooting
SSH connection is failing. What are the first things you would check?
Shell Scripting
Variables
How do you define and use a variable?
if/else
Write a script that prints "Success" if a variable is greater than 10.
Loops
Difference between for and while loops?
Functions
Why do we use functions in shell scripts?
Exit Codes
What does $? return?
What does exit code 0 mean?
Positional Parameters
What are $1, $2, and $3?
Environment Variables
What is $PATH?
What is $HOME?
Text Processing
grep
Find all lines containing "ERROR".
awk
How would you print only the first column of a file?
sed
How do you replace all occurrences of "old" with "new"?
cut
How would you extract the first field from /etc/passwd?
sort
How would you sort a file alphabetically?
uniq
What does uniq do?
Why is it often used with sort?
wc
How do you count the number of lines in a file?
How do you count the number of words in a file?
