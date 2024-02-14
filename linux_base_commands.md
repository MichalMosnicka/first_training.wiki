# Základní linuxové příkazy

**man**
manuálové stránky 

```text
michal@debian:~$ man man

NAME
       man - an interface to the system reference manuals

SYNOPSIS
       man [man options] [[section] page ...] ...
       man -k [apropos options] regexp ...
       man -K [man options] [section] term ...
       man -f [whatis options] page ...
       man -l [man options] file ...
       man -w|-W [man options] page ...

```

## Souborový systém a adresářová struktura

**grep**
vyhledává vzory v jednotlivých složkách 

```text
michal@debian:~$ ps -ef|grep michal//
michal      4966    2949  0 09:28 pts/0    00:00:00 grep michal//
```

**cd**
slouží k pohybu v a adresářích

```text
michal@debian:~$ cd data/first_training.wiki/
michal@debian:~/data/first_training.wiki$ 
```

**ls**
vypíše obsah adresáře

```text
michal@debian:~$ ls
data  Desktop  Documents  Downloads  Music  Pictures  Public  Templates  test1  test2  test.sh  Videos

```

**ls -l**
vypíše obsah adresáře a použije formát dlouhého výpisu

```text
michal@debian:~$ ls -l
total 48
drwxr-xr-x 4 michal michal 4096 Feb 13 15:31 data
drwxr-xr-x 2 michal michal 4096 Feb 12 10:15 Desktop
drwxr-xr-x 2 michal michal 4096 Feb 13 16:07 Documents
drwxr-xr-x 2 michal michal 4096 Feb 12 18:11 Downloads
drwxr-xr-x 2 michal michal 4096 Feb 12 10:15 Music
drwxr-xr-x 2 michal michal 4096 Feb 12 10:15 Pictures
drwxr-xr-x 2 michal michal 4096 Feb 12 10:15 Public
drwxr-xr-x 2 michal michal 4096 Feb 12 10:15 Templates
drwxr-xr-x 4 michal michal 4096 Feb 13 13:14 test1
drwxr-xr-x 2 michal michal 4096 Feb 13 13:13 test2
-rwxr--r-- 1 michal michal   32 Feb 13 13:30 test.sh
drwxr-xr-x 2 michal michal 4096 Feb 12 10:15 Videos

```

**df** 
využití filesystemu

```text
michal@debian:~$ df
Filesystem                  1K-blocks    Used Available Use% Mounted on
udev                          8043092       0   8043092   0% /dev
tmpfs                         1615532    1876   1613656   1% /run
/dev/mapper/debian--vg-root  23852880 5907844  16708044  27% /
tmpfs                         8077644       0   8077644   0% /dev/shm
tmpfs                            5120       8      5112   1% /run/lock
/dev/nvme0n1p2                 466026  122569    318472  28% /boot
/dev/mapper/debian--vg-tmp    1880592     156   1766568   1% /tmp
/dev/mapper/debian--vg-var    9509056  417716   8586716   5% /var
/dev/mapper/debian--vg-home 346822664 8351428 320780408   3% /home
/dev/nvme0n1p1                 523248    5972    517276   2% /boot/efi
tmpfs                         1615528      92   1615436   1% /run/user/1000
```
**df -h**
přepíše využití filesystemu na čitelnější jednotky

```text
michal@debian:~$ df -h
Filesystem                   Size  Used Avail Use% Mounted on
udev                         7.7G     0  7.7G   0% /dev
tmpfs                        1.6G  1.9M  1.6G   1% /run
/dev/mapper/debian--vg-root   23G  5.7G   16G  27% /
tmpfs                        7.8G     0  7.8G   0% /dev/shm
tmpfs                        5.0M  8.0K  5.0M   1% /run/lock
/dev/nvme0n1p2               456M  120M  312M  28% /boot
/dev/mapper/debian--vg-tmp   1.8G  156K  1.7G   1% /tmp
/dev/mapper/debian--vg-var   9.1G  408M  8.2G   5% /var
/dev/mapper/debian--vg-home  331G  8.0G  306G   3% /home
/dev/nvme0n1p1               511M  5.9M  506M   2% /boot/efi
tmpfs                        1.6G   92K  1.6G   1% /run/user/1000
```

