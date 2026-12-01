# Linux SSH Remote Access Lab

## Project Overview
This project involves setting up an Ubuntu Server virtual machine using Oracle VirtualBox and remotely connecting to it from a Windows computer using PuTTY and SSH.

The aim is to develop practical Linux skills, understand remote server access, and practise basic troubleshooting relevant to IT Support and Data Centre Operations.

## Objectives
- Install Ubuntu Server in Oracle VirtualBox.
- Install and configure OpenSSH Server.
- Connect remotely from Windows using PuTTY.
- Practise basic Linux terminal commands.
- Check server resources and system status.
- Perform basic network connectivity checks.
- Troubleshoot common SSH connection issues.

## Lab Environment
- Host OS: Windows
- Virtualisation: Oracle VirtualBox
- Guest OS: Ubuntu Server
- SSH Client: PuTTY
- SSH Server: OpenSSH
- Network Configuration: To be confirmed during setup.

## Lab Setup

### Step 1 – Install Ubuntu Server
- Create a virtual machine in Oracle VirtualBox.
- Install Ubuntu Server.
- Complete the initial setup and verify that the server starts successfully.

### Step 2 – Install OpenSSH Server
- Update Ubuntu packages.
- Install OpenSSH Server.
- Check that the SSH service is running.

### Step 3 – Identify the Server IP Address
- Use Linux networking commands to identify the Ubuntu Server IP address.

### Step 4 – Connect Using PuTTY
- Open PuTTY on Windows.
- Enter the Ubuntu Server IP address.
- Select SSH and port 22.
- Establish the connection and log in.

## Linux Commands

| Command | Purpose |
|---|---|
| `whoami` | Display current user |
| `hostname` | Display computer name |
| `ip a` | Display network information |
| `uptime` | Check system uptime |
| `df -h` | Check disk usage |
| `free -h` | Check memory usage |
| `ls` | List files and directories |
| `pwd` | Display current directory |
| `systemctl status ssh` | Check SSH service status |
| `ping` | Test network connectivity |

## Troubleshooting Exercises

### Exercise 1 – SSH Connection Failure
- Stop the SSH service on Ubuntu.
- Attempt to connect using PuTTY.
- Investigate the connection failure.
- Restart the SSH service.
- Verify that remote access works again.

### Exercise 2 – Network Connectivity
- Check the Ubuntu Server IP address.
- Test network connectivity.
- Investigate any connection issues.

### Exercise 3 – Server Health Checks
- Check system uptime.
- Review memory usage.
- Check available disk space.
- Record the results.

## Skills Developed
- Ubuntu Linux fundamentals
- SSH remote access
- PuTTY configuration
- Linux command-line operations
- Network troubleshooting
- Linux service management
- Basic server monitoring
- Virtual machine administration

## Data Centre Relevance
This lab provides practical experience with Linux server environments, remote access, basic system monitoring, and troubleshooting. These are foundational skills relevant to Data Centre Operations and IT Support.

## Project Status
In Progress
