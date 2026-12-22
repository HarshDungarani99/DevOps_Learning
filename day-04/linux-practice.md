# Day 04 – Linux Practice: Processes and Services

Today I practiced Linux commands to check running processes, inspect systemd services, and read system logs.

## 1. Process Checks

A process is a program that is currently running on a Linux system.

### Command 1: Check running processes

**Command:**
```bash
ps aux
```

**Output (example):**
```text
USER       PID  %CPU %MEM  COMMAND
root         1   0.0  0.2  /sbin/init
root       650   0.0  0.1  /usr/sbin/cron
root       720   0.0  0.3  /usr/sbin/sshd
user      1200   1.2  0.5  bash
```

**What I learned:**
- `USER` – User who started the process.
- `PID` – Unique ID of the process.
- `%CPU` – CPU usage.
- `%MEM` – Memory usage.
- `COMMAND` – Name of the running program.

### Command 2: Monitor processes in real time

**Command:**
```bash
top
```

**Output (example):**
```text
top - 10:30:15 up 2 days,  3:20
Tasks: 120 total,  1 running, 119 sleeping
%Cpu(s):  5.0 us,  2.0 sy, 93.0 id
MiB Mem :  7980 total,  2500 free

 PID USER      %CPU %MEM COMMAND
1200 user       2.0  1.5 bash
 650 root       0.5  0.2 cron
 720 root       0.2  0.3 sshd
```

**What I learned:**
- `top` displays running processes.
- It shows CPU and memory usage.
- It helps identify processes consuming high resources.
- Press `q` to exit.

---

## 2. Service Checks

A service is a background program that performs a specific task on a Linux system.

systemd manages services and controls their startup and shutdown.

For practice, I am using the SSH service.

### Command 3: Check SSH service status

**Command:**
```bash
sudo systemctl status ssh
```

**Output (example):**
```text
● ssh.service - OpenBSD Secure Shell server
     Loaded: loaded
     Active: active (running)
       Docs: man:sshd(8)

Main PID: 720 (sshd)
```

**What I learned:**
- `Loaded` – Shows whether the service configuration is loaded.
- `Active: active (running)` – Means the SSH service is running.
- `Main PID` – Shows the main process ID of the service.

### Command 4: List running services

**Command:**
```bash
systemctl list-units --type=service --state=running
```

**Output (example):**
```text
UNIT             LOAD   ACTIVE SUB     DESCRIPTION
cron.service     loaded active running Regular background program
ssh.service      loaded active running OpenBSD Secure Shell server
dbus.service     loaded active running D-Bus System Message Bus

3 loaded units listed.
```

**What I learned:**

This command displays services that are currently running on the Linux system.

---

## 3. Log Checks

Logs are records of events happening inside the Linux system. They help us identify errors and troubleshoot problems.

### Command 5: Check SSH service logs

**Command:**
```bash
sudo journalctl -u ssh
```

**Output (example):**
```text
Dec 22 10:15:10 ubuntu sshd[720]: Server listening on 0.0.0.0 port 22.
Dec 22 10:15:10 ubuntu sshd[720]: Server listening on :: port 22.
Dec 22 10:20:15 ubuntu sshd[850]: Accepted password for user.
Dec 22 10:20:15 ubuntu sshd[850]: pam_unix(sshd:session): session opened.
```

**What I learned:**

- `journalctl` is used to view system logs.
- `-u ssh` filters logs for the SSH service.
- Logs help us understand service activity and identify errors.

### Command 6: Display the latest 20 SSH log entries

**Command:**
```bash
sudo journalctl -u ssh -n 20 --no-pager
```

**Output (example):**
```text
Dec 22 10:15:10 ubuntu sshd[720]: Server started.
Dec 22 10:20:15 ubuntu sshd[850]: Accepted password for user.
Dec 22 10:25:30 ubuntu sshd[900]: Connection closed.
```

**What I learned:**

- `-n 20` displays the latest 20 log entries.
- `--no-pager` displays the output directly in the terminal.
- It helps us check recent service activity quickly.

---

## 4. Mini Troubleshooting Flow

**Scenario: SSH service is not working.**

If I cannot connect to a Linux server using SSH, I will follow these steps.

### Step 1: Check SSH service status

```bash
sudo systemctl status ssh
```

If the service is inactive, I need to investigate why it stopped.

### Step 2: Check SSH service logs

```bash
sudo journalctl -u ssh -n 50 --no-pager
```

This helps identify errors related to the SSH service.

### Step 3: Start the SSH service

```bash
sudo systemctl start ssh
```

This starts the SSH service if it is stopped.

### Step 4: Check service status again

```bash
sudo systemctl status ssh
```

**Expected result:**
```text
Active: active (running)
```

### Step 5: Check whether SSH is listening on port 22

```bash
sudo ss -tulnp | grep :22
```

**Output (example):**
```text
tcp LISTEN 0 128 0.0.0.0:22 0.0.0.0:* users:(("sshd",pid=720))
```

This confirms that the SSH server is listening on port 22.

**Note:** If SSH is still not working, check the firewall, security group, network connectivity, and SSH configuration.

---

## 5. What I Learned Today

1. How to check running processes using `ps aux`.
2. How to monitor CPU and memory usage using `top`.
3. How to check service status using `systemctl`.
4. How to list running services in Linux.
5. How to read service logs using `journalctl`.
6. How to follow basic troubleshooting steps when an SSH service is not working.

## Conclusion

Today I practiced Linux process management, systemd services, and log monitoring.

I understood how to check whether a process or service is running and how logs help identify problems.

These commands are useful for Linux administration and daily DevOps troubleshooting.

## Hashtags

#90DaysOfDevOps #TrainWithShubham #Linux #LinuxCommands #LinuxAdministration #DevOps #LearningInPublic