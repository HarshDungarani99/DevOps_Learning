# Day 04 – Linux Practice: Processes and Services

Today I practiced Linux commands to check running processes, inspect systemd services, and monitor system logs.

## 1. Process Checks

Processes are programs currently running on a Linux system.

### Command 1: Check running processes

```bash
ps aux
```

**Purpose:** Displays all running processes with their PID, CPU usage, and memory usage.

**My observation:** I can see the running processes and their resource usage.

### Command 2: Monitor processes

```bash
top
```

**Purpose:** Displays running processes in real time and shows CPU and memory usage.

**My observation:** I can monitor which processes are using more system resources.

Press `q` to exit the top command.

---

## 2. Service Checks

systemd manages services in Linux. I used SSH as an example service.

### Command 3: Check SSH service status

```bash
sudo systemctl status ssh
```

**Purpose:** Checks whether the SSH service is running.

**My observation:** I can see the service status, whether it is active or inactive, and other service details.

Note: On some Linux distributions, the service name may be `sshd` instead of `ssh`.

### Command 4: List running services

```bash
systemctl list-units --type=service --state=running
```

**Purpose:** Displays all currently running system services.

**My observation:** I can identify which services are currently running on my system.

---

## 3. Log Checks

Logs help us understand what is happening inside the system and identify errors.

### Command 5: Check SSH service logs

```bash
sudo journalctl -u ssh
```

**Purpose:** Displays logs related to the SSH service.

**My observation:** I can check service events and identify possible errors.

### Command 6: Display recent SSH logs

```bash
sudo journalctl -u ssh -n 20
```

**Purpose:** Displays the latest 20 log entries for the SSH service.

**My observation:** I can focus on recent service activity instead of reading all logs.

---

## 4. Mini Troubleshooting Flow

**Scenario:** Suppose the SSH service is not working.

I would follow these steps:

1. Check the SSH service status.

   ```bash
   sudo systemctl status ssh
   ```

2. If the service is inactive, try starting it.

   ```bash
   sudo systemctl start ssh
   ```

3. Check the service status again.

   ```bash
   sudo systemctl status ssh
   ```

4. If the problem continues, inspect the service logs.

   ```bash
   sudo journalctl -u ssh -n 50
   ```

5. Check whether SSH is listening on port 22.

   ```bash
   sudo ss -tulnp | grep :22
   ```

This basic troubleshooting flow helps me identify whether the SSH service is running and investigate possible issues.

---

## Conclusion

Today I practiced checking Linux processes, inspecting systemd services, and reading system logs.

I learned how to use `ps`, `top`, `systemctl`, and `journalctl` to understand what is happening inside a Linux system.

These commands are useful for basic Linux administration and DevOps troubleshooting.

## Hashtags

#90DaysOfDevOps #TrainWithShubham #Linux #LinuxCommands #DevOps #LearningInPublic