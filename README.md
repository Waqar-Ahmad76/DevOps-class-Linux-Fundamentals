**LinkedIn Post** [Here](https://lnkd.in/p/d3eu4DsN)


# Task 1: Identify Your Linux System, Distribution, and Architecture

**Objective:** Prove that your machine runs Linux, name its distribution and kernel, and map each layer of the Linux architecture to a real command or file.

---

## Step 1.1: Find the Distribution

```bash
$ cat /etc/os-release
PRETTY_NAME="Ubuntu 26.04.1 LTS"
NAME="Ubuntu"
VERSION_ID="26.04"
VERSION="26.04.1 LTS (Resolute Raccoon)"
VERSION_CODENAME=resolute
ID=ubuntu
ID_LIKE=debian
HOME_URL="[https://www.ubuntu.com/](https://www.ubuntu.com/)"
SUPPORT_URL="[https://help.ubuntu.com/](https://help.ubuntu.com/)"
BUG_REPORT_URL="[https://bugs.launchpad.net/ubuntu/](https://bugs.launchpad.net/ubuntu/)"
PRIVACY_POLICY_URL="[https://www.ubuntu.com/legal/terms-and-policies/privacy-policy](https://www.ubuntu.com/legal/terms-and-policies/privacy-policy)"
UBUNTU_CODENAME=resolute
LOGO=ubuntu-logo
```

```bash
$ lsb_release -a
No LSB modules are available.
Distributor ID:	Ubuntu
Description:	Ubuntu 26.04.1 LTS
Release:	26.04
Codename:	resolute
```

---

## Step 1.2: Find the Kernel (The Core Layer)

```bash
$ uname -r
7.0.0-1018-aws
```

```bash
$ uname -a
Linux ip-172-31-35-109 7.0.0-1018-aws #19-Ubuntu SMP PREEMPT Tue Nov 10 20:30:58 UTC 2026 x86_64 GNU/Linux
```

---

## Step 1.3: Inspect the Hardware Layer

```bash
$ lscpu | head -n 8
Architecture:                            x86_64
CPU op-mode(s):                          32-bit, 64-bit
Address sizes:                           46 bits physical, 48 bits virtual
Byte Order:                              Little Endian
CPU(s):                                  2
On-line CPU(s) list:                     0,1
Vendor ID:                               GenuineIntel
Model name:                              Intel(R) Xeon(R) Platinum 8175M CPU @ 2.50GHz
```

```bash
$ free -h
               total        used        free      shared  buff/cache   available
Mem:           908Mi       308Mi       369Mi       2.7Mi       340Mi       600Mi
Swap:             0B          0B          0B
```

```bash
$ lsblk | grep -v loop
NAME         MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
nvme0n1      259:0    0    8G  0 disk 
├─nvme0n1p1  259:1    0  6.9G  0 part /
├─nvme0n1p13 259:2    0 1023M  0 part /boot
├─nvme0n1p14 259:3    0    4M  0 part 
└─nvme0n1p15 259:4    0  106M  0 part /boot/efi
```

---

## Step 1.4: Find the Shell, System Utilities, Libraries, and Applications

```bash
$echo$SHELL
/bin/bash

$ bash --version | head -n 1
GNU bash, version 5.3.9(1)-release (x86_64-pc-linux-gnu)

$ which ls
/usr/bin/ls

$ ldd /bin/ls | head -n 3
	linux-vdso.so.1 (0x00007b5a23983000)
	libsystemd.so.0 => /usr/lib/x86_64-linux-gnu/libsystemd.so.0 (0x00007b5a22ceb000)
	libselinux.so.1 => /usr/lib/x86_64-linux-gnu/libselinux.so.1 (0x00007b5a22cb8000)
```

### Linux Architecture Layer Mapping

| Architecture Layer | Your Evidence |
| :--- | :--- |
| **User Applications** | `/usr/bin/nano` |
| **System Utilities** | `/usr/bin/ls` |
| **Shell** | `/bin/bash` (GNU bash `5.3.9`) |
| **System Libraries** | `libsystemd.so.0`, `libselinux.so.1` (via `ldd /bin/ls`) |
| **Kernel** | `7.0.0-1018-aws` |
| **Hardware** | 2 vCPUs (Intel Xeon Platinum 8175M), 908 MiB RAM, 8 GB NVMe disk |

---

## Step 1.5: Watch the Layers Work Together

```bash
$ ls /home
ubuntu
```

---

## Step 1.6: Confirm the Key Characteristics of Linux

| Characteristic | Command | Output |
| :--- | :--- | :--- |
| **Open Source / GPL License** | `head -n 2 /usr/share/common-licenses/GPL-2` | `GNU GENERAL PUBLIC LICENSE` <br> `Version 2, June 1991` |
| **Multitasking** | `ps -e \| wc -l` | `116` |
| **Multi-User & Security** | `ls -l /etc/shadow` | `-rw-r----- 1 root shadow 853 Nov 30 12:22 /etc/shadow` |
| **Portability / Architecture** | `uname -m` | `x86_64` |

---

## Step 1.7: Compare Package Managers Across Distributions

```bash
$ which apt dnf yum
/usr/bin/apt
```

# Task 2: Explore the Linux File System Hierarchy

---

## Step 2.1: List the Root Directory

```bash
$ ls /
bin  boot  dev  etc  home  lib  lib64  lost+found  media  mnt  opt  proc  root  run  sbin  snap  srv  sys  tmp  usr  var
```

---

## Step 2.2: Prove That Storage Is Mounted Inside the Tree

```bash
$ df -h /
Filesystem      Size  Used Avail Use% Mounted on
/dev/root       6.7G  2.0G  4.7G  31% /
```

```bash
$ findmnt /
TARGET SOURCE         FSTYPE OPTIONS
/      /dev/nvme0n1p1 ext4   rw,relatime,discard,errors=remount-ro,commit=30
```

---

## Step 2.3: Visit `/home` and `/root`

```bash
$ ls /home
ubuntu

$echo$HOME
/home/ubuntu

$ sudo ls -ld /root
drwx------ 4 root root 4096 Dec  4 19:26 /root
```

---

## Step 2.4: Visit `/etc` and `/var`

```bash
$ ls /etc | head -n 5
ModemManager
PackageKit
X11
acpi
adduser.conf
```

```bash
$ ls /var/log | head -n 5
README
alternatives.log
amazon
apport.log
apt
```

---

## Step 2.5: Visit `/bin` and `/usr`

```bash
$ ls -ld /bin
lrwxrwxrwx 1 root root 7 Apr 20  2026 /bin -> usr/bin
```

```bash
$ ls /bin | head -n 5
3cpio
VGAuthService
[
aa-enabled
aa-exec
```

```bash
$ ls /usr
bin  games  include  lib  lib64  libexec  local  sbin  share  src
```

---

## Step 2.6: Visit `/boot`, `/dev`, `/tmp`, `/mnt`, and `/opt`

```bash
$ ls /boot | head -n 3
System.map-7.0.0-1018-aws
config-7.0.0-1018-aws
efi
```

```bash
$ ls /dev | head -n 3
autofs
block
btrfs-control
```

```bash
$ ls -A /mnt

$ ls -ld /mnt
drwxr-xr-x 2 root root 4096 Nov 27 05:16 /mnt

$ ls -ld /tmp
drwxrwxrwt 12 root root 240 Dec  4 19:32 /tmp

$ ls /opt
```

---

## Step 2.7: Follow the Slide's Practical Example

```bash
$ cd /etc
ubuntu@ip-172-31-33-219:/etc$ pwd
/etc
ubuntu@ip-172-31-33-219:/etc$ cd /var/log
ubuntu@ip-172-31-33-219:/var/log$ pwd
/var/log
ubuntu@ip-172-31-33-219:/var/log$ cd
ubuntu@ip-172-31-33-219:~$ pwd
/home/ubuntu
```

# Task 3: Terminal, Shell, CLI, and Command Structure

---

## Step 3.1: Identify Your Terminal and Shell

```bash
$ tty
/dev/pts/0

$ echo $0
-bash

$ echo $SHELL
/bin/bash

$ ps -p $$
    PID TTY          TIME CMD
   1344 pts/0    00:00:00 bash
```

---

## Step 3.2: List the Shells Installed on the System

```bash
$ cat /etc/shells
# /etc/shells: valid login shells
/bin/sh
/usr/bin/sh
/bin/bash
/usr/bin/bash
/bin/rbash
/usr/bin/rbash
/usr/bin/dash
/usr/bin/screen
/usr/bin/tmux
```

---

## Step 3.3: Prepare Files, Then Run the Slide's `pwd`, `ls`, and `whoami` Example

```bash
ubuntu@ip-172-31-33-219:~$ mkdir Documents projects
ubuntu@ip-172-31-33-219:~$ touch notes.txt
ubuntu@ip-172-31-33-219:~$ pwd
/home/ubuntu
ubuntu@ip-172-31-33-219:~$ ls
Documents  notes.txt  projects
ubuntu@ip-172-31-33-219:~$ whoami
ubuntu
```

---

## Step 3.4: Break a Command Into Its Three Parts

```bash
$ ls -l /home
total 4
drwxr-x--- 6 ubuntu ubuntu 4096 Dec  4 19:46 ubuntu
```

| Part | Value | Role |
| :--- | :--- | :--- |
| **Command** | `ls` | The program to execute |
| **Option** | `-l` | Displays detailed information |
| **Argument** | `/home` | The target directory |

---

## Step 3.5: Test the Structure Rules

* **Commands and options are case-sensitive:**

```bash
$ LS
LS: command not found
```

* **Spaces separate arguments (this command has two arguments):**

```bash
$ ls -l /etc/hostname /etc/hosts
-rw-r--r-- 1 root root  17 Dec  4 19:26 /etc/hostname
-rw-r--r-- 1 root root 221 Nov 27 01:40 /etc/hosts
```

* **Options can be combined (these two commands give identical output):**

```bash
$ ls -l -a ~
total 36
drwxr-x--- 6 ubuntu ubuntu 4096 Dec  4 19:46 .
drwxr-xr-x 3 root   root   4096 Dec  4 19:26 ..
-rw-r--r-- 1 ubuntu ubuntu  220 Feb 13  2026 .bash_logout
-rw-r--r-- 1 ubuntu ubuntu 3771 Feb 13  2026 .bashrc
drwx------ 2 ubuntu ubuntu 4096 Dec  4 19:29 .cache
-rw-r--r-- 1 ubuntu ubuntu  807 Feb 13  2026 .profile
drwx------ 2 ubuntu ubuntu 4096 Dec  4 19:26 .ssh
drwxrwxr-x 2 ubuntu ubuntu 4096 Dec  4 19:46 Documents
-rw-rw-r-- 1 ubuntu ubuntu    0 Dec  4 19:46 notes.txt
drwxrwxr-x 2 ubuntu ubuntu 4096 Dec  4 19:46 projects

ubuntu@ip-172-31-33-219:~$ ls -la ~
total 36
drwxr-x--- 6 ubuntu ubuntu 4096 Dec  4 19:46 .
drwxr-xr-x 3 root   root   4096 Dec  4 19:26 ..
-rw-r--r-- 1 ubuntu ubuntu  220 Feb 13  2026 .bash_logout
-rw-r--r-- 1 ubuntu ubuntu 3771 Feb 13  2026 .bashrc
drwx------ 2 ubuntu ubuntu 4096 Dec  4 19:29 .cache
-rw-r--r-- 1 ubuntu ubuntu  807 Feb 13  2026 .profile
drwx------ 2 ubuntu ubuntu 4096 Dec  4 19:26 .ssh
drwxrwxr-x 2 ubuntu ubuntu 4096 Dec  4 19:46 Documents
-rw-rw-r-- 1 ubuntu ubuntu    0 Dec  4 19:46 notes.txt
drwxrwxr-x 2 ubuntu ubuntu 4096 Dec  4 19:46 projects
```

---

## Step 3.6: Use the CLI to Chain Administrative Tasks

```bash
$ whoami && pwd && date
ubuntu
/home/ubuntu
Fri Dec  4 19:51:19 UTC 2026
```

---

# Task 4: Practical Lab – CLI Navigation and File Paths

**Objective:** Use `pwd`, `ls`, `cd`, `clear`, and `history` to move around the file system with absolute paths, relative paths, and the special path symbols.

---

## Step 4.1: Identify the Current Location (`pwd`)

```bash
$ cd ~
ubuntu@ip-172-31-33-219:~$ pwd
/home/ubuntu
```

---

## Step 4.2: List Directory Contents (`ls` and Its Options)

```bash
$ ls
Documents  notes.txt  projects

ubuntu@ip-172-31-33-219:~$ ls -l
total 8
drwxrwxr-x 2 ubuntu ubuntu 4096 Dec  4 19:46 Documents
-rw-rw-r-- 1 ubuntu ubuntu    0 Dec  4 19:46 notes.txt
drwxrwxr-x 2 ubuntu ubuntu 4096 Dec  4 19:46 projects

ubuntu@ip-172-31-33-219:~$ ls -a
.  ..  .bash_logout  .bashrc  .cache  .profile  .ssh  Documents  notes.txt  projects
```

Human-readable sizes and the combined detailed listing with hidden files:

```bash
$ ls -lh /var/log/auth.log /var/log/syslog
-rw-r----- 1 syslog adm 5.3K Dec  4 19:31 /var/log/auth.log
-rw-r----- 1 syslog adm 147K Dec  4 19:50 /var/log/syslog

$ ls -la ~ | head -n 4
total 36
drwxr-x--- 6 ubuntu ubuntu 4096 Dec  4 19:46 .
drwxr-xr-x 3 root   root   4096 Dec  4 19:26 ..
-rw-r--r-- 1 ubuntu ubuntu  220 Feb 13  2026 .bash_logout
```

| Option | Effect |
| :--- | :--- |
| `ls -l` | Detailed listing |
| `ls -a` | Shows hidden files (names starting with a dot) |
| `ls -lh` | Detailed listing with human-readable sizes (`K`, `M`, `G`) |
| `ls -la` | Detailed listing including hidden files |

---

## Step 4.3: Navigate to the Home Directory (`cd ~`)

```bash
$ cd /var/log
ubuntu@ip-172-31-33-219:/var/log$ cd ~
ubuntu@ip-172-31-33-219:~$ pwd
/home/ubuntu
```

---

## Step 4.4: Navigate to the Root Directory (`cd /`)

```bash
$ cd /
ubuntu@ip-172-31-33-219:/$
```

---

## Step 4.5: Return to the Previous Directory (`cd -`)

```bash
$ cd -
/home/ubuntu
$ pwd
/home/ubuntu
```

---

## Step 4.6: Use the Parent and Current Directory Symbols

```bash
$ cd /var/log
ubuntu@ip-172-31-33-219:/var/log$ cd ..
ubuntu@ip-172-31-33-219:/var$ pwd
/var
ubuntu@ip-172-31-33-219:/var$ cd .
ubuntu@ip-172-31-33-219:/var$ pwd
/var
```

| Symbol | Meaning | Tested In |
| :--- | :--- | :--- |
| `/` | Root directory | Step 4.4 |
| `.` | Current directory | Step 4.6 |
| `..` | Parent directory | Step 4.6 |
| `~` | Current user's home directory | Step 4.3 |
| `-` | Previous working directory | Step 4.5 |

---

## Step 4.7: Compare Absolute and Relative Paths

An **absolute path** starts at `/` and works from anywhere. A **relative path** starts from your current directory and never begins with `/`.

```bash
$ cd /home/ubuntu/Documents/
ubuntu@ip-172-31-33-219:~/Documents$ pwd
/home/ubuntu/Documents
ubuntu@ip-172-31-33-219:~/Documents$ cd ..
ubuntu@ip-172-31-33-219:~$ cd Documents
ubuntu@ip-172-31-33-219:~/Documents$ pwd
/home/ubuntu/Documents
ubuntu@ip-172-31-33-219:~/Documents$ cd ../projects/
ubuntu@ip-172-31-33-219:~/projects$ pwd
/home/ubuntu/projects
ubuntu@ip-172-31-33-219:~/projects$ cd ~
ubuntu@ip-172-31-33-219:~$ cd ../../var/log
ubuntu@ip-172-31-33-219:/var/log$ pwd
/var/log
```

---

## Step 4.8: Clear the Screen and View Command History

```bash
$ history | tail -n 6
   67  pwd 
   68  cd ~ 
   69  cd ../../var/log
   70  pwd 
   71  clear 
   72  history | tail -n 6
```

`clear` removes old output from the screen and prints nothing. `history` lists the commands you ran before, numbered from the oldest.


# Task 5: Practical Lab – Create, Copy, Move, Rename and Delete Files

## Step 5.1: Create a project directory

```bash
ubuntu@ip-172-31-40-196:~$ cd ~
ubuntu@ip-172-31-40-196:~$ mkdir linux_lab
ubuntu@ip-172-31-40-196:~$ cd linux_lab
ubuntu@ip-172-31-40-196:~/linux_lab$ pwd
/home/ubuntu/linux_lab
ubuntu@ip-172-31-40-196:~/linux_lab$ ^C
ubuntu@ip-172-31-40-196:~/linux_lab$
```

## Step 5.2: Create empty files with `touch`

```bash
$ touch file1.txt file2.txt
ubuntu@ip-172-31-40-196:~/linux_lab$ ls
file1.txt  file2.txt
```

```bash
$ ls -l file1.txt
-rw-rw-r-- 1 ubuntu ubuntu 0 Dec 11 13:11 file1.txt
ubuntu@ip-172-31-40-196:~/linux_lab$ sleep 60
ubuntu@ip-172-31-40-196:~/linux_lab$ touch file1.txt
ubuntu@ip-172-31-40-196:~/linux_lab$ ls -l file1.txt
-rw-rw-r-- 1 ubuntu ubuntu 0 Dec 11 13:13 file1.txt
```

## Step 5.3: Create directories with `mkdir`

```bash
$ mkdir backup
ubuntu@ip-172-31-40-196:~/linux_lab$ mkdir folder1 folder2 folder3
ubuntu@ip-172-31-40-196:~/linux_lab$ ls
backup  file1.txt  file2.txt  folder1  folder2  folder3
```

## Step 5.4: Create nested directories with `mkdir -p`

```bash
$ mkdir projects2/linux/week1
mkdir: No such file or directory
ubuntu@ip-172-31-40-196:~/linux_lab$ mkdir -p projects/linux/week1
ubuntu@ip-172-31-40-196:~/linux_lab$ ls -R projects
projects:
linux

projects/linux:
week1

projects/linux/week1:
```

## Step 5.5: Add content with Nano

```bash
$ nano file1.txt
ubuntu@ip-172-31-40-196:~/linux_lab$ cat file1.txt
This is file1.
Practicing Linux file management.
```

## Step 5.6: Copy files and directories with `cp`

```bash
$ cp file1.txt backup/
ubuntu@ip-172-31-40-196:~/linux_lab$ ls backup
file1.txt
ubuntu@ip-172-31-40-196:~/linux_lab$ cp file1.txt file1_copy.txt
ubuntu@ip-172-31-40-196:~/linux_lab$ cp file1.txt file2.txt /home/ubuntu/Documents/
cp: target '/home/ubuntu/Documents/': No such file or directory
ubuntu@ip-172-31-40-196:~/linux_lab$ ls ubuntu
ls: cannot access 'ubuntu': No such file or directory
ubuntu@ip-172-31-40-196:~/linux_lab$ ls
backup  file1.txt  file1_copy.txt  file2.txt  folder1  folder2  folder3  projects
ubuntu@ip-172-31-40-196:~/linux_lab$ ls /home/ubuntu
linux_lab
```

```bash
cp file1.txt backup/
ubuntu@ip-172-31-40-196:~/linux_lab$ ls backup
file1.txt
ubuntu@ip-172-31-40-196:~/linux_lab$ cp file1.txt file1_copy.txt
ubuntu@ip-172-31-40-196:~/linux_lab$ cp file1.txt file2.txt /home/ubuntu/Documents/
cp: target '/home/ubuntu/Documents/': No such file or directory
ubuntu@ip-172-31-40-196:~/linux_lab$ ls ubuntu
ls: cannot access 'ubuntu': No such file or directory
ubuntu@ip-172-31-40-196:~/linux_lab$ ls
backup  file1.txt  file1_copy.txt  file2.txt  folder1  folder2  folder3  projects
ubuntu@ip-172-31-40-196:~/linux_lab$ ls /home/ubuntu
linux_lab
ubuntu@ip-172-31-40-196:~/linux_lab$ mkdir /home/ubuntu/Documents
ubuntu@ip-172-31-40-196:~/linux_lab$ cp file1.txt file2.txt /home/ubuntu/Documents/
ubuntu@ip-172-31-40-196:~/linux_lab$ ls /home/ubuntu/Documents
file1.txt  file2.txt
```

Copying a directory needs the recursive option `-r`:

```bash
$ cp projects projects_backup
cp: -r not specified; omitting directory 'projects'
ubuntu@ip-172-31-40-196:~/linux_lab$ cp -r projects projects_backup
ubuntu@ip-172-31-40-196:~/linux_lab$ ls
backup  file1.txt  file1_copy.txt  file2.txt  folder1  folder2  folder3  projects  projects_backup
ubuntu@ip-172-31-40-196:~/linux_lab$ cat file1.txt
This is file1.
Practicing Linux file management.
```

## Step 5.7: Rename and move files with `mv`

```bash
$ mv file2.txt renamed.txt
ubuntu@ip-172-31-40-196:~/linux_lab$ mv file1_copy.txt backup/
ubuntu@ip-172-31-40-196:~/linux_lab$ mv ~/notes.txt ~/Documents/
mv: cannot stat '/home/ubuntu/notes.txt': No such file or directory
ubuntu@ip-172-31-40-196:~/linux_lab$ ls
backup  file1.txt  folder1  folder2  folder3  projects  projects_backup  renamed.txt
ubuntu@ip-172-31-40-196:~/linux_lab$ ls backup/file1
ls: cannot access 'backup/file1': No such file or directory
ubuntu@ip-172-31-40-196:~/linux_lab$ ls backup/
file1.txt  file1_copy.txt
ubuntu@ip-172-31-40-196:~/linux_lab$ ls ~/Documents
file1.txt  file2.txt
```

## Step 5.8: Display the content and search for the file

```bash
$ cat file1.txt
This is file1.
Practicing Linux file management.
ubuntu@ip-172-31-40-196:~/linux_lab$ find . -name "file1.txt"
./file1.txt
./backup/file1.txt
```

## Step 5.9: Delete files and directories safely

```bash
$ touch temp1.txt temp2.txt
ubuntu@ip-172-31-40-196:~/linux_lab$ rm temp1.txt temp2.txt
ubuntu@ip-172-31-40-196:~/linux_lab$ rm temp1.txt temp2.txt
rm: cannot remove 'temp1.txt': No such file or directory
rm: cannot remove 'temp2.txt': No such file or directory
ubuntu@ip-172-31-40-196:~/linux_lab$ ls
backup  file1.txt  folder1  folder2  folder3  projects  projects_backup  renamed.txt
ubuntu@ip-172-31-40-196:~/linux_lab$ touch temp1.txt temp2.txt
ubuntu@ip-172-31-40-196:~/linux_lab$ rm temp1.txt temp2.txt
ubuntu@ip-172-31-40-196:~/linux_lab$ rmdir folder1 folder2 folder3
ubuntu@ip-172-31-40-196:~/linux_lab$ rmdir backup
rmdir: failed to remove 'backup': Directory not empty
ubuntu@ip-172-31-40-196:~/linux_lab$ rm projects_backup
rm: cannot remove 'projects_backup': Is a directory
ubuntu@ip-172-31-40-196:~/linux_lab$ rm -r projects_backup
ubuntu@ip-172-31-40-196:~/linux_lab$ ls
backup  file1.txt  projects  renamed.txt
```

Ask for confirmation with `-i`:

```bash
$ touch temp3.txt
ubuntu@ip-172-31-40-196:~/linux_lab$ rm -i temp3.txt
rm: remove regular empty file 'temp3.txt'? y
ubuntu@ip-172-31-40-196:~/linux_lab$ ls
backup  file1.txt  projects  renamed.txt
ubuntu@ip-172-31-40-196:~/linux_lab$
```

Testing `rm -rf` only on a throw-away directory:

```bash
$ mkdir -p scratch/a/b
ubuntu@ip-172-31-40-196:~/linux_lab$ ls scratch
a
ubuntu@ip-172-31-40-196:~/linux_lab$ rm -rf scratch
ubuntu@ip-172-31-40-196:~/linux_lab$ ls scratch
ls: cannot access 'scratch': No such file or directory
```

## Checkpoint

```bash
$ ls
backup  file1.txt  projects  renamed.txt
```


# Task 6: View, Edit and Search Files

## Step 6.1: Create a 25-line sample log

```bash
$ seq 1 25 | sed 's/^/Log entry /' > logfile.txt
ubuntu@ip-172-31-40-196:~/linux_lab$ wc -l logfile.txt
25 logfile.txt
```

## Step 6.2: Display a whole file with `cat`

```bash
$ cat file1.txt
This is file1.
Practicing Linux file management.
```

## Step 6.3: Page through a large file with `less`

```bash
~/linux_lab$ less logfile.txt
```

## Step 6.4: Show the start and end of a file with `head` and `tail`

```bash
$ head -n 5 logfile.txt
Log entry 1
Log entry 2
Log entry 3
Log entry 4
Log entry 5
ubuntu@ip-172-31-40-196:~/linux_lab$ tail -n 3 logfile.txt
Log entry 23
Log entry 24
Log entry 25
```

```bash
$ tail -n 20 logfile.txt
Log entry 6
Log entry 7
Log entry 8
Log entry 9
Log entry 10
Log entry 11
Log entry 12
Log entry 13
Log entry 14
Log entry 15
Log entry 16
Log entry 17
Log entry 18
Log entry 19
Log entry 20
Log entry 21
Log entry 22
Log entry 23
Log entry 24
Log entry 25
```

## Step 6.5: Monitor a log live with `tail -f`

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/607dce6a-f3a7-460c-b38c-968665df64ed" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/7ca9c3a5-89f1-492e-975c-4c6efd1aa9a1" />

After running the `logger` command:

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/13e6b126-b72c-4a64-9ab3-d5f4d1a5be40" />

## Step 6.6: Edit with Nano (slide practical example)

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/f650d675-b670-4ea3-bd2f-7dbdc42fc38a" />

### Searching in Nano

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/1fbc4682-277a-486a-9495-3e56f0a85b1b" />

### Ctrl + K

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/12996880-7bf5-431a-91f0-8a52e4836596" />

### Ctrl + U

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/9acf0331-8649-4641-ab75-d93970886f69" />

### Reading the Help page

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/31a67d62-ca0b-4373-8d4a-cf18dbd53147" />

## Step 6.7: Edit with Vim and its three modes

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/d0cf6363-85b2-43ff-ad70-f641fa24578f" />

### Create, save and quit

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/9904028b-ee69-4ddb-8887-ca7274309244" />

### Normal mode

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/8d52830e-bca5-4ccc-a612-2d1bfd88de8b" />

### Saving

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/957e085b-ef2a-4c4a-9f28-d6f3c8e80347" />

### Practise quitting without saving

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/a35b20ff-be0b-4561-8383-d0754c4109d7" />

```bash
$ cat vim_notes.txt
Learning Vim mode
```

## Step 6.8: Search with `find`

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/f26b18ea-442f-4784-816c-311365b30fb0" />

## Step 6.9: Search with `locate` and understand the difference

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/e9538c90-e49c-4682-b030-6bebb9d1336a" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/809ec15a-fbe9-4f91-9d9b-e8359adaef24" />


# Task 7: Account Types, User Information Files, sudo and su

## Step 7.1: Identify the current user and the root user

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/6d3397ce-c9ba-4c60-823d-4c116e78e0ec" />

## Step 7.2: Compare the three account types

<img width="1015" height="325" alt="image" src="https://github.com/user-attachments/assets/b830d496-c91f-4968-af93-d517c38256a4" />

<img width="1015" height="325" alt="image" src="https://github.com/user-attachments/assets/a4e786d5-056e-42a9-a719-0257a5961123" />

## Step 7.3: Read `/etc/passwd`

<img width="1015" height="192" alt="image" src="https://github.com/user-attachments/assets/d81b76fe-3dc9-4f4c-a4b8-c49ccd3d70fd" />

## Step 7.4: Read `/etc/shadow` (restricted) and `/etc/group`

<img width="837" height="355" alt="image" src="https://github.com/user-attachments/assets/a9b172e9-1f02-4bd2-88f1-6a1c2f74e31c" />

## Step 7.5: Prepare a recovery plan before touching these files

```bash
$ sudo cp -p /etc/passwd /tmp/passwd.backup
ubuntu@ip-172-31-40-196:~/linux_lab$ ls -l /tmp/passwd.backup
-rw-r--r-- 1 root root 1741 Dec 11 13:05 /tmp/passwd.backup
```

## Step 7.6: Run one command with administrative rights (`sudo`)

<img width="1285" height="417" alt="image" src="https://github.com/user-attachments/assets/824afba6-36b5-4583-804c-44a7eaa95be0" />

## Step 7.7: Switch accounts with `su` and open a root shell with `sudo -i`

<img width="1285" height="403" alt="image" src="https://github.com/user-attachments/assets/c7aa4b32-e4a0-42f5-ae38-61ff9228e714" />

<img width="1285" height="157" alt="image" src="https://github.com/user-attachments/assets/ed468d54-455b-4b4c-ae07-40ee1c544334" />

# Task 8: Create, Modify, Secure and Delete User Accounts

## Step 8.1: Create a user with `useradd`

<img width="756" height="244" alt="image" src="https://github.com/user-attachments/assets/9ea79dba-4cba-434c-8f3d-808640f28fb5" />

## Step 8.2: Recreate the user with a home directory (`useradd -m`)

<img width="756" height="217" alt="image" src="https://github.com/user-attachments/assets/02ecc312-aa05-4e2c-80fe-675e132d7af2" />

## Step 8.3: Set the password

<img width="756" height="156" alt="image" src="https://github.com/user-attachments/assets/c205057b-26bf-4931-993d-e4c555504f88" />

## Step 8.4: Create a user with `adduser`

<img width="757" height="609" alt="image" src="https://github.com/user-attachments/assets/fc95d937-f935-44ba-9457-5e7576d24bb0" />

## Step 8.5: Modify a user with `usermod`

<img width="757" height="136" alt="image" src="https://github.com/user-attachments/assets/8baea30c-b6bb-48fd-9fac-7a11977aac2b" />

## Step 8.6: Switch to the new user with `su - hamza`

<img width="613" height="304" alt="image" src="https://github.com/user-attachments/assets/112c4d06-c5ee-4b76-b6e2-0884e2c12aa7" />

## Step 8.7: Change, lock and unlock passwords with `passwd`

<img width="765" height="373" alt="image" src="https://github.com/user-attachments/assets/fe876991-383e-467b-a8ab-f4206f3926c3" />

### Lock and unlock the account as an administrator

<img width="910" height="411" alt="image" src="https://github.com/user-attachments/assets/4f12b9fe-62ec-41c4-a5a3-d9a027c17318" />

## Step 8.8: Apply a password expiry policy with `chage`

<img width="910" height="411" alt="image" src="https://github.com/user-attachments/assets/65a7cf5b-0b03-4f3b-ab3b-5baf70822c90" />

## Step 8.9: Delete a user safely with `userdel`

<img width="999" height="385" alt="image" src="https://github.com/user-attachments/assets/98c41446-c796-474f-b115-c07a9feead0c" />

## Checkpoint

<img width="999" height="357" alt="image" src="https://github.com/user-attachments/assets/e6279231-2424-4a94-a518-aeb8c3ea9524" />

---

# Task 9: Practical Lab – User and Group Management

## Step 9.1: Check existing groups

<img width="999" height="241" alt="image" src="https://github.com/user-attachments/assets/7568db28-766e-455d-9e0c-dcf92d890b45" />

## Step 9.2: Lab Step 1 – Create a user

<img width="676" height="387" alt="image" src="https://github.com/user-attachments/assets/9e65f076-3ef4-4f40-81c2-6c69d0485cce" />

## Step 9.3: Lab Step 2 – Create a group (`groupadd`)

<img width="676" height="142" alt="image" src="https://github.com/user-attachments/assets/0d866811-66e7-42e0-bd0f-b325815ac1d8" />

## Step 9.4: Lab Steps 3 and 4 – Add a user to the group and verify

<img width="1107" height="273" alt="image" src="https://github.com/user-attachments/assets/46eb8502-995b-4d6f-834b-aa2a704733c0" />

## Step 9.5: See why `-aG` matters

<img width="1107" height="228" alt="image" src="https://github.com/user-attachments/assets/a6bc72b5-fbb8-40e1-8c39-77e9d4c4b163" />

## Step 9.6: Lab Steps 5 and 6 – Change the password and check expiration

<img width="1107" height="439" alt="image" src="https://github.com/user-attachments/assets/1b7728ff-b89b-49fb-97b5-8a9adfe15df1" />

## Step 9.7: Group membership applies after a new login

<img width="1107" height="193" alt="image" src="https://github.com/user-attachments/assets/aa0ad931-867d-4886-ac81-f94f4d0284f5" />

### Logging out and in again

<img width="1473" height="867" alt="image" src="https://github.com/user-attachments/assets/3fee03e7-cdad-4b47-b0b8-fd0c2c54208d" />

## Step 9.8: Lab Step 7 – Remove a user from a group

<img width="805" height="160" alt="image" src="https://github.com/user-attachments/assets/fdd2e34f-0a62-4758-874d-6d340fb3fd3e" />

## Step 9.9: Rename and delete a group (`groupmod`, `groupdel`)

<img width="805" height="222" alt="image" src="https://github.com/user-attachments/assets/35566a8e-6014-40f4-b8b8-f0f6ac433e14" />

## Checkpoint

<img width="805" height="189" alt="image" src="https://github.com/user-attachments/assets/cfb471b1-f46c-488f-b755-81b38959d98a" />

---

# Task 10: File Ownership, Permissions, chmod, chown and chgrp

## Step 10.1: Prepare the lab files

<img width="979" height="327" alt="image" src="https://github.com/user-attachments/assets/ad0d8763-2483-45b3-adb2-372f1831d190" />

## Step 10.2: Read the ownership and permission string

<img width="979" height="159" alt="image" src="https://github.com/user-attachments/assets/139f3a92-cd03-44a9-a4e8-60beeb08334e" />

## Step 10.3: Convert between symbolic and numeric notation

| Symbolic  | Owner     | Group     | Others    | Numeric |
|-----------|-----------|-----------|-----------|---------|
| rwxr-xr-x | 4+2+1 = 7 | 4+0+1 = 5 | 4+0+1 = 5 | 755     |
| rw-r--r-- | 4+2 = 6   | 4         | 4         | 644     |
| rw-rw-r-- | 4+2 = 6   | 4+2 = 6   | 4         | 664     |
| rwx------ | 7         | 0         | 0         | 700     |

## Step 10.4: Change permissions with `chmod`

<img width="979" height="102" alt="image" src="https://github.com/user-attachments/assets/7cfc0c3e-a23f-487e-9c3b-2896a3051850" />

### Adding permission to execute

<img width="672" height="195" alt="image" src="https://github.com/user-attachments/assets/b085a6b5-7b96-4dc4-9cae-0806cfa9efc7" />

### Setting exact permissions using the numeric method

<img width="763" height="195" alt="image" src="https://github.com/user-attachments/assets/5bada499-66b4-4d0e-a5d2-2217cf51bcac" />

`755` lets the owner read, write and execute, while group and others can read and execute. `644` lets the owner read and write, while group and others can only read.

### Adjusting single categories with the symbolic method

<img width="814" height="213" alt="image" src="https://github.com/user-attachments/assets/52771f8f-7b39-4dde-aff7-530f5eb53e76" />

### Execute permission on a directory

On a directory, the execute permission means permission to enter and traverse it:

<img width="814" height="276" alt="image" src="https://github.com/user-attachments/assets/3afa14a0-04c7-43a1-aaf9-94d811cc8f40" />

## Step 10.5: Change permissions recursively (`chmod -R`)

<img width="814" height="469" alt="image" src="https://github.com/user-attachments/assets/10c8ba3a-8dc0-4454-8d0e-0786eb78f00a" />

## Step 10.6: Change the owner with `chown`

<img width="930" height="336" alt="image" src="https://github.com/user-attachments/assets/682a372c-b977-4d61-abd5-305b8ec45cdd" />

## Step 10.7: Change the group with `chgrp`

<img width="930" height="162" alt="image" src="https://github.com/user-attachments/assets/385f3bfc-06dc-4698-8ad7-213a8e26ce8c" />

## Step 10.8: Real-world example – a shared directory for the developers group

<img width="976" height="423" alt="image" src="https://github.com/user-attachments/assets/092560f0-0623-48e3-aba1-94c687931796" />

---

# Cleaning the Lab

<img width="1578" height="672" alt="image" src="https://github.com/user-attachments/assets/c2d69624-fc2d-4849-acb1-fa9b427400ba" />
















