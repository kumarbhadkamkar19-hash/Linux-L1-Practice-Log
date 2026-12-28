# Linux L1 Practice Log: Day 4

**Environment:** AWS EC2 (Ubuntu) | **Date:** 28 Dec 2026 | **Topics:** SSH, disk, memory, processes

## Task 1: Connect with SSH

### Commands
```bash
ssh -i <key-file>.pem ubuntu@<PUBLIC_IP>
whoami
exit
```

### What I learned
- SSH is used to securely log in to a remote server (port 22).
- The private key file must never be shared or uploaded.

## Task 2: Disk and Memory Check

### Practical
```console
ubuntu@server:~$ df -h /
Filesystem       Size  Used Avail Use% Mounted on
/dev/root        6.7G  2.6G  4.1G  40% /
ubuntu@server:~$ free -h
               total        used        free      shared  buff/cache   available
Mem:           908Mi       297Mi       398Mi       2.7Mi       320Mi       610Mi
Swap:             0B          0B          0B
```

### What I learned
- `df -h` shows disk space and `free -h` shows memory.

## Task 3: Folder Size

### Commands
```bash
du ~/*
du -sh ~/*     # easier to read: one total per item
```

### What I learned
- `df` shows how full the disk is; `du` shows which folder is using the space.

## Task 4: Processes

### Commands
```bash
top            # live view, press q to quit
ps             # processes in this terminal
ps aux | sort  # all processes, sorted as text
```

### What I learned
- `top` updates live, while `ps` gives a one-time snapshot.
- `ps aux --sort=-%cpu` lists the highest CPU users first.

## Task 5: Background Process (nohup, kill, fuser)

### Practical
```console
ubuntu@server:~/noc$ nohup sleep 300 &
[1] 1490
nohup: ignoring input and appending output to 'nohup.out'
ubuntu@server:~/noc$ ps
    PID TTY          TIME CMD
   1389 pts/0    00:00:00 bash
   1490 pts/0    00:00:00 sleep
   1494 pts/0    00:00:00 ps
ubuntu@server:~/noc$ fuser -v app.log
                     USER        PID ACCESS COMMAND
/home/ubuntu/noc/app.log:
                     ubuntu     1514 f.... tail
ubuntu@server:~/noc$ kill $!
```

### What I learned
- `nohup` keeps a command running after the terminal closes.
- `fuser` shows which process is using a file.
- `kill` asks a process to stop.
