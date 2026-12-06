# Day 04 – Linux Practice: Processes and Services

## 1. Process Checks

| Command | Purpose |
|---|---|
| `ps aux` | Display running processes. |
| `ps aux --sort=-%cpu \| head` | Find processes using maximum CPU. |
| `top` | Monitor processes in real time. |
| `pgrep sshd` | Find SSH process IDs. |

### Practical Lab

```bash
ps aux | head
ps aux --sort=-%cpu | head
top
pgrep sshd
```

**My Observations:**
- Processes displayed:
- Highest CPU-consuming process:
- SSH process PID:

## 2. Service Checks

| Command | Purpose |
|---|---|
| `systemctl status sshd` | Check SSH service status. |
| `systemctl is-active sshd` | Check whether SSH is active. |
| `systemctl is-enabled sshd` | Check whether SSH starts at boot. |
| `systemctl list-units --type=service --state=running` | List running services. |

### Practical Lab

```bash
sudo systemctl status sshd
systemctl is-active sshd
systemctl is-enabled sshd
systemctl list-units --type=service --state=running
```

**My Observations:**
- SSH service status:
- SSH startup status:
- SSH Main PID:
- Other running services:

## 3. Log Checks

| Command | Purpose |
|---|---|
| `journalctl -u sshd` | Display SSH service logs. |
| `journalctl -u sshd -n 20` | Display latest 20 SSH log entries. |
| `journalctl -u sshd -f` | Monitor SSH logs live. |
| `sudo tail -n 50 /var/log/messages` | Display latest 50 system log lines. |

### Practical Lab

```bash
sudo journalctl -u sshd -n 20
sudo journalctl -u sshd -f
sudo tail -n 50 /var/log/messages
```

Press `Ctrl + C` to stop live log monitoring.

**My Observations:**
- Were SSH logs available?
- Did you find any errors?
- What information did the logs provide?

## 4. Mini Troubleshooting Exercise

**Scenario:** SSH service is not working.

Follow these troubleshooting steps:

### Step 1: Check service status

```bash
sudo systemctl status sshd
```

### Step 2: Inspect recent logs

```bash
sudo journalctl -u sshd -n 30
```

### Step 3: Check port 22

```bash
sudo ss -tulnp | grep ':22'
```

### Step 4: Validate SSH configuration

```bash
sudo sshd -t
```

No output generally indicates valid SSH configuration syntax.

**Troubleshooting Notes:**
- Service status:
- Port 22 status:
- Configuration validation:
- Possible issue identified:

## 5. Day 04 Practice Summary

| Activity | My Observation |
|---|---|
| Process inspection | |
| CPU usage | |
| SSH service status | |
| SSH startup status | |
| SSH logs | |
| Port 22 | |

## 6. What I Learned

- How to inspect Linux processes.
- How to check and understand systemd services.
- How to investigate service logs.
- How to troubleshoot basic SSH issues.

**My Day 04 Takeaway:**

Today I practised Linux process management, inspected the SSH service, and explored system logs. I learned how to check service health and investigate basic Linux troubleshooting issues.

**Learn. Practise. Troubleshoot. Repeat.**

#90DaysOfDevOps #DevOpsKaJosh #TrainWithShubham