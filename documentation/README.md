# Fedora Linux System Administration and Security

Kevin Somian | SAT2711 Linux Fundamentals

## Purpose

For our final project my partner and I used Fedora Linux 40 Workstation on a shared VMware vSphere virtual machine. We wanted to see if we could use a Linux system with a graphical desktop and still do the kind of administration work that would normally be done on a server. We kept the VM isolated from the internet.

## User accounts and security

We verified that our main account could use sudo and created a regular account named labuser. We checked the account and home directory permissions using id and ls -ld.

We started OpenSSH and enabled it at startup using systemctl. The service was running, although we did not test a remote SSH login from another computer.

We also moved the ens192 interface from the FedoraWorkstation firewall zone to the more restrictive public zone and saved the setting in the NetworkManager connection profile. We checked that firewalld was enabled and SELinux was enforcing.

systemctl is-enabled firewalld  
getenforce

We did not complete a separate firewall persistence test after reboot.

## Monitoring and automation

We created a Bash script called health-check.sh that displays the date, uptime, memory usage, disk usage and failed services. We set up cron to run the script at 8:00 AM daily and save the output to a log.

At first the cron entry pointed to sat2711-projects instead of sat2711-project. We corrected the path and manually verified the script and log. We did not confirm an actual scheduled 8:00 AM run.

## Backup and restoration

We created backup.sh to compress our project files using tar and gzip. We gave each archive a timestamp and stored it outside the original project directory. We listed the archive contents and restored them to a separate folder.

We compared the restored files with the originals using diff -rq. No differences were returned. This was important because creating a backup is not useful if we cannot restore the data.

[Backup script successfully creates and verifies the archive](../screenshots/backup-verification.png)

## Troubleshooting a failed service

During our health check we noticed that mcelog.service had failed. We investigated using these commands.

systemctl status mcelog --no-pager  
lscpu

The service did not support the AMD processor family presented to our virtual machine. This helped us learn why a failed service does not always mean the system is damaged or compromised.

## Other Linux administration practice

During my individual Linux labs I also worked with RPM and DNF, ACLs, disk partitioning, filesystems, UUID-based mounts in /etc/fstab, command redirection, pipes, processes, screen, tmux and network configuration using ip and nmcli.

## What I learned

The biggest lesson I took away was to stop assuming a command worked just because the terminal returned to the prompt. I need to verify the results and understand what the command is doing. I also learned why it is important to test restores and read errors instead of guessing when troubleshooting.

This was an isolated classroom project. Fedora 40 was no longer supported at the time of the project and is not recommended for production. Our backups were also in the same virtual environment, so they would not protect against loss of the entire VM.
