# Day 02 – Linux Architecture, Processes, and systemd

## 1. Linux Architecture

Linux has three important components:

- **Kernel:** The core of Linux. It manages CPU, memory, hardware, devices, and processes.
- **User Space:** The environment where users run applications, commands, and tools.
- **systemd (Init System):** The first userspace process started during boot. It manages system services and startup tasks.

## 2. Processes in Linux

- A process is a running instance of a program.
- Every process has a unique Process ID (PID).
- Linux creates processes using `fork()` and can replace their program using `exec()`.
- The kernel schedules processes to share CPU resources.

### Process States

- **Running (R):** Currently running or waiting for CPU time.
- **Sleeping (S):** Waiting for an event or resource.
- **Uninterruptible Sleep (D):** Waiting for certain I/O operations.
- **Stopped (T):** Temporarily paused.
- **Zombie (Z):** Process has finished, but its parent has not collected its exit status.

## 3. What is systemd?

- systemd is the init system used by many modern Linux distributions.
- It runs as PID 1.
- It starts and manages services during boot.
- It can start, stop, restart, and monitor services.
- It helps manage system logs and service dependencies.

Example commands:

```bash
systemctl status sshd
systemctl start sshd
systemctl restart sshd
systemctl enable sshd
```

## 4. Five Useful Linux Commands

| Command | Purpose |
|---|---|
| `ps aux` | View running processes |
| `top` | Monitor CPU and memory usage |
| `free -h` | Check memory usage |
| `systemctl status nginx` | Check service status |
| `journalctl -u nginx` | View service logs |

## 5. Why This Matters for DevOps

Understanding Linux architecture helps me troubleshoot application failures, investigate resource usage, manage services, and analyze system logs.

**My Day 02 takeaway:** Understanding processes and systemd is an important foundation for Linux administration and DevOps engineering.