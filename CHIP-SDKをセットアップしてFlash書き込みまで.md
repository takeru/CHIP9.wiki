https://nextthingco.zendesk.com/hc/en-us/articles/210863457-Installing-C-H-I-P-SDK-

```
VirtualBoxはインストール済み。

% brew install caskroom/cask/brew-cask

% brew cask install vagrant

% git clone https://github.com/NextThingCo/CHIP-SDK

% cd CHIP-SDK

% vagrant up

% vagrant ssh

vagrant@vagrant-ubuntu-trusty-32:~$ ./CHIP-SDK/setup_ubuntu1404.sh

vagrant@vagrant-ubuntu-trusty-32:~$ exit
```

https://nextthingco.zendesk.com/hc/en-us/articles/210864097

```
% vagrant ssh
vagrant@vagrant-ubuntu-trusty-32:~$

vagrant@vagrant-ubuntu-trusty-32:~$ cd CHIP-tools
vagrant@vagrant-ubuntu-trusty-32:~/CHIP-tools$ ./chip-update-firmware.sh
```

```
vagrant@vagrant-ubuntu-trusty-32:~/CHIP-tools$ cu -l /dev/ttyACM0 -s 115200
Connected.

Welcome to CHIP Buildroot build 68 rev 7c9b1c77

CHIP Buildroot contains various open source software.

The source code can be downloaded from:
http://opensource.nextthing.co/chip/buildroot/stable/68/build68.tar.gz

chip login: root
Password:
```
パスワードは"chip"だった。

```
# hwtest


############################################################
# [ CHIP HW TEST ]                                         #
############################################################


# Turn on wlan0...OK
# Turn on wlan1...OK
# Hardware list...OK
# I2C bus 0...OK
# I2C bus 1...OK
# I2C bus 2...OK
# testing AXP209 on I2C bus 0...OK
# GPIO expander test...OK
# Doing 10s stress test...OK
# Wifi enumeration test...OK
### ALL TESTS PASSED ###
```



```

# cat /proc/cpuinfo
processor	: 0
model name	: ARMv7 Processor rev 2 (v7l)
BogoMIPS	: 1001.88
Features	: half thumb fastmult vfp edsp neon vfpv3 tls vfpd32
CPU implementer	: 0x41
CPU architecture: 7
CPU variant	: 0x3
CPU part	: 0xc08
CPU revision	: 2

Hardware	: Allwinner sun4i/sun5i Families
Revision	: 0000
Serial		: 16254204050252e4
# cat /proc/meminfo
MemTotal:         502476 kB
MemFree:          465868 kB
MemAvailable:     468620 kB
Buffers:               0 kB
Cached:             9780 kB
SwapCached:            0 kB
Active:             4932 kB
Inactive:           6672 kB
Active(anon):       1880 kB
Inactive(anon):       44 kB
Active(file):       3052 kB
Inactive(file):     6628 kB
Unevictable:           0 kB
Mlocked:               0 kB
HighTotal:           424 kB
HighFree:            292 kB
LowTotal:         502052 kB
LowFree:          465576 kB
SwapTotal:             0 kB
SwapFree:              0 kB
Dirty:                 0 kB
Writeback:             0 kB
AnonPages:          1852 kB
Mapped:             4072 kB
Shmem:               100 kB
Slab:               6896 kB
SReclaimable:       1324 kB
SUnreclaim:         5572 kB
KernelStack:         448 kB
PageTables:          192 kB
NFS_Unstable:          0 kB
Bounce:                0 kB
WritebackTmp:          0 kB
CommitLimit:      251236 kB
Committed_AS:       5404 kB
VmallocTotal:     507904 kB
VmallocUsed:       14592 kB
VmallocChunk:     486128 kB

```



