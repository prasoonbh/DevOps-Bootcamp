Excellent idea. As a DevOps Engineer, documentation is as important as implementation. Good documentation helps you revise quickly, onboard teammates, and maintain infrastructure consistently.
Below is a detailed, note-ready document. You can copy and paste it directly into your notes.
Linux for DevOps - Workshop 1
AWS EC2 Ubuntu 22.04 Server Setup & Initial Server Verification
Objective
The objective of this workshop is to provision an Ubuntu 22.04 LTS EC2 instance on AWS Free Tier, configure secure SSH access using a PEM key pair, and perform the initial server verification tasks that every DevOps Engineer performs after receiving a new Linux server.
Environment Details
Parameter
	
Value


Cloud Provider
	
AWS


Service
	
EC2


Operating System
	
Ubuntu Server 22.04 LTS


Instance Type
	
t2.micro


Access Method
	
SSH


Authentication
	
RSA Private Key (.pem)


User
	
ubuntu
Task 1 : Connect to the EC2 Instance
Objective
Securely access the Ubuntu EC2 instance from a Windows laptop using SSH.
Command
ssh -i "C:\Users\YourUsername\Desktop\my-ssh.pem" ubuntu@<Public-IP>

Example
ssh -i "C:\Users\praso\Desktop\my-ssh.pem" ubuntu@13.203.199.87

Command Breakdown
ssh
Secure Shell (SSH) is a protocol used to securely access a remote Linux machine over the network.
Syntax
ssh user@server-ip

-i
The -i option specifies the identity file (private key) used for authentication.
Syntax
ssh -i private-key.pem

Without the correct private key, the server will reject the connection.
my-ssh.pem
This is the private key generated while creating the EC2 instance.
Important Points
Never share this file.
Store it securely.
AWS allows downloading it only once.
This key authenticates you without using a password.
ubuntu
This is the default username for Ubuntu EC2 instances.
Different AMIs use different usernames.
Operating System
	
Username


Ubuntu
	
ubuntu


Amazon Linux
	
ec2-user


RHEL
	
ec2-user


Debian
	
admin


CentOS
	
centos
Public IP Address
Example
13.203.199.87

This is the public IPv4 address assigned to the EC2 instance and is used to access the server over the Internet.
Expected Output
Welcome to Ubuntu 22.04 LTS

ubuntu@ip-172-31-12-14:~$

This indicates a successful SSH connection.
Task 2 : Verify the Logged-in User
Objective
Confirm the identity of the current Linux user.
Command
whoami

Sample Output
ubuntu

Explanation
The whoami command displays the username of the current logged-in user.
Why is this important?
Many administrative tasks require knowing which user is executing commands.
For example:
Installing software
Editing configuration files
Running scripts
Managing services
Task 3 : Display the Current Working Directory
Objective
Determine the current location in the Linux filesystem.
Command
pwd

Sample Output
/home/ubuntu

Explanation
pwd stands for Print Working Directory.
It displays the absolute path of your current directory.
Directory Breakdown
/
│
├── home
│      │
│      └── ubuntu

Meaning
/ → Root directory
/home → Home directories of users
/home/ubuntu → Home directory of the ubuntu user
Task 4 : List Files and Directories
Objective
Display the contents of the current directory.
Basic Command
ls

Output
Documents
Downloads
notes.txt

Explanation
The ls command lists all visible files and folders.
Long Listing
ls -l

Sample Output
-rw-r--r-- 1 ubuntu ubuntu 200 Jul 20 notes.txt

Explanation of Columns
-rw-r--r--

Permission bits
1

Number of hard links
ubuntu

Owner
ubuntu

Group
200

File size (bytes)
Jul 20

Last modified date
notes.txt

File name
Show Hidden Files
ls -la

Hidden Files
Linux hides configuration files by prefixing them with a dot ( .).
Example
.bashrc
.profile
.ssh

Task 5 : Check Operating System Information
Command
cat /etc/os-release

Explanation
cat displays the contents of a file.
/etc/os-release stores information about the installed Linux distribution.
Sample Output
NAME="Ubuntu"
VERSION="22.04 LTS"

Why is this useful?
Before installing packages or troubleshooting, you should know:
Distribution
Version
Package manager
Task 6 : Check Hostname
Command
hostname

Sample Output
ip-172-31-12-14

Explanation
The hostname uniquely identifies the Linux machine on the network.
Task 7 : Check Kernel Information
Command
uname -a

Explanation
uname displays kernel and operating system information.
Output Contains
Kernel Version
Machine Architecture
Build Information
Hostname
Task 8 : CPU Information
Command
lscpu

Important Information
CPU Model
Number of CPUs
Virtualization
Architecture
Task 9 : Memory Information
Command
free -h

Explanation
Displays RAM usage.
Option
-h

means Human Readable.
Sample Output
Total
Used
Free
Shared
Buff/Cache
Available

Task 10 : Disk Usage
Command
df -h

