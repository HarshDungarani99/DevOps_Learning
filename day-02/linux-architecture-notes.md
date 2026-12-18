# Day 02 – Linux Architecture, Processes, and systemd

## Linux Boot Process

Understands how Linux works under the hood

What happens when you turn on a computer?  
The process:  
Power ON: The computer receives electrical power.

1. BIOS / UEFI
   
   The machine starts and performs hardware initialization.
2. Bootloader (GRUB)
   
   Finds and loads the Linux kernel into memory.
3. Linux Kernel
   
   Initializes CPU, memory management, device drivers and other core components.
4. initramfs
   
   Provides temporary filesystem and tools needed to locate and mount the actual root filesystem.
5. systemd (PID 1)
   
   Starts and manages system services and targets.
6. Services start
   
   SSH, networking, logging, monitoring and other configured services start.
7. System ready
   
   You can connect using SSH and execute commands.

This entire process is called booting.

---

## 1. Linux Architecture

Linux has three main components:

### Kernel

- The kernel is the main part of the Linux operating system.
- It connects software with computer hardware.
- It manages CPU, RAM, disk, and other hardware.
- It also manages running processes.

**Example:** When an application needs memory (RAM), the kernel manages that request.

### User Space

- User space is where users run applications and commands.
- It allows users to interact with the Linux operating system.
- It includes shells, commands, and applications.

**Examples:** Terminal, Bash, SSH, `ls`, `mkdir`.

### Init / systemd

- Init is the first process started by the Linux kernel.
- In modern Linux systems, systemd is commonly used as the init system.
- systemd has PID 1.
- It starts and manages services when Linux boots.

---

## 2. Processes in Linux

### What is a process?

A process is a program that is currently running on a computer.

**Examples:**
- When you open a browser, a process is created.
- When you start an Nginx server, a process is created.

Every process has a unique Process ID (PID).

### How are processes created?

Linux uses the following system calls:

- `fork()` – Creates a new process from an existing process.
- `exec()` – Runs a new program by replacing the current process program.
- `wait()` – Allows a parent process to wait for its child process to finish.
- `exit()` – Ends a process.

### Process States

A process can have different states while running:

1. **Running (R):** The process is running or waiting for CPU time.
2. **Sleeping (S):** The process is waiting for something to happen.
3. **Uninterruptible Sleep (D):** The process is waiting for an operation, usually related to disk or other I/O, to finish.
4. **Stopped (T):** The process has been paused or stopped.
5. **Zombie (Z):** The process has finished running, but its parent has not collected its exit status yet.

---

## 3. What is systemd?

systemd is a system manager in Linux that starts and manages services.

It helps Linux start the required services when the computer boots.

### What does systemd do?

- Starts services during system startup.
- Stops and restarts services.
- Checks service status.
- Manages services automatically during boot.
- Collects service logs using journald.

### Useful systemd Commands

| Command | Description |
|---|---|
| `systemctl status nginx` | Checks whether Nginx is running. |
| `systemctl start nginx` | Starts Nginx. |
| `systemctl stop nginx` | Stops Nginx. |
| `systemctl restart nginx` | Restarts Nginx. |
| `systemctl enable nginx` | Starts Nginx automatically when the system boots. |
| `journalctl -u nginx` | Displays Nginx logs. |

---

## 4. Five Linux Commands I Will Use Daily

| Command | Purpose |
|---|---|
| `ps aux` | Shows running processes. |
| `top` | Checks CPU and memory usage of processes. |
| `free -h` | Checks available and used RAM. |
| `df -h` | Checks available disk space. |
| `systemctl status nginx` | Checks the status of the Nginx service. |

---

## Conclusion

Today I learned how Linux starts, how its main components work, how processes are created and managed, and how systemd manages services.

These concepts will help me understand Linux better and troubleshoot services in real-world DevOps environments.

## Hashtags

#90DaysOfDevOps #TrainWithShubham #Linux #LinuxArchitecture