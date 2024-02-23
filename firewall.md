 ### FIREWALL

### firewalld
Služba firewalld reprezentuje firewall na RedHat systémech. 

### firewall-cmd
CLI utilita pro nastavováni pravidel. Pravidla se nastavují ve dvou režimech - do běžícího firewallu a do konfiguračního souboru (option --pemanent)
 
* **firewall-cmd --state**
 -zjisti zda je firewall aktivní
 
* **firewall-cmd --list-all**
 -vypiš seznam všeho přidaného nebo povoleného ve všech zónách
 
* **firewall-cmd --add-service https --permanent**
 -Přidejte nový port https do trvalé služby

* **firewall-cmd --add-service https**
 -Přidejte nový port https
 
* **firewall-cmd --new-zone=nas_black_list2 --permanent**
-vytvoř novou zónu nas_black_list

* **irewall-cmd --zone=nas_black_list2 --add-source=192.168.122.104  --permanent**
-vytvoř nový zdroj 192.168.122.104

* **firewall-cmd --set-target=DROP --zone=nas_black_list2 --permanent**
-nastav cíl příjmu na DROP 

* **firewall-cmd --set-target=REJECT --zone=nas_black_list2 --permanent**
-nastav cíl příjmu na REJECT 

* rozdíl mezi DROP a REJECT je ten že, DROP příjem vyhodí zatímco REJECT příjem vyhodí ale pošle spět o tom že infotmaci vyhodil

 ***
 
 
[<img src="images/ZONY.png" width="400">] (https://raw.githubusercontent.com/wiki/MichalMosnicka/first_training/images/ZONY.png)
 
 
 ***
