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


* **systemctl enable**
-automaticky se služba zapne po rebootu


* **systemctl disable**
-služba se přestane zapínat automaticky


***
## PROCESY 

* **Proces je synonymem pro běžící program**  
* **mezi procesy/programy patří:**
* **ssh**
* **http**
* **firewall**

***

* **To znamená že když spustím službu "firewalld" tak se spustí proces/program firewall**
