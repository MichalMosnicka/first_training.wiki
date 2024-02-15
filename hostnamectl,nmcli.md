
  **hostnamectl**
  -ukaž statické jméno uživatele
  
  ```text
  
  Static hostname: localhost.localdomain
  
  ```
  
  **hostnamectl set-hostname vm1.localdomain**
  -změň statické jméno na vm1.localdomain
  
  **hostnamectl** 
  -ukaž statické jméno uživatele
  
  ```text
  
  Static hostname: vm1.localdomain
  
  ```
  
  ***
  
    
  **nmcli**
  -nástroj pro ovládání NetworkManageru
  
  **nmcli con show**
  -zobraz podrobnosti připojení 
 
  **nmcli con show enp1s0**
  -zobraz podrobnosti připojení uživatele enp1s0
  
  **nmcli con mod enp1s0 ipv4.method static ipv4.address 192.168.122.101/24**
  -přepiš ipv4.method na statickou a ipv4.address na 192.168.122.101/24
  
  **nmcli con show enp1s0**
  -zobraz podrobnosti připojení uživatele enp1s0
  
  **nmcli con mod enp1s0 ipv4.gateway 192.168.122.1 ipv4.dns 192.168.122.1**
  -přepiš ipv4.gateway na 192.168.122.1 a ipv4.dns na 192.168.122.1
  
  **nmcli con show enp1s0**
  -zobraz podrobnosti připojení uživatele enp1s0
  
  reboot
  -restart



