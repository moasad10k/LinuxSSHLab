
# Linux SSH Remote Access Lab

## Overview

This project demonstrates the setup of an Ubuntu Server virtual machine and remote access from a Windows machine using SSH and PuTTY. It focuses on Linux fundamentals, remote server administration, system monitoring, service management and troubleshooting relevant to IT Support and Data Centre Operations.

## Lab Environment

- Host OS: Windows
- Virtualisation: Oracle VirtualBox
- Guest OS: Ubuntu Server
- SSH Client: PuTTY
- SSH Server: OpenSSH
- Network Configuration: NAT with port forwarding
- SSH Port Forwarding: Host port 2222 to Guest port 22

## Lab Setup

### 1. Virtual Machine Configuration

Created an Ubuntu Server virtual machine using Oracle VirtualBox.

![Virtual Machine Configuration](screenshots/01VMConfiguration.png)

### 2. Ubuntu Server Installation

Installed Ubuntu Server and completed the initial system configuration.

![Ubuntu Server Installation](screenshots/02UbuntuInstallation.png)

### 3. Ubuntu Server Login

Successfully logged into the Ubuntu Server terminal.

![Ubuntu Server Login](screenshots/03UbuntuLogin.png)

## SSH Configuration and Remote Access

### 4. OpenSSH Installation

Installed and verified the OpenSSH server on Ubuntu.

![OpenSSH Installation](screenshots/04OpenSSHInstallation.png)

### 5. Server IP Address

Used `ip a` to identify the server's network interface and IP address.

The Ubuntu Server received the IP address `10.0.2.15` through the VirtualBox NAT network.

![Server IP Address](screenshots/05ServerIPAddress.png)

### 6. PuTTY SSH Connection

Configured VirtualBox port forwarding to allow SSH connections from Windows to Ubuntu.

- Host address: `localhost`
- Host port: `2222`
- Guest port: `22`
- Connection type: SSH

![PuTTY SSH Connection](screenshots/07PuTTYConnection.png)

### 7. Successful Remote Login

Successfully connected to the Ubuntu Server remotely using PuTTY and authenticated with the Ubuntu user account.

Also tested SSH connectivity using Windows Command Prompt.

## Linux Command-Line Practice

Practised essential Linux commands for user identification, system information, directory navigation and network interface information.

Commands covered:

- `whoami` – Displayed the current logged-in username.
- `hostname` – Displayed the server hostname.
- `pwd` – Displayed the current working directory.
- `ls -la` – Listed files, including hidden files, with detailed permissions and ownership information.
- `ip a` – Displayed network interfaces and IP addresses.

![Linux Command-Line Practice](screenshots/09LinuxCommands.png)

## System Monitoring and Service Management

Practised monitoring system resources, checking running processes and managing the SSH service.

Commands covered:

- `uptime` – Displayed system uptime and load averages.
- `df -h` – Checked filesystem disk space usage.
- `free -h` – Displayed memory and swap usage.
- `top` – Monitored running processes, CPU usage and memory usage.
- `sudo systemctl status ssh` – Checked the SSH service status.
- `sudo systemctl enable ssh` – Configured the SSH service to start automatically at boot.
- `sudo systemctl is-enabled ssh` – Verified SSH service enablement.

![System Monitoring](screenshots/10SystemMonitoring.png)

![SSH Service Status](screenshots/11SSHServiceStatus.png)

## Network Troubleshooting

Practised network diagnostics and simulated a network connectivity failure by disconnecting the VirtualBox network adapter.

The initial connectivity test returned `Network is unreachable`.

Identified the disconnected virtual network adapter as the cause, reconnected it and verified that network connectivity was restored.

Network commands covered:

- `ping -c 4 8.8.8.8` – Tested external IP connectivity.
- `ping -c 2 10.0.2.2` – Tested connectivity to the default gateway.
- `nslookup google.com` – Tested DNS resolution.
- `ip route` – Displayed the routing table and default gateway.
- `ip -br addr` – Displayed network interfaces and IP addresses in a brief format.

![Network Troubleshooting](screenshots/12NetworkTroubleshooting.png)

![Network Diagnostic Commands](screenshots/13NetworkCommands.png)

## SSH Troubleshooting

Simulated an SSH connection failure to practise service troubleshooting and recovery.

Stopped the SSH service using `sudo systemctl stop ssh`, but discovered that new SSH connections were still possible because `ssh.socket` remained active and could trigger the service when incoming connections arrived.

Stopped `ssh.socket` separately to prevent new SSH connections and verified that the socket became inactive.

Tested the connection using PuTTY and confirmed that the connection failed.

Restarted `ssh.socket`, verified that it was active and successfully reconnected to the Ubuntu Server using PuTTY.

Also verified that the SSH socket was enabled to start automatically at boot.

Screenshots:

![SSH Socket Stopped](screenshots/14SSHSocketStopped.png)

![PuTTY Connection Failure](screenshots/15PuTTYConnectionFailure.png)

![SSH Socket Restored](screenshots/16SSHSocketRestored.png)

![PuTTY Connection Restored](screenshots/17PuTTYConnectionRestored.png)

## Skills Practised

- Ubuntu Linux fundamentals
- Linux Command-Line Interface (CLI)
- SSH and OpenSSH
- Remote server access using PuTTY
- Linux system monitoring
- Linux service management using systemd
- Network connectivity troubleshooting
- DNS and IP connectivity testing
- Virtual machine administration
- Basic fault diagnosis and recovery
