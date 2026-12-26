# Linux L1 Practice Log: Day 2

## Task 1: Shift Start & Workspace Check

### Scenario
Started my practice shift on the server. Recorded the date and time, confirmed my location, created the `view` folder and inspected `project/lab`.

### Commands
```bash
date
pwd
mkdir view
ls
cd project
ls
cd lab/
ls -l
```

### Output
```console
ubuntu@server:~$ date
Sat Dec 26 13:22:11 UTC 2026
ubuntu@server:~$ pwd
/home/ubuntu
ubuntu@server:~$ mkdir view
ubuntu@server:~$ ls
cloude       inc_new  look           payroll_audid      project3
copyfile     inc_old  newlogfile     payroll_draft.txt  view
inc2048_ops  lab      noc_shift_lab  project            view_lab
ubuntu@server:~$ cd project
ubuntu@server:~/project$ ls
lab  set
ubuntu@server:~/project$ cd lab/
ubuntu@server:~/project/lab$ ls -l
total 0
-rw-rw-r-- 1 ubuntu ubuntu 0 Dec 26 12:26 test.txt
-rw-rw-r-- 1 ubuntu ubuntu 0 Dec 26 12:28 test2.log
```

### What I learned
- `date` shows server time (UTC here, IST is 5 hours 30 minutes ahead)
- `pwd` prints the current directory
- `ls -l` shows permissions, owner, size and modified time

## Task 2: Write, Append & Rename Log Files

### Scenario
Wrote a server status into a file, added the database status without overwriting it and renamed the files.

### Commands
```bash
echo "server is running" > test.txt
cat test.txt
echo "database connected" >> test.txt
cat test.txt
mv test.txt data.log
ls
mv test2.log newdate.log
cat newdate.log
```

### Output
```console
ubuntu@server:~/project/lab$ echo "server is running" > test.txt
ubuntu@server:~/project/lab$ cat test.txt
server is running
ubuntu@server:~/project/lab$ echo "database connected" >> test.txt
ubuntu@server:~/project/lab$ cat test.txt
server is running
database connected
ubuntu@server:~/project/lab$ mv test.txt data.log
ubuntu@server:~/project/lab$ ls
data.log  test2.log
ubuntu@server:~/project/lab$ mv test2.log newdate.log
ubuntu@server:~/project/lab$ cat newdate.log
```

### What I learned
- `>` overwrites a file, while `>>` appends to it
- `mv` renames a file

## Task 3: View Logs & Count Content

### Scenario
Checked the contents of `data.log` and counted its lines, words and bytes.

### Commands
```bash
cat data.log
head -n 1 data.log
tail -n 1 data.log
more data.log
less data.log
wc data.log
wc -l data.log
wc -w 80 data.log
wc -c data.log
```

### Output
```console
ubuntu@server:~/project/lab$ cat data.log
server is running
database connected
ubuntu@server:~/project/lab$ head -n 1 data.log
server is running
ubuntu@server:~/project/lab$ tail -n 1 data.log
database connected
ubuntu@server:~/project/lab$ more data.log
server is running
database connected
ubuntu@server:~/project/lab$ less data.log
ubuntu@server:~/project/lab$ wc data.log
 2  5 37 data.log
ubuntu@server:~/project/lab$ wc -l data.log
2 data.log
ubuntu@server:~/project/lab$ wc -w 80 data.log
wc: 80: No such file or directory
 5 data.log
 5 total
ubuntu@server:~/project/lab$ wc -c data.log
37 data.log
```

### What I learned
- `head` and `tail` show the first and last lines
- `wc -l`, `-w` and `-c` count lines, words and bytes
- In `wc -w 80 data.log`, `80` was read as a filename

## Task 4: Backup, Verify & Cleanup

### Scenario
Made a backup of `data.log`, verified it, then removed the files and folders I no longer needed.

### Commands
```bash
mv newdate.log data.log.bak
ls
cp data.log.bak
cp data.log data.log.bak
cat data.log.bak
rm data.log.bak
ls
cd ..
rmdir set/
ls
cd ..
rmdir project
rm -r project
ls
rm payroll_draft.txt
ls
```

### Output
```console
ubuntu@server:~/project/lab$ mv newdate.log data.log.bak
ubuntu@server:~/project/lab$ ls
data.log  data.log.bak
ubuntu@server:~/project/lab$ cp data.log.bak
cp: missing destination file operand after 'data.log.bak'
Try 'cp --help' for more information.
ubuntu@server:~/project/lab$ cp data.log data.log.bak
ubuntu@server:~/project/lab$ cat data.log.bak
server is running
database connected
ubuntu@server:~/project/lab$ rm data.log.bak
ubuntu@server:~/project/lab$ ls
data.log
ubuntu@server:~/project/lab$ cd ..
ubuntu@server:~/project$ rmdir set/
ubuntu@server:~/project$ ls
lab
ubuntu@server:~/project$ cd ..
ubuntu@server:~$ rmdir project
rmdir: failed to remove 'project': Directory not empty
ubuntu@server:~$ rm -r project
ubuntu@server:~$ ls
cloude       inc_new  look           payroll_audid      view
copyfile     inc_old  newlogfile     payroll_draft.txt  view_lab
inc2048_ops  lab      noc_shift_lab  project3
ubuntu@server:~$ rm payroll_draft.txt
ubuntu@server:~$ ls
cloude       inc_new  look           payroll_audid  view_lab
copyfile     inc_old  newlogfile     project3
inc2048_ops  lab      noc_shift_lab  view
```

### What I learned
- `cp` needs both a source and a destination
- `cp` overwrites without asking unless you use `-i`
- `rmdir` removes only empty directories; `rm -r` also removes the contents, so check the path first

## Task 5: Server Health Check

### Scenario
Checked memory and disk usage on the server.

### Commands
```bash
free -h
df -h
```

### Output
```console
ubuntu@server:~$ free -h
               total        used        free      shared  buff/cache   available
Mem:           908Mi       311Mi       412Mi       2.7Mi       293Mi       597Mi
Swap:             0B          0B          0B
ubuntu@server:~$ df -h
Filesystem       Size  Used Avail Use% Mounted on
/dev/root        6.7G  2.6G  4.1G  40% /
tmpfs            455M     0  455M   0% /dev/shm
tmpfs            182M  888K  181M   1% /run
efivarfs         128K  3.3K  120K   3% /sys/firmware/efi/efivars
tmpfs            455M     0  455M   0% /tmp
none             1.0M     0  1.0M   0% /run/credentials/systemd-journald.service
none             1.0M     0  1.0M   0% /run/credentials/systemd-resolved.service
/dev/nvme0n1p13  989M  163M  759M  18% /boot
/dev/nvme0n1p15  105M  6.3M   99M   7% /boot/efi
none             1.0M     0  1.0M   0% /run/credentials/systemd-networkd.service
none             1.0M     0  1.0M   0% /run/credentials/getty@tty1.service
none             1.0M     0  1.0M   0% /run/credentials/serial-getty@ttyS0.service
tmpfs             91M  8.0K   91M   1% /run/user/1000
```

### What I learned
- `free -h` shows memory: 597Mi available out of 908Mi
- `df -h` shows disks: `/` is 40% used with 4.1G free
