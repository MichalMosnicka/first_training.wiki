## přesměrování výstupu do složky a
 
 * **ps -ef > /tmp/a**
-vypíše veškeré procesy které proběhly od bootu do složky a
 
 * **cat /tmp/a**
 -vypíše obsah složky a
 
```text
[root@vm5 ~]# ps -ef > /tmp/a
[root@vm5 ~]# cat /tmp/a
UID          PID    PPID  C STIME TTY          TIME CMD
root           1       0  0 06:32 ?        00:00:01 /usr/lib/systemd/systemd --switched-root --system --deserialize 16
root           2       0  0 06:32 ?        00:00:00 [kthreadd]
root           3       2  0 06:32 ?        00:00:00 [rcu_gp]
root           4       2  0 06:32 ?        00:00:00 [rcu_par_gp]
root           5       2  0 06:32 ?        00:00:00 [slub_flushwq]
root           7       2  0 06:32 ?        00:00:00 [kworker/0:0H-events_highpri]
root          10       2  0 06:32 ?        00:00:00 [mm_percpu_wq]
root          11       2  0 06:32 ?        00:00:00 [rcu_tasks_rude_]
root          12       2  0 06:32 ?        00:00:00 [rcu_tasks_trace]
root          13       2  0 06:32 ?        00:00:00 [ksoftirqd/0]
root          14       2  0 06:32 ?        00:00:00 [rcu_sched]
root          15       2  0 06:32 ?        00:00:00 [migration/0]

```
 
 * **ls -la / >> /tmp/a**
 -vypíše veškeré soubory včetně ukrytých do složky a
 * **cat /tmp/a**
 -vypíše obsah složky a

```text
[root@vm5 ~]# ls -la / >> /tmp/a
[root@vm5 ~]# cat /tmp/a
root        1740    1725  0 06:32 ?        00:00:00 sshd: root@pts/0
root        1741    1740  0 06:32 pts/0    00:00:00 -bash
root        1837       2  0 06:47 ?        00:00:00 [kworker/1:1]
root        1858       2  0 06:49 ?        00:00:00 [kworker/0:0-kdmflush/253:0]
root        1896       2  0 06:54 ?        00:00:00 [kworker/0:1-mm_percpu_wq]
root        1917       2  0 07:00 ?        00:00:00 [kworker/0:2-events]
root        1956    1741  0 07:04 pts/0    00:00:00 ps -ef
total 24
dr-xr-xr-x.  17 root root  224 Feb 19 05:38 .
dr-xr-xr-x.  17 root root  224 Feb 19 05:38 ..
lrwxrwxrwx.   1 root root    7 Oct 10  2021 bin -> usr/bin
dr-xr-xr-x.   5 root root 4096 Feb 19 05:42 boot

```
