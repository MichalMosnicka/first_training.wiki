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
 

