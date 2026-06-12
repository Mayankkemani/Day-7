# Day 07 - Linux Services & SSH 🚀

## Overview

Today I learned how Linux services are managed using systemd and how SSH is used to securely access remote servers. I also practiced file transfer between my laptop and an AWS EC2 instance using SCP.

---

# 🐧 Linux Services

## Topics Covered

### What is a Service?

A service is a program that runs in the background and performs specific tasks.

Examples:

* Nginx
* SSH
* Docker
* Cron

---

## Service Management Commands

### Check Service Status

```bash
systemctl status nginx
```

### Start Service

```bash
sudo systemctl start nginx
```

### Stop Service

```bash
sudo systemctl stop nginx
```

### Restart Service

```bash
sudo systemctl restart nginx
```

### Reload Service

```bash
sudo systemctl reload nginx
```

### Enable Service at Boot

```bash
sudo systemctl enable nginx
```

### Disable Service at Boot

```bash
sudo systemctl disable nginx
```

---

## Service Monitoring

### View Failed Services

```bash
systemctl --failed
```

### View Service Logs

```bash
journalctl -u nginx
```

### View Last 20 Log Entries

```bash
journalctl -u nginx -n 20
```

### View Live Logs

```bash
journalctl -u nginx -f
```

---

# 🔐 SSH (Secure Shell)

## What is SSH?

SSH (Secure Shell) is used to securely connect and manage remote Linux servers.

Default Port:

```text
22
```

---

## Connect to EC2 Instance

```bash
ssh -i linux.pem ubuntu@EC2_PUBLIC_IP
```

Example:

```bash
ssh -i linux.pem ubuntu@15.xx.xx.xx
```

---

# 📂 SCP (Secure Copy)

## Upload File from Laptop to EC2

```bash
scp -i linux.pem kk.txt ubuntu@EC2_PUBLIC_IP:/home/ubuntu/
```

---

## Download File from EC2 to Laptop

```bash
scp -i linux.pem ubuntu@EC2_PUBLIC_IP:/home/ubuntu/kk.txt .
```

---

# 💡 Key Learning

### Linux Services

* systemd
* systemctl
* start
* stop
* restart
* reload
* enable
* disable
* journalctl

### SSH

* Secure Shell
* Port 22
* Remote Login
* EC2 Access

### SCP

* Upload files to server
* Download files from server
* Secure file transfer

---

# Real DevOps Use Cases

✅ Managing production services

✅ Troubleshooting failed services

✅ Accessing cloud servers remotely

✅ Uploading application files

✅ Downloading logs and backups

---

# Learning Summary

Today I learned how to manage Linux services using systemctl and monitor them using journalctl. I also connected to my AWS EC2 instance using SSH and transferred files between my laptop and the server using SCP.

---

# DevOps Roadmap Progress

```text
✅ Linux Commands
✅ File System
✅ Permissions
✅ Ownership (chown)
✅ Package Management
✅ Users & Groups
✅ Processes
✅ Services
✅ SSH

✅ Variables
✅ Data Types
✅ Input
✅ if-else
✅ For Loop
✅ While Loop
✅ Functions

🔜 Bash Scripting
🔜 Python Lists
🔜 Networking
🔜 Git
🔜 AWS
🔜 Docker
```

Day 07 Complete 🚀
