# 06 — Linux Internals & Troubleshooting (Interview Bank)

This file contains **only Linux-related** questions and answers, including:
- Linux booting process (from your GitHub wiki + our interview bank)
- Linux operational tips (files, permissions, inodes, limits, services)
- Processes, performance tooling, and incident-style troubleshooting

---

## Linux Booting Process

### Q1. Describe the Linux boot process step by step.
**Answer:**  
1) **BIOS / UEFI** initializes hardware (POST) and selects the boot device.  
2) **MBR / GPT** provides the initial boot record / partitioning metadata used to find a bootloader.  
3) **Bootloader (GRUB)** loads the Linux kernel and initramfs and passes kernel parameters.  
4) **Kernel** initializes CPU, memory, drivers, and core subsystems.  
5) **initramfs / initrd** provides a temporary root filesystem and prepares/mounts the real root filesystem.  
6) **systemd (PID 1)** starts services based on the configured target (or SysV init on legacy systems).

Understanding these stages is essential for diagnosing early boot failures and “won’t boot” incidents.

---

### Q2. What is the MBR and what does it contain?
**Answer:**  
The **MBR (Master Boot Record)** is the first sector of a bootable disk (traditionally **512 bytes**) and contains:
- Boot loader code (typically **446 bytes**)
- Partition table (**64 bytes**)
- Boot signature / magic number (**2 bytes**)

---

### Q3. What does BIOS/UEFI do during boot?
**Answer:**  
It performs hardware initialization (POST), selects a boot device based on configuration, then transfers control to the bootloader stage.

---

### Q4. What does GRUB do, and where is its configuration typically stored?
**Answer:**  
GRUB is a bootloader that:
- Presents boot options
- Loads the selected kernel + initramfs into memory
- Passes kernel parameters

A common (legacy) configuration location is:
- `/boot/grub/grub.conf`

(Modern distros may use `/boot/grub2/` and generate configs from `/etc/default/grub`.)

---

### Q5. What are “runlevels” (SysV init), and what do they represent?
**Answer:**  
Runlevels define the system startup mode:
- **0**: Halt
- **1**: Single-user mode
- **2**: Multiuser, without NFS
- **3**: Full multiuser mode
- **4**: Unused
- **5**: X11 / graphical
- **6**: Reboot

systemd replaces runlevels with **targets**, but interviews still ask about runlevels.

---

### Q6. What are `/etc/rc.d/rc*.d/` directories and what do `S` and `K` scripts mean?
**Answer:**  
Each runlevel directory contains startup/shutdown scripts:
- `S*` scripts run during startup (**Start**)
- `K*` scripts run during shutdown (**Kill**)

---

### Q7. A system fails to boot after a kernel upgrade. How do you troubleshoot?
**Answer:**  
- Boot a known-good kernel from GRUB.  
- Verify `/boot` has the correct kernel + initramfs artifacts.  
- Rebuild initramfs if required drivers/filesystems aren’t present.  
- Chroot from rescue media if needed to reinstall kernel or bootloader.  
- Review early boot messages (console output / logs if accessible).  

Proceed methodically from firmware → bootloader → kernel → userspace.

---

## Linux Tips (Files, Permissions, and Common Admin Tasks)

### Q8. How do you compare the contents of two files?
**Answer:**  
```bash
diff file1 file2
```

---

### Q9. How do you safely truncate a file?
**Answer:**  
Common options:
```bash
> file
true > file
cat /dev/null > file
echo "" > file
truncate -s 0 file
```

---

### Q10. How do you delete a file?
**Answer:**  
```bash
rm file
# or
unlink file
```

---

### Q11. How do you list files ordered by timestamps?
**Answer:**  
- Modification time:
```bash
ls -lt
```
- Access time:
```bash
ls -ltu
```
- Metadata change time:
```bash
ls -ltc
```

---

### Q12. What are `chmod` and `chown`?
**Answer:**  
- `chmod`: change file permissions (mode bits)  
- `chown`: change file owner and group  

Permission bits are commonly represented as **read(4), write(2), execute(1)**.

---

### Q13. What is an inode and how do you check inode usage?
**Answer:**  
An inode stores file metadata.  
- Show inode for a file:
```bash
ls -i file
```
- Check inode availability:
```bash
df --inodes
```

---

### Q14. How do you inspect and change the system-wide file descriptor limit?
**Answer:**  
- Inspect current max:
```bash
cat /proc/sys/fs/file-max
```
- Set via `/etc/sysctl.conf`, for example:
```conf
fs.file-max = 100000
```
- Apply changes:
```bash
sysctl -p
```

