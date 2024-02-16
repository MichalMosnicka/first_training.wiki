# Základní linuxové příkazy

* **man**
-manuálové stránky 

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
***
## pohyb v adresářích

* **cd**
-příkaz slouží pro pohyb v adresářích

* **cd**
-přesun do domovského adresáře

```text
michal@debian:/$ cd
michal@debian:~$ pwd
/home/michal
```
* **cd /home/michal/**
-přesun do domovského adresáře za pomoci zápisu celé cesty

```text
michal@debian:/$ cd /home/michal/
michal@debian:~$ pwd
/home/michal
```

* **cd /**
-přesun do kořenového adresáře 

```text
michal@debian:~$ cd /
michal@debian:/$ pwd
/
```

* **cd**
-přesun do adresáře ssh za pomoci zápisu celé cesty

```text
michal@debian:/$ cd /etc/ssh
michal@debian:/etc/ssh$ pwd
/etc/ssh
```


***

## Souborový systém a adresářová struktura

* **grep**
-vyhledává vzory v jednotlivých složkách 

```text
michal@debian:~$ ps -ef|grep michal//
michal      4966    2949  0 09:28 pts/0    00:00:00 grep michal//
```

* **cd**
-slouží k pohybu v a adresářích

```text
michal@debian:~$ cd data/first_training.wiki/
michal@debian:~/data/first_training.wiki$ 
```

* **pwd**
-Napíše v jakém adresáři se nacházím

```text
michal@debian:~/Desktop$ pwd
/home/michal/Desktop
michal@debian:~/Desktop$
```

* **ls**
-vypíše obsah adresáře

```text
michal@debian:~$ ls
data  Desktop  Documents  Downloads  Music  Pictures  Public  Templates  test1  test2  test.sh  Videos

```

* **ls -l**
-vypíše obsah adresáře a použije formát dlouhého výpisu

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

* **df** 
-využití filesystemu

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
* **df -h**
-přepíše využití filesystemu na čitelnější jednotky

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

* **more** -vypíše obsah souboru

* **cat** -vypíše obsah souboru

* **less** -vypíše obsah souboru


```text
michal@debian:~/data/first_training.wiki$ more linux_base_commands.md 
```

***

## Uživatelé a přístupová práva

* **id**
-informace o uživateli

```text
michal@debian:~$ id
uid=1000(michal) gid=1000(michal) groups=1000(michal),24(cdrom),25(floppy),29(audio),30(dip),44(video),46(plugdev),100(users),106(netdev),112(bluetooth),114(lpadmin),117(scanner)
```

* **su**
-změna uživatele

```text
michal@debian:~$ su
Password: 
root@debian:/home/michal#
```

* **su -l**
-změna uživatele včetně načtení profilů

```text
michal@debian:~$ su -l
Password: 
root@debian:~# 
```

***

## Procesy


* **ps**
-vypíše všechy v tu chcíly běžící procesy

```text
  PID TTY          TIME CMD
   3369 pts/1    00:00:00 bash
   3685 pts/1    00:00:00 ps
```

* **ps -ef**
-vypíše veškeré procesy které proběhly od bootu 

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

```

***

## Networking

* **ip a**
-Výpis konfigurace sítě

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
* **ip r**
-výpis z rootovací tabulky

```text
michal@debian:~$ ip r
default via 10.0.0.138 dev wlp0s20f3 proto dhcp src 10.0.0.89 metric 600 
10.0.0.0/24 dev wlp0s20f3 proto kernel scope link src 10.0.0.89 metric 600 
169.254.0.0/16 dev wlp0s20f3 scope link metric 1000 
```
* **ssh -l jmeno ip**
-vzdálené přihlášní k serveru pomocí ssh klienta

```text
michal@debian:~$ ssh -l root 192.168.122.80
root@192.168.122.80's password: 
Activate the web console with: systemctl enable --now cockpit.socket

Last login: Wed Feb 14 02:56:41 2024
[root@localhost ~]# 

```

***

## Instalace a správa balíků

* **apt install název balíčku**
-nainstaluje daný balíček

* **apt upgrade název balíčku**
-vylepší daný balíček

* **apt remove název balíčku**
-odstraní daný balíček

* **apt search název balíčku**
-vyhledá daný balíček

* **apt list --installed**
-vytvoří seznam instalovaných balíčků

* **apt list --upgradeable**
-vytvoří seznam možně vylepšitelných balíčků 

***

## Verzovací system git

Uložení nové verze souboru na githup z lokálního repository
```text
git commint -a - provede commit změn do lokálniho repository
git push - provede přenesení aktuálního lokálního repository na vzdálený git server (githup)
```
* **git status** 
-zobrazí status aktuálního stavu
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

* **git add**
-přidání nového souboru do repository

* **git rm** 
-odebrání soubory z repository