**more**
**cat** 
**less**
vypíše obsah souboru

```text
michal@debian:~/data/first_training.wiki$ more linux_base_commands.md 
```

## Uživatelé a přístupová práva

**id**
informace o uživateli

```text
michal@debian:~$ id
uid=1000(michal) gid=1000(michal) groups=1000(michal),24(cdrom),25(floppy),29(audio),30(dip),44(video),46(plugdev),100(users),106(netdev),112(bluetooth),114(lpadmin),117(scanner)
```

**su**
změna uživatele

```text
michal@debian:~$ su
Password: 
root@debian:/home/michal#
```

**su -l**
změna uživatele včetně načtení profilů

```text
michal@debian:~$ su -l
Password: 
root@debian:~# 
```
## Procesy


**pwd**
Napíše kde se nacházím

```text
michal@debian:~/Desktop$ pwd
/home/michal/Desktop
michal@debian:~/Desktop$
```


**ps**
vypíše všechy v tu chcíly běžící procesy

```text
  PID TTY          TIME CMD
   3369 pts/1    00:00:00 bash
   3685 pts/1    00:00:00 ps
```

**ps -ef**
vypíše veškeré procesy které proběhly od bootu 

```text
UID          PID    PPID  C STIME TTY          TIME CMD
root           1       0  0 15:21 ?        00:00:00 /sbin/init
root           2       0  0 15:21 ?        00:00:00 [kthreadd]
root           3       2  0 15:21 ?        00:00:00 [rcu_gp]
root           4       2  0 15:21 ?        00:00:00 [rcu_par_gp]
root           5       2  0 15:21 ?        00:00:00 [slub_flushwq]
root           6       2  0 15:21 ?        00:00:00 [netns]
root           8       2  0 15:21 ?        00:00:00 [kworker/0:0H-events_highpri]
root          10       2  0 15:21 ?        00:00:00 [mm_percpu_wq]
root          11       2  0 15:21 ?        00:00:00 [rcu_tasks_kthread]
root          12       2  0 15:21 ?        00:00:00 [rcu_tasks_rude_kthread]
root          13       2  0 15:21 ?        00:00:00 [rcu_tasks_trace_kthread]
root          14       2  0 15:21 ?        00:00:00 [ksoftirqd/0]
root          15       2  0 15:21 ?        00:00:00 [rcu_preempt]
root          16       2  0 15:21 ?        00:00:00 [migration/0]
root          18       2  0 15:21 ?        00:00:00 [cpuhp/0]
root          19       2  0 15:21 ?        00:00:00 [cpuhp/1]
root          20       2  0 15:21 ?        00:00:00 [migration/1]
root          21       2  0 15:21 ?        00:00:00 [ksoftirqd/1]
root          23       2  0 15:21 ?        00:00:00 [kworker/1:0H-events_highpri]
root          24       2  0 15:21 ?        00:00:00 [cpuhp/2]
root          25       2  0 15:21 ?        00:00:00 [migration/2]
root          26       2  0 15:21 ?        00:00:00 [ksoftirqd/2]
root          28       2  0 15:21 ?        00:00:00 [kworker/2:0H-events_highpri]
root          29       2  0 15:21 ?        00:00:00 [cpuhp/3]
root          30       2  0 15:21 ?        00:00:00 [migration/3]
root          31       2  0 15:21 ?        00:00:00 [ksoftirqd/3]
root          33       2  0 15:21 ?        00:00:00 [kworker/3:0H-events_highpri]
root          34       2  0 15:21 ?        00:00:00 [cpuhp/4]
root          35       2  0 15:21 ?        00:00:00 [migration/4]
root          36       2  0 15:21 ?        00:00:00 [ksoftirqd/4]
root          38       2  0 15:21 ?        00:00:00 [kworker/4:0H-events_highpri]
root          39       2  0 15:21 ?        00:00:00 [cpuhp/5]
root          40       2  0 15:21 ?        00:00:00 [migration/5]
root          41       2  0 15:21 ?        00:00:00 [ksoftirqd/5]
root          43       2  0 15:21 ?        00:00:00 [kworker/5:0H-events_highpri]
root          44       2  0 15:21 ?        00:00:00 [cpuhp/6]
root          45       2  0 15:21 ?        00:00:00 [migration/6]
root          46       2  0 15:21 ?        00:00:00 [ksoftirqd/6]
root          48       2  0 15:21 ?        00:00:00 [kworker/6:0H-events_highpri]
root          49       2  0 15:21 ?        00:00:00 [cpuhp/7]
root          50       2  0 15:21 ?        00:00:00 [migration/7]
root          51       2  0 15:21 ?        00:00:00 [ksoftirqd/7]
root          53       2  0 15:21 ?        00:00:00 [kworker/7:0H-events_highpri]
root          62       2  0 15:21 ?        00:00:00 [kdevtmpfs]
root          63       2  0 15:21 ?        00:00:00 [inet_frag_wq]
root          64       2  0 15:21 ?        00:00:00 [kauditd]
root          65       2  0 15:21 ?        00:00:00 [khungtaskd]
root          66       2  0 15:21 ?        00:00:00 [oom_reaper]
root          67       2  0 15:21 ?        00:00:00 [writeback]
root          68       2  0 15:21 ?        00:00:00 [kcompactd0]
root          69       2  0 15:21 ?        00:00:00 [ksmd]
root          71       2  0 15:21 ?        00:00:00 [khugepaged]
root          72       2  0 15:21 ?        00:00:00 [kintegrityd]
root          73       2  0 15:21 ?        00:00:00 [kblockd]
root          74       2  0 15:21 ?        00:00:00 [blkcg_punt_bio]
root          75       2  0 15:21 ?        00:00:00 [tpm_dev_wq]
root          76       2  0 15:21 ?        00:00:00 [edac-poller]
root          77       2  0 15:21 ?        00:00:00 [devfreq_wq]
root          79       2  0 15:21 ?        00:00:00 [kworker/5:1H-kblockd]
root          80       2  0 15:21 ?        00:00:00 [kswapd0]
root          82       2  0 15:21 ?        00:00:00 [kworker/4:1-events]
root          88       2  0 15:21 ?        00:00:00 [kthrotld]
root          93       2  0 15:21 ?        00:00:00 [acpi_thermal_pm]
root          94       2  0 15:21 ?        00:00:00 [hwrng]
root          95       2  0 15:21 ?        00:00:00 [mld]
root          96       2  0 15:21 ?        00:00:00 [kworker/2:1H-events_highpri]
root          97       2  0 15:21 ?        00:00:00 [ipv6_addrconf]
root         102       2  0 15:21 ?        00:00:00 [kstrp]
root         107       2  0 15:21 ?        00:00:00 [zswap-shrink]
root         108       2  0 15:21 ?        00:00:01 [kworker/u17:0-i915_flip]
root         163       2  0 15:21 ?        00:00:00 [kworker/4:1H-kblockd]
root         164       2  0 15:21 ?        00:00:00 [kworker/0:1H-events_highpri]
root         165       2  0 15:21 ?        00:00:00 [kworker/6:1H-kblockd]
root         166       2  0 15:21 ?        00:00:00 [kworker/1:1H-events_highpri]
root         167       2  0 15:21 ?        00:00:00 [kworker/3:1H-kblockd]
root         168       2  0 15:21 ?        00:00:00 [kworker/7:1H-kblockd]
root         197       2  0 15:21 ?        00:00:03 [irq/142-ELAN06FA:00]
root         198       2  0 15:21 ?        00:00:00 [ata_sff]
root         203       2  0 15:21 ?        00:00:00 [scsi_eh_0]
root         204       2  0 15:21 ?        00:00:00 [scsi_tmf_0]
root         205       2  0 15:21 ?        00:00:00 [scsi_eh_1]
root         206       2  0 15:21 ?        00:00:00 [scsi_tmf_1]
root         207       2  0 15:21 ?        00:00:00 [spi0]
root         213       2  0 15:21 ?        00:00:00 [nvme-wq]
root         214       2  0 15:21 ?        00:00:00 [nvme-reset-wq]
root         215       2  0 15:21 ?        00:00:00 [nvme-delete-wq]
root         217       2  0 15:21 ?        00:00:00 [card0-crtc0]
root         218       2  0 15:21 ?        00:00:00 [card0-crtc1]
root         219       2  0 15:21 ?        00:00:00 [card0-crtc2]
root         220       2  0 15:21 ?        00:00:00 [card0-crtc3]
root         224       2  0 15:21 ?        00:00:00 [kdmflush/254:0]
root         225       2  0 15:21 ?        00:00:00 [kdmflush/254:1]
root         226       2  0 15:21 ?        00:00:00 [kdmflush/254:2]
root         228       2  0 15:21 ?        00:00:00 [kdmflush/254:3]
root         229       2  0 15:21 ?        00:00:00 [kdmflush/254:4]
root         277       2  0 15:21 ?        00:00:00 [jbd2/dm-0-8]
root         278       2  0 15:21 ?        00:00:00 [ext4-rsv-conver]
root         292       2  0 15:21 ?        00:00:00 [kworker/7:2-events]
root         330       1  0 15:21 ?        00:00:00 /lib/systemd/systemd-journald
root         348       1  0 15:21 ?        00:00:00 /lib/systemd/systemd-udevd
root         422       2  0 15:21 ?        00:00:00 [watchdogd]
root         490       2  0 15:21 ?        00:00:00 [cryptd]
root         500       2  0 15:21 ?        00:00:00 [cfg80211]
root         571       2  0 15:21 ?        00:00:00 [irq/157-iwlwifi:default_queue]
root         572       2  0 15:21 ?        00:00:00 [irq/158-iwlwifi:queue_1]
root         573       2  0 15:21 ?        00:00:00 [irq/159-iwlwifi:queue_2]
root         574       2  0 15:21 ?        00:00:00 [irq/160-iwlwifi:queue_3]
root         575       2  0 15:21 ?        00:00:00 [irq/161-iwlwifi:queue_4]
root         576       2  0 15:21 ?        00:00:00 [irq/162-iwlwifi:queue_5]
root         577       2  0 15:21 ?        00:00:00 [irq/163-iwlwifi:queue_6]
root         578       2  0 15:21 ?        00:00:00 [irq/164-iwlwifi:queue_7]
root         579       2  0 15:21 ?        00:00:00 [irq/165-iwlwifi:queue_8]
root         580       2  0 15:21 ?        00:00:00 [irq/166-iwlwifi:exception]
root         622       2  0 15:21 ?        00:00:00 [irq/167-AudioDSP]
root         653       2  0 15:21 ?        00:00:00 [ext4-rsv-conver]
root         656       2  0 15:21 ?        00:00:00 [jbd2/dm-4-8]
root         657       2  0 15:21 ?        00:00:00 [ext4-rsv-conver]
root         658       2  0 15:21 ?        00:00:00 [jbd2/dm-1-8]
root         659       2  0 15:21 ?        00:00:00 [jbd2/dm-3-8]
root         660       2  0 15:21 ?        00:00:00 [ext4-rsv-conver]
root         661       2  0 15:21 ?        00:00:00 [ext4-rsv-conver]
systemd+     698       1  0 15:21 ?        00:00:00 /lib/systemd/systemd-timesyncd
root         737       1  0 15:21 ?        00:00:00 /usr/libexec/accounts-daemon
avahi        740       1  0 15:21 ?        00:00:00 avahi-daemon: running [debian.local]
root         741       1  0 15:21 ?        00:00:00 /usr/libexec/bluetooth/bluetoothd
root         742       1  0 15:21 ?        00:00:00 /usr/sbin/cron -f
message+     743       1  0 15:21 ?        00:00:01 /usr/bin/dbus-daemon --system --address=systemd: --nofork --nopidfile --systemd-activation --syslog-only
root         745       1  0 15:21 ?        00:00:00 /usr/libexec/low-memory-monitor
polkitd      746       1  0 15:21 ?        00:00:00 /usr/lib/polkit-1/polkitd --no-debug
root         747       1  0 15:21 ?        00:00:00 /usr/libexec/power-profiles-daemon
root         748       1  0 15:21 ?        00:00:00 /usr/libexec/switcheroo-control
root         749       1  0 15:21 ?        00:00:00 /lib/systemd/systemd-logind
root         750       1  0 15:21 ?        00:00:00 /lib/systemd/systemd-machined
root         751       1  0 15:21 ?        00:00:00 /usr/libexec/udisks2/udisksd
avahi        752     740  0 15:21 ?        00:00:00 avahi-daemon: chroot helper
root         770       2  0 15:21 ?        00:00:00 [psimon]
root         771       1  0 15:21 ?        00:00:00 /usr/sbin/NetworkManager --no-daemon
root         773       1  0 15:21 ?        00:00:00 /sbin/wpa_supplicant -u -s -O DIR=/run/wpa_supplicant GROUP=netdev
root         788       1  0 15:21 ?        00:00:00 /usr/sbin/ModemManager
root         828       1  0 15:21 ?        00:00:00 /usr/sbin/cupsd -l
root         857       1  0 15:21 ?        00:00:00 sshd: /usr/sbin/sshd -D [listener] 0 of 10-100 startups
root         873       1  0 15:21 ?        00:00:00 /usr/sbin/gdm3
rtkit        929       1  0 15:21 ?        00:00:00 /usr/libexec/rtkit-daemon
root        1014       2  0 15:21 ?        00:00:00 [krfcommd]
root        1054       1  0 15:21 ?        00:00:00 /usr/libexec/upowerd
colord      1121       1  0 15:21 ?        00:00:00 /usr/libexec/colord
root        1409       1  0 15:21 ?        00:00:00 /usr/sbin/cups-browsed
root        1440     857  0 15:26 ?        00:00:00 sshd: michal [priv]
michal      1447       1  0 15:26 ?        00:00:00 /lib/systemd/systemd --user
michal      1451    1447  0 15:26 ?        00:00:00 (sd-pam)
michal      1468    1447  0 15:26 ?        00:00:01 /usr/bin/pipewire
michal      1470    1447  0 15:26 ?        00:00:02 /usr/bin/wireplumber
michal      1471    1447  0 15:26 ?        00:00:01 /usr/bin/pipewire-pulse
michal      1481    1447  0 15:26 ?        00:00:00 /usr/bin/dbus-daemon --session --address=systemd: --nofork --nopidfile --systemd-activation --syslog-only
michal      1484    1440  0 15:26 ?        00:00:00 sshd: michal@pts/0
michal      1487    1447  0 15:26 ?        00:00:00 /usr/libexec/gvfsd
michal      1495    1447  0 15:26 ?        00:00:00 /usr/libexec/gvfsd-fuse /run/user/1000/gvfs -f
michal      1508    1484  0 15:26 pts/0    00:00:00 -bash
michal      1518    1447  0 15:26 ?        00:00:00 /usr/libexec/xdg-permission-store
michal      1523    1447  0 15:26 ?        00:00:00 /usr/libexec/tracker-miner-fs-3
michal      1528    1447  0 15:26 ?        00:00:00 /usr/libexec/gvfs-udisks2-volume-monitor
michal      1533    1447  0 15:26 ?        00:00:00 /usr/libexec/gvfs-goa-volume-monitor
michal      1537    1447  0 15:26 ?        00:00:00 /usr/libexec/goa-daemon
michal      1544    1447  0 15:26 ?        00:00:00 /usr/libexec/goa-identity-service
michal      1550    1447  0 15:26 ?        00:00:00 /usr/libexec/gvfs-mtp-volume-monitor
michal      1554    1447  0 15:26 ?        00:00:00 /usr/libexec/gvfs-afc-volume-monitor
michal      1559    1447  0 15:26 ?        00:00:00 /usr/libexec/gvfs-gphoto2-volume-monitor
root        1665     873  0 15:32 ?        00:00:00 gdm-session-worker [pam/gdm-password]
michal      1680    1447  0 15:32 ?        00:00:00 /usr/bin/gnome-keyring-daemon --foreground --components=pkcs11,secrets --control-directory=/run/user/1000/keyring
michal      1694    1665  0 15:32 tty2     00:00:00 /usr/libexec/gdm-wayland-session /usr/bin/gnome-session
michal      1698    1694  0 15:32 tty2     00:00:00 /usr/libexec/gnome-session-binary
michal      1736    1447  0 15:32 ?        00:00:00 /usr/libexec/gcr-ssh-agent /run/user/1000/gcr
michal      1737    1447  0 15:32 ?        00:00:00 /usr/libexec/gnome-session-ctl --monitor
michal      1738    1447  0 15:32 ?        00:00:00 ssh-agent -D -a /run/user/1000/openssh_agent
michal      1752    1447  0 15:32 ?        00:00:00 /usr/libexec/gnome-session-binary --systemd-service --session=gnome
michal      1782    1752  0 15:32 ?        00:00:00 /usr/libexec/at-spi-bus-launcher --launch-immediately
michal      1783    1447  2 15:32 ?        00:00:51 /usr/bin/gnome-shell
michal      1789    1782  0 15:32 ?        00:00:00 /usr/bin/dbus-daemon --config-file=/usr/share/defaults/at-spi2/accessibility.conf --nofork --print-address 11 --address=unix:path=/run/user/1000/at-spi/bus
michal      1899    1447  0 15:32 ?        00:00:00 /usr/libexec/gnome-shell-calendar-server
michal      1905    1447  0 15:32 ?        00:00:00 /usr/libexec/evolution-source-registry
michal      1932    1447  0 15:32 ?        00:00:00 /usr/bin/gjs /usr/share/gnome-shell/org.gnome.Shell.Notifications
michal      1934    1447  0 15:32 ?        00:00:00 /usr/libexec/at-spi2-registryd --use-gnome-session
michal      1950    1447  0 15:32 ?        00:00:00 /usr/libexec/evolution-calendar-factory
michal      1955    1447  0 15:32 ?        00:00:00 sh -c /usr/bin/ibus-daemon --panel disable $([ "$XDG_SESSION_TYPE" = "x11" ] && echo "--xim")
michal      1956    1447  0 15:32 ?        00:00:00 /usr/libexec/gsd-a11y-settings
michal      1958    1955  0 15:32 ?        00:00:01 /usr/bin/ibus-daemon --panel disable
michal      1959    1447  0 15:32 ?        00:00:00 /usr/libexec/gsd-color
michal      1961    1447  0 15:32 ?        00:00:00 /usr/libexec/gsd-datetime
michal      1964    1447  0 15:32 ?        00:00:00 /usr/libexec/gsd-housekeeping
michal      1966    1447  0 15:32 ?        00:00:00 /usr/libexec/gsd-keyboard
michal      1969    1447  0 15:32 ?        00:00:00 /usr/libexec/gsd-media-keys
michal      1972    1447  0 15:32 ?        00:00:00 /usr/libexec/gsd-power
michal      1973    1447  0 15:32 ?        00:00:00 /usr/libexec/gsd-print-notifications
michal      1976    1447  0 15:32 ?        00:00:00 /usr/libexec/gsd-rfkill
michal      1977    1447  0 15:32 ?        00:00:00 /usr/libexec/gsd-screensaver-proxy
michal      1978    1447  0 15:32 ?        00:00:00 /usr/libexec/gsd-sharing
michal      1981    1447  0 15:32 ?        00:00:00 /usr/libexec/gsd-smartcard
michal      1983    1752  0 15:32 ?        00:00:00 /usr/libexec/evolution-data-server/evolution-alarm-notify
michal      1984    1447  0 15:32 ?        00:00:00 /usr/libexec/gsd-sound
michal      1986    1447  0 15:32 ?        00:00:00 /usr/libexec/gsd-usb-protection
michal      1989    1447  0 15:32 ?        00:00:00 /usr/libexec/gsd-wacom
michal      2028    1752  0 15:32 ?        00:00:01 /usr/bin/gnome-software --gapplication-service
michal      2044    1958  0 15:32 ?        00:00:00 /usr/libexec/ibus-dconf
michal      2047    1958  0 15:32 ?        00:00:01 /usr/libexec/ibus-extension-gtk3
michal      2057    1447  0 15:32 ?        00:00:00 /usr/libexec/ibus-portal
michal      2058    1752  0 15:32 ?        00:00:00 /usr/libexec/gsd-disk-utility-notify
michal      2101    1447  0 15:32 ?        00:00:00 /usr/bin/gjs /usr/share/gnome-shell/org.gnome.ScreenSaver
michal      2131    1447  0 15:32 ?        00:00:00 /usr/libexec/gsd-printer
michal      2141    1447  0 15:32 ?        00:00:00 /usr/libexec/evolution-addressbook-factory
michal      2191    1958  0 15:32 ?        00:00:00 /usr/libexec/ibus-engine-simple
michal      2213    1447  0 15:32 ?        00:00:00 /usr/libexec/xdg-desktop-portal
michal      2217    1447  0 15:32 ?        00:00:00 /usr/libexec/xdg-document-portal
root        2222    2217  0 15:32 ?        00:00:00 fusermount3 -o rw,nosuid,nodev,fsname=portal,auto_unmount,subtype=portal -- /run/user/1000/doc
michal      2226    1447  0 15:32 ?        00:00:00 /usr/libexec/xdg-desktop-portal-gnome
michal      2263    1447  0 15:32 ?        00:00:00 /usr/libexec/xdg-desktop-portal-gtk
root        2276       1  0 15:32 ?        00:00:00 /usr/libexec/fwupd/fwupd
root        2726       2  0 15:32 ?        00:00:00 [kworker/5:0-events]
root        2731       2  0 15:32 ?        00:00:00 [kworker/6:9-events]
michal      2754    1447  0 15:33 ?        00:00:00 /usr/libexec/dconf-service
root        2765       2  0 15:33 ?        00:00:00 [kworker/4:2-inet_frag_wq]
michal      2790    1447  0 15:33 ?        00:00:00 /usr/libexec/gvfsd-metadata
root        2876       2  0 15:38 ?        00:00:00 [kworker/3:0-events]
root        2901       2  0 15:44 ?        00:00:00 [kworker/3:2-events]
root        2923       2  0 15:46 ?        00:00:00 [kworker/1:0-events]
root        2977       2  0 15:56 ?        00:00:00 [irq/146-mei_me]
root        2994       2  0 15:56 ?        00:00:00 [kworker/u16:38-events_unbound]
root        3000       2  0 15:56 ?        00:00:00 [kworker/0:1-events]
root        3004       2  0 15:56 ?        00:00:00 [kworker/5:4-events]
root        3030       2  0 15:56 ?        00:00:00 [kworker/u17:2-rb_allocator]
root        3059     348  0 15:56 ?        00:00:01 (udev-worker)
root        3060     348  0 15:56 ?        00:00:00 (udev-worker)
michal      3096    1447  1 15:58 ?        00:00:16 /usr/bin/gnome-text-editor --gapplication-service
michal      3146    1447  0 15:59 ?        00:00:00 /usr/bin/gnome-calendar --gapplication-service
michal      3153    1447  0 15:59 ?        00:00:04 /usr/libexec/gnome-terminal-server
michal      3189    1487  0 15:59 ?        00:00:00 /usr/libexec/gvfsd-trash --spawner :1.5 /org/gtk/gvfs/exec_spaw/0
michal      3369    3153  0 15:59 pts/1    00:00:00 bash
root        3391       2  0 16:00 ?        00:00:00 [kworker/2:2-events]
root        3396       2  0 16:01 ?        00:00:00 [kworker/6:0-cgroup_destroy]
root        3411       2  0 16:03 ?        00:00:00 [kworker/1:1-inet_frag_wq]
michal      3431    1783  0 16:04 ?        00:00:03 gnome-control-center
root        3494       2  0 16:06 ?        00:00:00 [kworker/2:1-events]
root        3498       2  0 16:06 ?        00:00:00 [kworker/0:2-events]
root        3499       2  0 16:06 ?        00:00:00 [kworker/7:0-events]
michal      3506    1447  0 16:07 ?        00:00:00 /usr/bin/nautilus --gapplication-service
michal      3533    1487  0 16:07 ?        00:00:00 /usr/libexec/gvfsd-recent --spawner :1.5 /org/gtk/gvfs/exec_spaw/1
root        3559       2  0 16:07 ?        00:00:00 [kworker/5:1-events]
root        3560       2  0 16:07 ?        00:00:00 [kworker/4:0-events]
michal      3562    1447  0 16:07 ?        00:00:00 /usr/lib/libreoffice/program/oosplash --writer file:///home/michal/Documents/Untitled%201.odt
michal      3575    1783  0 16:07 ?        00:00:00 /usr/bin/Xwayland :0 -rootless -noreset -accessx -core -auth /run/user/1000/.mutter-Xwaylandauth.S4LYI2 -listenfd 4 -listenfd 5 -displayfd 6 -initfd 7
michal      3594    1447  0 16:07 ?        00:00:00 /usr/libexec/gsd-xsettings
michal      3622    1447  0 16:07 ?        00:00:00 /usr/libexec/ibus-x11
michal      3630    3562  0 16:07 ?        00:00:02 /usr/lib/libreoffice/program/soffice.bin --writer file:///home/michal/Documents/Untitled%201.odt --splash-pipe=5
root        3665       2  0 16:07 ?        00:00:00 [kworker/u16:1-events_unbound]
root        3666       2  0 16:07 ?        00:00:00 [kworker/u16:2-flush-254:4]
root        3670       2  0 16:08 ?        00:00:00 [kworker/1:2-cgroup_destroy]
root        3671       2  0 16:08 ?        00:00:00 [kworker/6:1]
root        3672       2  0 16:08 ?        00:00:00 [kworker/6:2]
root        3677       2  0 16:08 ?        00:00:00 [kworker/u17:1]
root        3686       2  0 16:11 ?        00:00:00 [kworker/2:0-events]
root        3687       2  0 16:11 ?        00:00:00 [kworker/0:0-events]
root        3693       2  0 16:12 ?        00:00:00 [kworker/7:1-events]
michal      3696    3369  0 16:12 pts/1    00:00:00 ps -ef

```



