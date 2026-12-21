# Day 03 – Linux Commands Cheat Sheet

Today I practiced useful Linux commands for process management, file system operations, and networking troubleshooting.

## 1. Process Management Commands

These commands help us check and manage running processes in Linux.

| Command | Description |
|---|---|
| `ps aux` | Displays all running processes. |
| `top` | Monitors running processes and CPU/memory usage. |
| `htop` | Displays processes in an interactive view. |
| `pidof nginx` | Finds the PID of a running process. |
| `kill PID` | Sends a termination signal to a process. |
| `kill -9 PID` | Forcefully terminates a process. |
| `jobs` | Shows background and stopped jobs in the current shell. |
| `bg` | Runs a stopped job in the background. |
| `fg` | Brings a background job to the foreground. |

## 2. File System Commands

These commands help us create, view, search, and manage files and directories.

| Command | Description |
|---|---|
| `pwd` | Displays the current working directory. |
| `ls -l` | Lists files and directories with details. |
| `ls -a` | Shows all files, including hidden files. |
| `cd directory` | Changes the current directory. |
| `mkdir folder` | Creates a new directory. |
| `touch file.txt` | Creates an empty file. |
| `cp file.txt backup.txt` | Copies a file. |
| `mv file.txt folder/` | Moves a file to another directory. |
| `rm file.txt` | Deletes a file. |
| `cat file.txt` | Displays file contents. |
| `less file.txt` | Views a file one page at a time. |
| `find /path -name "file.txt"` | Searches for a file by name. |
| `grep "error" file.log` | Searches for a specific word in a file. |
| `du -sh folder/` | Displays the total size of a directory. |
| `df -h` | Checks available disk space. |

## 3. Networking Commands

These commands help us check network connectivity and troubleshoot network issues.

| Command | Description |
|---|---|
| `ip addr` | Displays network interfaces and IP addresses. |
| `ping google.com` | Checks connectivity to another host. |
| `dig google.com` | Checks DNS information for a domain. |
| `curl https://google.com` | Sends an HTTP request and displays the response. |
| `ss -tulnp` | Displays listening TCP/UDP ports and associated processes. |
| `ip route` | Displays the system's routing table. |

## 4. Log Monitoring Commands

Logs help us understand errors and troubleshoot services.

| Command | Description |
|---|---|
| `tail file.log` | Displays the last lines of a log file. |
| `tail -f file.log` | Continuously monitors new log entries. |
| `head file.log` | Displays the first lines of a file. |
| `journalctl` | Displays system logs. |
| `journalctl -u nginx` | Displays logs for the Nginx service. |
| `journalctl -f` | Continuously monitors new system logs. |

## 5. Useful System Information Commands

| Command | Description |
|---|---|
| `uname -a` | Displays Linux kernel and system information. |
| `uptime` | Shows how long the system has been running. |
| `free -h` | Displays RAM usage. |
| `whoami` | Displays the current username. |
| `history` | Displays previously executed commands. |

## Conclusion

Today I practiced Linux commands used for process management, file operations, networking, and log monitoring.

These commands are important for daily Linux administration and DevOps troubleshooting.

## Hashtags

#90DaysOfDevOps #TrainWithShubham #Linux #LinuxCommands #DevOps #LearningInPublic