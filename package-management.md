# Správa balíků

## Red Hat

RedHat pro instlalaci aplikací používá rpm balíky. S balíky se pracuje pomocí příkazu rpm
nebo nastavby yum(dnf)

### rpm 
* rpm neřeší závistlosti balíčků
* pro instalaci musím zadat cestu k rpm balíčku


rpm -qa
  118  rpm -qa|wc -l
  119  rpm -qa httpd
  120  rpm -qi httpd
  121  rpm -ql httpd
[root@vm1 ~]# rpm -qf /etc/httpd/conf/httpd.conf 
httpd-2.4.37-62.module+el8.9.0+1436+2b7d5021.x86_64


### DNF a YUM
* dnf je náhrada za starší utilitu yum
* dnf instaluje z nakonfigurovaných repositářů.
* dnf řeší závislosti - v případě ze balíček pro svůj běh potřebuje další balíček, tak ho automaticky doinstaluje

 
 
 * **dnf je nástroj pro správu balíků**
 
 
 
 * **dnf search http**
 -vyhledej balíky obsahující http
 
 * **dnf install httpd**
 -nainstaluj balík httpd
 
***
 
## Debian 
Debian pro instlalaci aplikací používá apt
 
* **apt install název balíčku**
-nainstaluje daný balíček

* **apt upgrade název balíčku**
-vylepší daný balíček

* **apt remove název balíčku**
-odstraní daný balíček

* **apt search název balíčku**
-vyhledá daný balíček

* **apt list --installed**
-vytvoří seznam instalovaných balíčků

* **apt list --upgradeable**
-vytvoří seznam možně vylepšitelných balíčků 

