# Day 05 – Linux Troubleshooting Runbook

## 1. Target Service

- **Operating System:** Red Hat Enterprise Linux 9
- **Target Service:** SSH (`sshd`)
- **Objective:** Investigate CPU, memory, disk, network, and service logs.

## 2. Environment Basics

### Command 1: Kernel Information

```bash
uname -a
```

**Observation:** [Write your actual output and kernel version.]

### Command 2: OS Information

```bash
cat /etc/os-release
```

**Observation:** [Write your RHEL version.]

## 3. Filesystem Sanity

### Command 3: Create Temporary Directory

```bash
mkdir -p /tmp/runbook-demo
```

**Observation:** [Was the directory created successfully?]

### Command 4: Copy Hosts File

```bash
cp /etc/hosts /tmp/runbook-demo/hosts-copy
ls -l /tmp/runbook-demo
```

**Observation:** [Was the file copied successfully?]

### Command 5: Check Disk Usage

```bash
df -h
```

**Observation:** [Record the filesystem with the highest usage.]

### Command 6: Check Log Directory Size

```bash
sudo du -sh /var/log
```

**Observation:** [Record the size of /var/log.]

## 4. CPU and Memory Snapshot

### Command 7: Monitor Processes

```bash
top
```

**Observation:** [Record CPU usage and load average.]

### Command 8: Find CPU-Intensive Processes

```bash
ps aux --sort=-%cpu | head
```

**Observation:** [Record the process using the most CPU.]

### Command 9: Check Memory

```bash
free -h
```

**Observation:** [Record total and available RAM.]

## 5. Disk and I/O Snapshot

### Command 10: Check Disk Space

```bash
df -h
```

**Observation:** [Record disk usage percentage.]

### Command 11: Check System Activity

```bash
vmstat 1 5
```

**Observation:** [Check CPU idle time, I/O wait, and swap activity.]

## 6. Network Snapshot

### Command 12: Check Listening Ports

```bash
sudo ss -tulnp
```

**Observation:** [Check whether SSH is listening on port 22.]

### Command 13: Test Connectivity

```bash
ping -c 4 8.8.8.8
```

**Observation:** [Record whether connectivity worked and packet loss.]

## 7. Service Logs

### Command 14: Inspect SSH Logs

```bash
sudo journalctl -u sshd -n 50
```

**Observation:** [Record any errors or warnings.]

### Command 15: Monitor SSH Logs

```bash
sudo journalctl -u sshd -f
```

**Observation:** [Record what you observed.]

### Command 16: Inspect Authentication Logs

```bash
sudo tail -n 50 /var/log/secure
```

**Observation:** [Record any authentication failures or unusual events.]

## 8. Quick Findings

| Area | Observation |
|---|---|
| Operating System | [Your RHEL version] |
| CPU | [Your observation] |
| Memory | [Your observation] |
| Disk | [Your observation] |
| Network | [Your observation] |
| SSH Service | [Active / Inactive] |
| SSH Logs | [Your observation] |

## 9. If This Worsens

If the SSH service or server performance gets worse, I would:

1. Collect service status, process information, and system logs before making changes.
2. Investigate CPU, memory, disk I/O, firewall rules, and network connectivity.
3. If necessary, plan a controlled service restart or escalate the issue after collecting diagnostic information.

## 10. What I Learned

- How to capture a Linux system health snapshot.
- How to investigate CPU and memory usage.
- How to inspect disk usage and I/O activity.
- How to check listening ports and network connectivity.
- How to investigate SSH service logs.

**My Day 05 Takeaway:**

Today I practised a basic Linux troubleshooting workflow. I learned to collect system information, investigate resource usage, inspect service logs, and document findings in a runbook.

**Learn. Practise. Troubleshoot. Repeat.**

#90DaysOfDevOps #DevOpsKaJosh #TrainWithShubham