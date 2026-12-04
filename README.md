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
