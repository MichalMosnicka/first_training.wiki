## SLUŽBY

* **Služby se spravují pomocí commandu systemctl**  
* **Mezi služby patří:**  
-**sshd**  
-**zabbix-agent**  
-**httpd**  
-**firewalld**  
* **služby zaobstarávají správné spuštění procesu**  
* **Služby se spravují pomocí commandu systemctl**  

***

* **systemctl status httpd**
 -zjisti aktuální stav služby httpd
 
 * **systemctl start httpd**
 -zapni službu httpd
 
 * **systemctl stop httpd**
 -vypni službu httpd


* **systemctl enable httpd**
-automaticky se služba httpd zapne po rebootu


* **systemctl disable httpd**
-služba httpd se přestane zapínat automaticky

* **systemctl is-enabled httpd**
-zjistí zda se služba spouští automaticky


***
## PROCESY 

* **Proces je synonymem pro běžící program**  
* **mezi procesy/programy patří:**  
-**ssh**  
-**http**  
-**firewall**  

***

* **ss**
-používá se k výpisu otevřených portů (socketů). Umožňuje zobrazovat informace podobné netstatu

* **ss -a**
-vypíše všechny otevřené porty

* **ss -n**
-vypíše všechny otevřené porty v číselné formě



***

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

