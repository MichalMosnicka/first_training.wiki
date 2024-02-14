 dnf search http///vyhledej balíčky obsahující hhtp
 
 24  dnf install httpd///nainstaluj balíček httpd
 
   25  ps -ef|grep http
   
   28  systemctl status httpd
   
   29  systemctl start httpd
   
   30  systemctl status httpd
   
   35  firewall-cmd --state
   
   36  firewall-cmd --list-all
   
   38  firewall-cmd --add-service http
   
   39  firewall-cmd --list-all
   
   40  firewall-cmd --add-service http --pernament
   
   41  firewall-cmd --add-service http --permanent
   
   42  firewall-cmd --add-service https --permanent
   
   43  firewall-cmd --add-service https
   
   44  firewall-cmd --list-all
   
   45  cd /var/www/html
   
   46  ls
   
   47  touch index.html
   
   48  nano index.html 

