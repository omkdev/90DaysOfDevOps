# Day 03 – Linux Commands Cheat Sheet

## 1. Process Management

| Command | Usage |
|---|---|
| `ps aux` | Display all running processes. |
| `top` | Monitor CPU and memory usage in real time. |
| `htop` | Interactive process monitoring (if installed). |
| `pgrep nginx` | Find the PID of a process by name. |
| `pidof nginx` | Display the PID of a running program. |
| `kill PID` | Send a termination signal to a process. |
| `kill -9 PID` | Forcefully terminate a process. |
| `jobs` | List jobs running in the current shell. |

## 2. File System Management

| Command | Usage |
|---|---|
| `pwd` | Display the current directory. |
| `ls -lah` | List files, including hidden files, with details. |
| `cd /var/log` | Change the current directory. |
| `mkdir test` | Create a new directory. |
| `touch file.txt` | Create an empty file. |
| `cp file.txt backup.txt` | Copy a file. |
| `mv file.txt /tmp/` | Move a file. |
| `rm file.txt` | Delete a file. |
| `find /var/log -name "*.log"` | Find files by name. |
| `df -h` | Check filesystem disk usage. |
| `du -sh /var/log` | Check directory size. |
| `lsblk` | Display disks and partitions. |

## 3. Networking Troubleshooting

| Command | Usage |
|---|---|
| `ping google.com` | Check network connectivity. |
| `ip addr` | Display network interfaces and IP addresses. |
| `ip route` | Display the routing table. |
| `ss -tulnp` | Display listening TCP/UDP ports and processes. |
| `dig google.com` | Check DNS resolution (if installed). |
| `curl -I https://google.com` | Check HTTP response headers. |
| `traceroute google.com` | Trace the network path (if installed). |

## 4. Logs and Troubleshooting

| Command | Usage |
|---|---|
| `tail -f /var/log/messages` | Monitor log updates in real time. |
| `grep "error" file.log` | Search for errors in a file. |
| `journalctl -xe` | View recent system journal messages. |
| `systemctl status nginx` | Check the status of a service. |

## My Day 03 Takeaway

Linux commands help DevOps engineers investigate processes, manage files, troubleshoot networks, and identify application issues.

**My goal:** Practise these commands regularly so I can troubleshoot Linux systems confidently.