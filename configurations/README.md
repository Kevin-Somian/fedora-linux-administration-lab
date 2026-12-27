# Configuration and Commands

## User and SSH

Our presentation documented these commands from the lab.

id  
sudo useradd -m labuser  
sudo passwd labuser  
ls -ld /home/labuser  
systemctl is-active sshd

## System monitoring

Our health-check.sh script collected these values.

date -Is  
uptime  
free -h  
df -h /  
systemctl --failed

We configured cron for 8 AM each day (0 8 &#42; &#42; &#42;). We verified the log manually, not the scheduled run.

## Recovery

We used tar -tzf to inspect an archive, tar -xzf to restore it and diff -rq to compare the original and restored project.