```
# ps
PID   USER     COMMAND
    1 root     init
    2 root     [kthreadd]
    3 root     [ksoftirqd/0]
    5 root     [kworker/0:0H]
    7 root     [rcu_sched]
    8 root     [rcu_bh]
    9 root     [migration/0]
   10 root     [watchdog/0]
   11 root     [khelper]
   12 root     [kdevtmpfs]
   13 root     [netns]
   14 root     [perf]
   15 root     [khungtaskd]
   16 root     [writeback]
   17 root     [crypto]
   18 root     [bioset]
   19 root     [kblockd]
   20 root     [kworker/0:1]
   21 root     [kswapd0]
   22 root     [fsnotify_mark]
   50 root     [kworker/u2:1]
   61 root     [irq/65-axp20x_i]
   62 root     [irq/33-2-0038]
   63 root     [irq/20-sunxi-mm]
   66 root     [kworker/u2:4]
   67 root     [ipv6_addrconf]
   68 root     [deferwq]
   69 root     [kworker/0:2]
   70 root     [ubi_bgt0d]
   71 root     [ubifs_bgt0_0]
   85 root     /sbin/syslogd -n
   86 root     /sbin/klogd -n
   88 root     [cfg80211]
   89 root     [ksdioirqd/mmc0]
  101 dbus     dbus-daemon --system
  117 root     /usr/sbin/wpa_supplicant -u
  120 root     /usr/sbin/connmand -n
  138 root     /usr/sbin/sshd
  158 root     /sbin/rtk_hciattach -n -s 115200 /dev/ttyS1 rtk_h5
  161 root     /sbin/getty -L ttyS0 115200 vt100
  162 root     /usr/libexec/bluetooth/bluetoothd
  164 root     /sbin/getty -L tty0 115200 vt100
  167 root     [kworker/u3:0]
  168 root     [hci0]
  169 root     [hci0]
  171 root     [kworker/u3:2]
  175 root     -sh
  182 root     [RTW_XMIT_THREAD]
  183 root     [RTW_CMD_THREAD]
  184 root     [RTWHALXT]
  185 root     [RTWHALXT]
  245 root     ps

Mem: 36568K used, 465908K free, 100K shrd, 0K buff, 9824K cached
CPU:   0% usr   9% sys   0% nic  90% idle   0% io   0% irq   0% sirq
Load average: 0.09 0.31 0.16 1/52 244
  PID  PPID USER     STAT   VSZ %VSZ %CPU COMMAND
  244   175 root     R     1988   0%   9% top -n1
  120     1 root     S     5944   1%   0% /usr/sbin/connmand -n
  117     1 root     S     5748   1%   0% /usr/sbin/wpa_supplicant -u
  138     1 root     S     4348   1%   0% /usr/sbin/sshd
  162     1 root     S     3676   1%   0% /usr/libexec/bluetooth/bluetoothd
  101     1 dbus     S     2232   0%   0% dbus-daemon --system
  175     1 root     S     2092   0%   0% -sh
  164     1 root     S     1992   0%   0% /sbin/getty -L tty0 115200 vt100
  161     1 root     S     1992   0%   0% /sbin/getty -L ttyS0 115200 vt100
    1     0 root     S     1988   0%   0% init
   86     1 root     S     1988   0%   0% /sbin/klogd -n
   85     1 root     S     1988   0%   0% /sbin/syslogd -n
  158     1 root     S     1408   0%   0% /sbin/rtk_hciattach -n -s 115200 /dev/
   20     2 root     SW       0   0%   0% [kworker/0:1]
   66     2 root     SW       0   0%   0% [kworker/u2:4]
   12     2 root     SW       0   0%   0% [kdevtmpfs]
   70     2 root     SW       0   0%   0% [ubi_bgt0d]
   50     2 root     SW       0   0%   0% [kworker/u2:1]
  183     2 root     SW       0   0%   0% [RTW_CMD_THREAD]
    2     0 root     SW       0   0%   0% [kthreadd]

# df -h
Filesystem                Size      Used Available Use% Mounted on
ubi0:rootfs               3.6G     21.4M      3.6G   1% /
devtmpfs                245.2M         0    245.2M   0% /dev
tmpfs                   245.3M         0    245.3M   0% /dev/shm
tmpfs                   245.3M     60.0K    245.3M   0% /tmp
tmpfs                   245.3M     40.0K    245.3M   0% /run
```

