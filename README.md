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
