 # SElinux
 
 
* **sestatus**
 -stav SElinuxu
 
 ```text
 
 [root@vm1 ~]# sestatus
SELinux status:                 enable
 ```

 
* **nano /etc/sysconfig/selinux**
-vypnutí funkce SElinux

```text
# This file controls the state of SELinux on the system.
# SELINUX= can take one of these three values:
#     enforcing - SELinux security policy is enforced.
#     permissive - SELinux prints warnings instead of enforcing.
#     disabled - No SELinux policy is loaded.
SELINUX=disabled
# SELINUXTYPE= can take one of these three values:
#     targeted - Targeted processes are protected,
#     minimum - Modification of targeted policy. Only selected processes are protected. 
#     mls - Multi Level Security protection.
SELINUXTYPE=targeted
```

* **reboot**
-restart

 * **sestatus**
 -stav SElinuxu
 
 ```text
 
 [root@vm1 ~]# sestatus
SELinux status:                 disabled
 
 ```
 
* **setenforce 0**
 -dočasné vypnutí SElinuxu
 
```text
[root@vm4 ~]# setenforce 0 
[root@vm4 ~]# getenforce 
Permissive
```

* **setenforce 1**
 -dočasné zapnutí SElinuxu
 
```text
[root@vm4 ~]# setenforce 1
[root@vm4 ~]# getenforce 
Enforcing
```
 
 ***
 
 # hostnamectl
 
 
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
  
  # nmcli
    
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
  
  reboot
  -restart



