 ### FIREWALL

### firewalld
Služba firewalld reprezentuje firewall na RedHat systémech. 

systemctl status firewalld
```text
zde vypis statusu
```


### firewall-cmd
CLI utilita pro nastavováni pravidel. Pravidla se nastavují ve dvou režimech - do běžícího firewallu a do konfiguračního souboru (option --pemanent)
 
 * **firewall-cmd --state**
 -zjisti zda je firewall aktivní
 
 * **firewall-cmd --list-all**
 -vypiš seznam všeho přidaného nebo povoleného ve všech zónách
 
 * **firewall-cmd --add-service http --permanent**
 -Přidejte nový port http do trvalé služby
 
 * **firewall-cmd --add-service https --permanent**
 -Přidejte nový port https do trvalé služby
 
 * **firewall-cmd --add-service http**
 -Přidejte nový port http 
 
 * **firewall-cmd --add-service https**
 -Přidejte nový port https
 
 * **firewall-cmd --list-all**
 -vypiš seznam všeho přidaného nebo povoleného ve všech zónách
 
 ***
 
 
<img src="images/ZONY.png" width="400">
 
 
 ***
