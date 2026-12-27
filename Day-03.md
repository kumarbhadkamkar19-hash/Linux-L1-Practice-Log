# Linux L1 Practice Log: Day 3

**Environment:** AWS EC2 (Ubuntu) | **Date:** 27 Dec 2026 | **Topics:** hard link, soft link, inode, cut, tee, sort, diff

## Task 1: Hard Link vs Soft Link

### Scenario
Created both links to one file, deleted the original name and compared the results.

### Practical
```console
ubuntu@server:~/link_practice_1$ echo "hello from real file" >  real.txt
ubuntu@server:~/link_practice_1$ ln real.txt hard_copy.txt
ubuntu@server:~/link_practice_1$ ls -li
total 8
290822 -rw-rw-r-- 2 ubuntu ubuntu 21 Dec 27 11:33 hard_copy.txt
290822 -rw-rw-r-- 2 ubuntu ubuntu 21 Dec 27 11:33 real.txt
ubuntu@server:~/link_practice_1$ ln -s real.txt  soft_link.txt
ubuntu@server:~/link_practice_1$ echo "line 2 added" >> real.txt
ubuntu@server:~/link_practice_1$ rm  real.txt
ubuntu@server:~/link_practice_1$ cat soft_link.txt
cat: soft_link.txt: No such file or directory
ubuntu@server:~/link_practice_1$ cat hard_copy.txt
hello from real file
line 2 added
```

### What I learned
- A hard link shares the same inode, so the data stays after the original name is deleted.
- A soft link points to a name/path, so it breaks when the target is removed.

## Task 2: Link Limitations

### Scenario
Tried hard links on a directory and across filesystems.

### Practical
```console
ubuntu@server:~/link_practice_1$ ln -s practic_lab/ lab_shortcut
ubuntu@server:~/link_practice_1$ ln practic_lab/ lab_hard
ln: practic_lab/: hard link not allowed for directory
ubuntu@server:~/link_practice_1$ ln hard_copy.txt /dev/shm/hard_test.txt
ln: failed to create hard link 'hard_copy.txt' => '/dev/shm/hard_test.txt': Invalid cross-device link
```

### What I learned
- A soft link can point to a directory.
- A hard link cannot be made for a directory or across filesystems.

## Task 3: Cut Command

### Practical
```console
ubuntu@server:~/easy$ cat file.txt
new create file
ubuntu@server:~/easy$ cut -b 1-10 file.txt
new create
ubuntu@server:~/easy$ cut -b 5-7 file.txt
cre
```

### What I learned
- `cut -b` extracts bytes; `-d` with `-f` extracts columns.

## Task 4: Tee Command

### Practical
```console
ubuntu@server:~/easy$ echo "hello" | tee hello.txt
hello
ubuntu@server:~/easy$ cat hello.txt
hello
```

### What I learned
- `tee` shows output on screen and saves it to a file; `-a` appends.

## Task 5: Sort Command

### Practical
```console
ubuntu@server:~/easy$ printf "10\n3\n4\n6\n" > num.txt
ubuntu@server:~/easy$ sort num.txt
10
3
4
6
ubuntu@server:~/easy$ sort -n num.txt
3
4
6
10
```

### What I learned
- `sort` compares text by default; use `-n` for numbers.

## Task 6: Diff Command

### Practical
```console
ubuntu@server:~/easy$ diff fruit.txt file.txt
1,4c1
< banana
< apple
< mongo
< apple
\ No newline at end of file
---
> new create file
```

### What I learned
- `<` shows lines from the first file and `>` from the second.
- `c` means the lines need to change.
