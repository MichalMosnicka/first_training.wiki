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


### chronyd
-chrony deamon



