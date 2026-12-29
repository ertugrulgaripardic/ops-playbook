# Linux troubleshooting

A rough order for "the server is slow / something is wrong". Start broad, then narrow down.

## 1. Quick look

```bash
uptime                      # load average vs number of CPUs (nproc)
dmesg -T | tail -30         # kernel messages: OOM kills, disk errors
journalctl -p err -n 50     # recent errors from systemd services
```

## 2. CPU

```bash
top -o %CPU                 # or htop
ps aux --sort=-%cpu | head
vmstat 1 5                  # r = runnable, wa = waiting on I/O
```

High load with low CPU use usually means processes are waiting on disk or network, not computing.

## 3. Memory

```bash
free -h                     # look at "available", not "free"
ps aux --sort=-%mem | head
dmesg -T | grep -i -E "out of memory|oom|killed process"
```

An OOM kill leaves a line in `dmesg` with the process name. In containers, the memory limit counts, not the host's RAM.

## 4. Disk

```bash
df -h                       # which filesystem is full
df -i                       # inodes can run out while space is free
du -xh / --max-depth=1 2>/dev/null | sort -h | tail
lsof +L1                    # deleted files still held open by a process
iostat -x 1 5               # %util and await per device
```

Space does not come back after deleting a big log if a process still has it open. Restart the process or truncate the file.

## 5. Network

```bash
ss -tulpn                   # listening ports and owning processes
ss -s                       # connection counts by state
curl -sv -o /dev/null http://localhost:<port>/health
dig +short <name>           # DNS
nc -vz <host> <port>        # is the port reachable
```

Many connections in TIME_WAIT or CLOSE_WAIT point to a client that does not close connections cleanly.

## 6. One process

```bash
ps -o pid,ppid,etime,rss,cmd -p <pid>
ls -l /proc/<pid>/fd | wc -l      # open file descriptors
cat /proc/<pid>/limits
strace -p <pid> -f -tt -T         # short sessions only, adds overhead
```

## 7. Logs

```bash
journalctl -u <service> --since "30 min ago"
tail -f /var/log/<app>/app.log | grep -i error
zgrep -i "exception" /var/log/<app>/app.log.*.gz | head
```

## Habits

- Write down the time you started looking. It makes the logs much easier to match.
- Change one thing at a time and note what you changed.
- If you restart something to fix it, collect logs and `dmesg` first.
