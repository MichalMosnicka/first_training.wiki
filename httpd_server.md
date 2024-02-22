 # Instalace a konfigurace http serveru apache - httpd
 
### Instalace http  
 * **dnf install httpd**
 -nainstaluj balík httpd


### Start httpd služby
 * **systemctl status httpd**
 -zjisti aktuální stav služby
 
 * **systemctl start httpd**
 -zapni služby
 
 * **systemctl status httpd**
 -zjisti aktuální stav službyt
 
### Statická stránka index.html
 
 * **cd /var/www/html**
 -přesun do adresáře html
 
 * **ls**
 -list
 
 * **nano index.html**
 -vytvoř a zedituj index.html
 

 
## Cvičení - spuštění httpd serveru na portu 8080   
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        
**Pozor** na toto cvičení je potřeba mít vypnutý selinux

* **find /etc|grep httpd.conf**
-vyhledej v adresáři etc httpd.conf

```text
[root@vm3 ~]# find /etc|grep httpd.conf
/etc/httpd/conf.d
/etc/httpd/conf.d/README
/etc/httpd/conf.d/autoindex.conf
/etc/httpd/conf.d/userdir.conf
/etc/httpd/conf.d/welcome.conf
/etc/httpd/conf.modules.d
/etc/httpd/conf.modules.d/10-h2.conf
/etc/httpd/conf.modules.d/10-proxy_h2.conf
/etc/httpd/conf.modules.d/00-base.conf
/etc/httpd/conf.modules.d/00-dav.conf
/etc/httpd/conf.modules.d/00-lua.conf
/etc/httpd/conf.modules.d/00-mpm.conf
/etc/httpd/conf.modules.d/00-optional.conf
/etc/httpd/conf.modules.d/00-proxy.conf
/etc/httpd/conf.modules.d/00-systemd.conf
/etc/httpd/conf.modules.d/01-cgi.conf
/etc/httpd/conf.modules.d/README
/etc/httpd/conf
/etc/httpd/conf/httpd.conf
/etc/httpd/conf/magic
```

* **cd /etc/httpd/conf**
-přesun do adresáře conf

 * **ls**
-list

```text
[root@vm3 conf]# ls
httpd.conf  magic
```

* **nano httpd.conf**
-uprav httpd.conf

```text
# Listen: Allows you to bind Apache to specific IP addresses and/or
# ports, instead of the default. See also the <VirtualHost>
# directive.
#
# Change this to Listen on specific IP addresses as shown below to 
# prevent Apache from glomming onto all bound IP addresses.
#
#Listen 12.34.56.78:80
Listen 8080

```


* **systemctl status httpd.conf**
-zjisti aktuální stav službyt
 
* **firewall-cmd --add-port=8080/tcp**
-přidej na rirewall port 8080

* **firewall-cmd --add-port=8080/tcp --permanent** 
-přidej na rirewall port 8080 permanentně

* **firewall-cmd --list-all**
-vypiš seznam všeho přidaného nebo povoleného ve všech zónách

```text
[root@vm3 conf]# firewall-cmd --list-all
public (active)
  target: default
  icmp-block-inversion: no
  interfaces: enp1s0
  sources: 
  services: cockpit dhcpv6-client http https ssh zabbix-agent
  ports: 8080/tcp
  protocols: 
  forward: no
  masquerade: no
  forward-ports: 
  source-ports: 
  icmp-blocks: 
  rich rules: 
```