---

### Q15. How do you see which files a process has open?
**Answer:**  
```bash
lsof -p <pid>
```
You can also use `fuser` to identify processes using a file or socket.

---

### Q16. Where are logs typically stored?
**Answer:**  
Most system logs are under:
```bash
/var/log/
```

---

### Q17. How do you manage services on Linux?
**Answer:**  
SysV style:
```bash
service <name> status|start|stop|restart
```
systemd style:
```bash
systemctl status|start|stop|restart <name>
```

---

### Q18. How do you add users/groups and inspect user info?
**Answer:**  
- Add user:
```bash
useradd <username>
```
- Add user to group(s):
```bash
usermod -a -G <groups> <username>
```
- Inspect user entry:
```bash
cat /etc/passwd | grep <username>
```
- Show user and groups:
```bash
id <username>
```

---

### Q19. What’s the difference between a hard link and a soft link?
**Answer:**  
- Soft link (symlink): points to a path
```bash
ln -s source softlink
```
- Hard link: additional directory entry pointing to the same inode
```bash
ln source hardlink
```

---

## Linux Networking Commands (Linux-side only)

### Q20. How do you view the routing table on Linux?
**Answer:**  
Preferred:
```bash
ip route show
```
Legacy/deprecated:
```bash
netstat -rn
route -n
```

---

### Q21. How do you check listening ports vs established connections?
**Answer:**  
Listening:
```bash
ss -anptu | grep -i list
```
Established:
```bash
ss -anptu | grep -i est
```

---

### Q22. How do you check if a firewall is enabled?
**Answer:**  
- Ubuntu:
```bash
ufw status
```
- RHEL-like (firewalld):
```bash
systemctl status firewalld
```

---

## Processes, Memory, and Performance

### Q23. What is a zombie process and how do you handle it?
**Answer:**  
A zombie process has exited but hasn’t been reaped by its parent.  
- Identify via `ps`/`top` (state `Z`)  
- Fix by addressing the parent process (often restart/fix parent)  

Zombies indicate application lifecycle issues.

---

### Q24. What is an orphan process?
**Answer:**  
An orphan process has lost its parent and is adopted by PID 1 (`systemd`).

---

### Q25. What happens when a Linux system runs out of memory?
**Answer:**  
- Reclaims caches  
- Uses swap (if configured)  
- If pressure persists, the **OOM killer** terminates processes  

In containers, exceeding memory limits often triggers immediate termination.

---

### Q26. What is load average?
**Answer:**  
Load average approximates the number of processes that are running or waiting (including uninterruptible I/O wait). High load with low CPU often indicates an I/O bottleneck.

---

### Q27. How do you debug a slow Linux system?
**Answer:**  
Use a structured approach:
- High-level view: `top` / `htop`
- Memory pressure: `vmstat`
- Disk I/O: `iostat`
- Per-process metrics: `pidstat`
- Kernel errors: `dmesg`

The goal is to identify the constrained resource before acting.

---

### Q28. What tools do you use to analyze historical Linux performance?
**Answer:**  
Common tools include:
- `sar` (from `sysstat`)
- `vmstat`
- `iostat`
- `mpstat`

---

### Q29. How do you check memory, CPU, and disk quickly?
**Answer:**  
- Memory:
```bash
free -h
cat /proc/meminfo
```
- VM stats:
```bash
vmstat 1 -w
```
- CPU per-core:
```bash
mpstat -P ALL
```
- Disk usage:
```bash
df -h
```
- I/O:
```bash
iostat
```

---

## Swap and Swappiness

### Q30. What is swap and what is “swappiness”?
**Answer:**  
Swap is disk-backed memory used under pressure. Swappiness (0–100) controls how aggressively the kernel uses swap.  
`vm.swappiness` is commonly tuned via sysctl.

---

## Disk / Capacity Incidents

### Q31. A production host reports 100% disk usage. How do you respond?
**Answer:**  
- Confirm space usage:
```bash
df -h
```
- Check inode exhaustion:
```bash
df --inodes
```
- Identify large paths:
```bash
du -xh / | sort -h | tail
```
- Clean up safely (logs, temp files, old artifacts)
- Implement prevention: alerts, log rotation, retention policies

---

## Reference: Common Ports

### Q32. What are common ports you should know?
**Answer:**  
Examples:
- FTP: 21
- SSH: 22
- SMTP: 25
- HTTP/HTTPS: 80/443
- SQL Server: 1433
- Oracle: 1521
- PostgreSQL: 5432
- MySQL: 3306

You can browse common mappings in:
```bash
cat /etc/services
```

---
