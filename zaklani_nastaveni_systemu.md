# Základní nastavení linuxového serverového systmému po instalaci

## Nastavení názvu serveru 
### hostnamectl
 
 
* **hostnamectl**
  -ukaž název serveru
  
  ```text
  
  Static hostname: localhost.localdomain
  
  ```
  
* **hostnamectl set-hostname vm1.localdomain**
  -změň název serveru na vm1.localdomain

* **hostnamectl** 
  -ukaž název serveru 
  
  ```text
  
  Static hostname: vm1.localdomain
  
  ```
 
***


## Nastavení sítě - statická IP addressa
### nmcli
    
  * **nmcli**
  -nástroj pro ovládání NetworkManageru
  
 * **nmcli con show**
  -zobraz podrobnosti připojení 
 
 * **nmcli con show enp1s0**
  -zobraz podrobnosti připojení uživatele enp1s0
  
 * **nmcli con mod enp1s0 ipv4.method static ipv4.address 192.168.122.101/24**
  -přepiš ipv4.method na statickou a ipv4.address na 192.168.122.101/24
  
  * **nmcli con show enp1s0**
  -zobraz podrobnosti připojení uživatele enp1s0
  
 * **nmcli con mod enp1s0 ipv4.gateway 192.168.122.1 ipv4.dns 192.168.122.1**
  -přepiš ipv4.gateway na 192.168.122.1 a ipv4.dns na 192.168.122.1
  
 * **nmcli con show enp1s0**
  -zobraz podrobnosti připojení uživatele enp1s0

***

### nastavení -/etc/hosts
```text
obsah souboru /etc/hosts
```

* **nano hosts**
-lokální resolver který slouží k překladu doménových jmen na ip adresy


```text
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4
::1         localhost localhost.localdomain localhost6 localhost6.localdomain6
192.168.122.101 vm1.localdomain vm1
192.168.122.102 vm2.localdomain vm2

```

 
  ***


## Nastavení časového pásma a časové synchronizece
-k nastavení časového pásma slouží timedatectl

### timedatectl

* **timedatectl set-timezone Europe/Prague**
-nastaví časové pásmo na prahu

***





k časové sinchronizaci na systemu slouží služba chrony 

### chronyc  
-rozhraní příkazového řádku pro démona chrony

* **chronyc sources**
-Tento příkaz zobrazí informace o aktuálních zdrojích času, ke kterým chronyd přistupuje.
```text
[root@vm1 etc]# chronyc sources
MS Name/IP address         Stratum Poll Reach LastRx Last sample               
===============================================================================
^* tik.cesnet.cz                 1   6   377    20  +3431us[+3678us] +/-   16ms
^+ tak.cesnet.cz                 1   6   377    18  -2249us[-2249us] +/-   16ms 
```

* **chronyc sources -v**
-Tento příkaz zobrazí informace o aktuálních zdrojích času i s legendou, ke kterým chronyd přistupuje.

```text
[root@vm3 etc]# chronyc sources
MS Name/IP address         Stratum Poll Reach LastRx Last sample               
===============================================================================
^+ ns2.slunecny.net              5   6   377    14  +1797us[+2167us] +/-   14ms
^* ntp1.karneval.cz              2   6   377    14  -1019us[ -649us] +/-   16ms
^+ host-81-200-57-13.ip.nej>     1   7   377    12  +1722us[+1722us] +/-   21ms
^- pyrrha.fi.muni.cz             2   6   377    14  -1133us[-1133us] +/-   53ms
[root@vm3 etc]# systemctl restart chronyd.service 
[root@vm3 etc]# chronyc sources
MS Name/IP address         Stratum Poll Reach LastRx Last sample               
===============================================================================
^? tik.cesnet.cz                 1   6     1     1  -2141us[-2141us] +/-   16ms
^? tak.cesnet.cz                 1   6     1     1  -3244us[-3244us] +/-   18ms
[root@vm3 etc]# chronyc sources -v 

  .-- Source mode  '^' = server, '=' = peer, '#' = local clock.
 / .- Source state '*' = current best, '+' = combined, '-' = not combined,
| /             'x' = may be in error, '~' = too variable, '?' = unusable.
||                                                 .- xxxx [ yyyy ] +/- zzzz
||      Reachability register (octal) -.           |  xxxx = adjusted offset,
||      Log2(Polling interval) --.      |          |  yyyy = measured offset,
||                                \     |          |  zzzz = estimated error.
||                                 |    |           \
MS Name/IP address         Stratum Poll Reach LastRx Last sample               
===============================================================================
^- tik.cesnet.cz                 1   6    17    43  +1326us[+1326us] +/-   14ms
^* tak.cesnet.cz                 1   6    17    43   +227us[-1315us] +/-   16ms

```





***
### chronyd
-chrony deamon
 
```text
[root@vm1 etc]# systemctl status chronyd
● chronyd.service - NTP client/server
   Loaded: loaded (/usr/lib/systemd/system/chronyd.service; enabled; vendor preset: enabled)
   Active: active (running) since Wed 2024-02-21 15:22:44 CET; 27min ago
     Docs: man:chronyd(8)
           man:chrony.conf(5)
  Process: 5172 ExecStopPost=/usr/libexec/chrony-helper remove-daemon-state (code=exited, status=0/SUCCESS)
  Process: 5183 ExecStartPost=/usr/libexec/chrony-helper update-daemon (code=exited, status=0/SUCCESS)
  Process: 5176 ExecStart=/usr/sbin/chronyd $OPTIONS (code=exited, status=0/SUCCESS)
 Main PID: 5181 (chronyd)
    Tasks: 1 (limit: 11057)
   Memory: 888.0K
   CGroup: /system.slice/chronyd.service
           └─5181 /usr/sbin/chronyd

```


