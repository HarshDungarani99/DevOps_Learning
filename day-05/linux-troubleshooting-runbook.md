# Day 05 – Linux Troubleshooting Drill: CPU, Memory, and Logs

## Target Service

**Service:** SSH (Secure Shell)

SSH allows us to connect to a Linux server remotely.

Today I performed basic health checks to understand CPU, memory, disk, network, and SSH service logs.

---

## 1. Environment Basics

### Command 1: Check Linux system information

```bash
uname -a
```

**Output (example):**
```text
Linux ubuntu 6.8.0-45-generic #45-Ubuntu SMP x86_64 GNU/Linux
```

**Observation:** This command displays the Linux kernel version, hostname, and system architecture.

### Command 2: Check Linux distribution

```bash
cat /etc/os-release
```

**Output (example):**
```text
NAME="Ubuntu"
VERSION="24.04 LTS"
ID=ubuntu
VERSION_ID="24.04"
```

**Observation:** My system is running Ubuntu 24.04 LTS.

---

## 2. Filesystem Sanity Check

### Command 3: Create a temporary directory and file

```bash
mkdir -p /tmp/runbook-demo
```

**Output:**
```text
(No output)
```

**Observation:** The temporary directory was created successfully.

### Command 4: Copy a file and check it

```bash
cp /etc/hosts /tmp/runbook-demo/hosts-copy && ls -l /tmp/runbook-demo
```

**Output (example):**
```text
-rw-r--r-- 1 user user 220 Dec 23 10:30 hosts-copy
```

**Observation:** The hosts file was copied successfully into the temporary directory.

---

## 3. CPU and Memory Checks

### Command 5: Check CPU and memory usage

```bash
top
```

**Output (example):**
```text
top - 10:30:15 up 2 days, 3:20
Tasks: 120 total, 1 running, 119 sleeping
%Cpu(s): 5.0 us, 2.0 sy, 93.0 id
MiB Mem: 7980 total, 2500 free, 3500 used
```

**Observation:**
- CPU usage is low because 93% CPU time is idle.
- The system has available memory.
- No unusually high resource usage is visible in this snapshot.

Press `q` to exit.

### Command 6: Check memory usage

```bash
free -h
```

**Output (example):**
```text
               total    used    free   shared
Mem:           7.8Gi   3.4Gi   2.1Gi   200Mi
Swap:          2.0Gi   0.0Gi   2.0Gi
```

**Observation:** This command displays total, used, and available RAM and swap memory.

---

## 4. Disk and I/O Checks

### Command 7: Check disk space

```bash
df -h
```

**Output (example):**
```text
Filesystem      Size  Used Avail Use%
/dev/sda1        50G   20G   28G  42%
tmpfs           1.6G     0  1.6G   0%
```

**Observation:** The main disk has 42% usage. There is enough available disk space.

### Command 8: Check log directory size

```bash
sudo du -sh /var/log
```

**Output (example):**
```text
250M    /var/log
```

**Observation:** The `/var/log` directory uses approximately 250 MB of disk space.

### Command 9: Check system activity

```bash
vmstat 1 3
```

**Output (example):**
```text
procs -----------memory---------- ---swap-- -----io---- -system-- ------cpu-----
 r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa
 1  0      0 2100000 120000 900000    0    0     2     5  100  200  5  2 92  1
```

**Observation:** This command displays CPU, memory, and disk I/O activity. The CPU is mostly idle and there is very little I/O activity.

---

## 5. Network Checks

### Command 10: Check listening ports

```bash
sudo ss -tulpn
```

**Output (example):**
```text
Netid State  Local Address:Port
tcp   LISTEN 0.0.0.0:22
tcp   LISTEN 127.0.0.1:3306
```

**Observation:**
- Port 22 is used by SSH.
- Port 3306 is commonly used by MySQL.
- LISTEN means a service is waiting for incoming connections.

### Command 11: Check network connectivity

```bash
ping -c 4 google.com
```

**Output (example):**
```text
64 bytes from google.com: icmp_seq=1 ttl=117 time=20 ms
64 bytes from google.com: icmp_seq=2 ttl=117 time=21 ms
64 bytes from google.com: icmp_seq=3 ttl=117 time=19 ms
64 bytes from google.com: icmp_seq=4 ttl=117 time=20 ms

4 packets transmitted, 4 received, 0% packet loss
```

**Observation:** The system can reach Google successfully. There is no packet loss in this example.

---

## 6. SSH Service Logs

### Command 12: Check SSH service logs

```bash
sudo journalctl -u ssh -n 50 --no-pager
```

**Output (example):**
```text
Dec 23 10:15:10 ubuntu sshd[720]: Server listening on port 22.
Dec 23 10:20:15 ubuntu sshd[850]: Accepted password for user.
Dec 23 10:25:30 ubuntu sshd[900]: Connection closed.
```

**Observation:**
- SSH is listening on port 22.
- A user successfully connected.
- The logs help us understand SSH activity.

### Command 13: Check recent authentication logs

```bash
sudo tail -n 50 /var/log/auth.log
```

**Output (example):**
```text
Dec 23 10:20:15 ubuntu sshd[850]: Accepted password for user.
Dec 23 10:20:15 ubuntu sshd[850]: pam_unix(sshd:session): session opened.
Dec 23 10:25:30 ubuntu sshd[900]: Connection closed.
```

**Observation:** Authentication logs show SSH login activity and help identify failed or successful login attempts.

---

## 7. Quick Findings

After checking the system, my findings are:

- **CPU:** CPU usage is normal.
- **Memory:** Available RAM is sufficient.
- **Disk:** Disk usage is 42%, so there is enough free space.
- **Network:** Internet connectivity is working.
- **SSH:** SSH is listening on port 22.
- **Logs:** SSH logs show service activity without obvious errors in the example output.

## 8. If This Worsens

If the SSH service starts experiencing problems, I would take these steps:

**1. Check service status and logs**

```bash
sudo systemctl status ssh
sudo journalctl -u ssh -n 100 --no-pager
```

Identify errors before making changes.

**2. Validate SSH configuration and restart if necessary**

```bash
sudo sshd -t
sudo systemctl restart ssh
```

The first command checks SSH configuration syntax. If the configuration is valid and a restart is appropriate, restart the service.

**3. Investigate further**

```bash
top
free -h
df -h
sudo ss -tulpn
```

Check CPU, memory, disk, and network conditions to find the cause. If necessary, collect detailed process information using `strace`.

---

## Conclusion

Today I learned how to perform basic Linux troubleshooting by checking CPU, memory, disk space, network connectivity, and service logs.

I also learned that checking logs and system resources before restarting a service helps identify the actual problem.

This practice will help me build a systematic troubleshooting approach as a DevOps engineer.

## Hashtags

#90DaysOfDevOps #TrainWithShubham #Linux #LinuxTroubleshooting #LinuxCommands #DevOps #LearningInPublic