## Networking

**ip a**
Výpis konfigurace sítě

```text
michal@debian:~/data/first_training.wiki$ ip a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute
       valid_lft forever preferred_lft forever
2: wlp0s20f3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default qlen 1000
    link/ether b0:dc:ef:c4:f4:23 brd ff:ff:ff:ff:ff:ff
    inet 10.0.0.89/24 brd 10.0.0.255 scope global dynamic noprefixroute wlp0s20f3
       valid_lft 85002sec preferred_lft 85002sec
    inet6 fe80::b2dc:efff:fec4:f423/64 scope link noprefixroute
       valid_lft forever preferred_lft forever
```
**ip r**
výpis z rootovací tabulky

```text
michal@debian:~$ ip r
default via 10.0.0.138 dev wlp0s20f3 proto dhcp src 10.0.0.89 metric 600 
10.0.0.0/24 dev wlp0s20f3 proto kernel scope link src 10.0.0.89 metric 600 
169.254.0.0/16 dev wlp0s20f3 scope link metric 1000 
```
**ssh -l jmeno ip**
vzdálené přihlášní k serveru pomocí ssh klienta

```text
michal@debian:~$ ssh -l root 192.168.122.80
root@192.168.122.80's password: 
Activate the web console with: systemctl enable --now cockpit.socket

Last login: Wed Feb 14 02:56:41 2024
[root@localhost ~]# 

```

## Instalace a správa balíků

**apt install název balíčku**
nainstaluje daný balíček

**apt upgrade název balíčku**
vylepší daný balíček

**apt remove název balíčku**
odstraní daný balíček

**apt search název balíčku**
vyhledá daný balíček

**apt list --installed**
vytvoří seznam instalovaných balíčků

**apt list --upgradeable**
vytvoří seznam možně vylepšitelných balíčků 

## Verzovací system git

Uložení nové verze souboru na githup z lokálního repository
```text
git commint -a - provede commit změn do lokálniho repository
git push - provede přenesení aktuálního lokálního repository na vzdálený git server (githup)
```
git status - zobrazí status aktuálního stavu
```text
michal@debian:~/data/first_training.wiki$ git status
On branch master
Your branch is up to date with 'origin/master'.

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
    modified:   linux_base_commands.md

no changes added to commit (use "git add" and/or "git commit -a")
```

git add - přidání nového souboru do repository

git rm - odebrání soubory z repository