Explanation
Displays filesystem disk usage.
The -h option displays values in KB, MB, or GB instead of raw bytes.
Useful Columns
Filesystem
Size
Used
Available
Mounted On
Task 11 : View Attached Disks
Command
lsblk

Explanation
Lists all attached storage devices.
Example
xvda
└── xvda1

In AWS, this typically represents the EBS volume attached to the instance.
Task 12 : Display IP Address
Command
ip addr

Alternative
hostname -I

Purpose
Shows all network interfaces and assigned IP addresses.
Common interfaces include:
lo → Loopback
ens5 → Primary network interface
Task 13 : View Running Processes
Command
ps -ef

Explanation
Displays all currently running processes.
Useful columns include:
PID (Process ID)
User
CPU Time
Command
Task 14 : Real-Time Process Monitoring
Command
top

Purpose
Displays real-time information about:
CPU usage
Memory usage
Running processes
System load
Exit
Press
q

Task 15 : Check Logged-In Users
Command
who

Purpose
Shows users currently logged into the server.
Task 16 : Update Package Repository
Command
sudo apt update

Explanation
Downloads the latest package index from Ubuntu repositories.
It does not install updates.
Task 17 : Upgrade Installed Packages
Command
sudo apt upgrade -y

Explanation
Installs the latest versions of all installed packages.
Option
-y

Automatically answers Yes to prompts.
Task 18 : Check SSH Service
Command
sudo systemctl status ssh

Purpose
Verifies that the SSH service is:
Installed
Active
Running
Exit
Press
q

Task 19 : View System Logs
Command
sudo journalctl -xe

Purpose
Displays detailed system logs useful for troubleshooting:
Service failures
Authentication events
System errors
Task 20 : Create a Directory
Command
mkdir DevOps-Lab

Explanation
Creates a new directory named DevOps-Lab.
Verify:
ls

Task 21 : Navigate into the Directory
Command
cd DevOps-Lab

Verify
pwd

Expected output:
/home/ubuntu/DevOps-Lab

Task 22 : Create Files
Commands
touch notes.txt

touch app.log

Explanation
touch creates an empty file if it does not already exist.
Task 23 : Write Data to a File
Overwrite
echo "Welcome to DevOps" > notes.txt

The > operator creates the file (if needed) and replaces its contents.
Append
echo "Linux Practice Day 1" >> notes.txt

The >> operator adds content to the end of the file without removing existing text.
Read the File
cat notes.txt

Task 24 : Copy a File
Command
cp notes.txt backup.txt

Explanation
Creates a duplicate named backup.txt while leaving the original unchanged.
Task 25 : Rename or Move a File
Command
mv backup.txt backup_notes.txt

Explanation
mv is used to rename files or move them to another directory.
Task 26 : Delete a File
Command
rm backup_notes.txt

Explanation
Deletes the specified file permanently.
Use rm with caution, as deleted files are not moved to a recycle bin.
Task 27 : Search for Files
Command
find /home/ubuntu -name "*.txt"

Explanation
Searches recursively under /home/ubuntu for files ending with .txt.
Task 28 : Search for Text Inside a File
Command
grep "DevOps" notes.txt

Explanation
grep searches for lines containing the specified text within a file.
Summary of Commands Learned
ssh
whoami
pwd
ls
ls -l
ls -la
cat
hostname
uname -a
lscpu
free -h
df -h
lsblk
ip addr
ps -ef
top
who
sudo apt update
sudo apt upgrade -y
systemctl status ssh
journalctl -xe
mkdir
cd
touch
echo
cp
mv
rm
find
grep
Command
	
Purpose


Connect to a remote Linux server
	




Display the current user
	




Show the current directory
	




List files and directories
	




Detailed directory listing
	




Show hidden files
	




Display file contents
	




Show the system hostname
	




Display kernel and system information
	




Show CPU details
	




Show memory usage
	




Display disk usage
	




List block storage devices
	




Show network interfaces and IP addresses
	




List running processes
	




Real-time process monitoring
	




Show logged-in users
	




Refresh package index
	




Upgrade installed packages
	




Check the SSH service status
	




View detailed system logs
	




Create a directory
	




Change the current directory
	




Create an empty file
	




Write text to a file or terminal
	




Copy files
	




Rename or move files
	




Delete files
	




Search for files
	




Search for text within files
	


Workshop Outcome
After completing this workshop, you should be able to:
Connect securely to an AWS EC2 Ubuntu instance using SSH and a .pem key.
Understand the basic Linux filesystem layout and navigate between directories.
Inspect system information such as CPU, memory, disk, hostname, and network configuration.
Perform common file and directory operations.
Check the status of system services and review logs.
Update the operating system packages.
Use essential Linux commands that form the foundation for day-to-day DevOps work.
This documentation serves as your baseline reference. Every future workshop (users, permissions, networking, shell scripting, Docker, Jenkins, Kubernetes, etc.) will build upon these concepts.