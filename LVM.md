 * **PV**  
 Physical Volumes  
 fyzické disky  
 
 * **VG**  
 Volume Groups  
 vsazky disků  
 
 * **LV**  
 Logical Volumes  
 logické disky  
 
 ***
 
 ![Grafické znázornění LVM](images/LVM.png)
 <img src="images/LVM.png" width="50" height="100">
 
 ***
 
 * **pvs**
 -ukaž fyzické disky
 
 * **fdisk -l /dev/vda**
 -vypiš partitiošny v adresáři vda
 
 * **vgs**
 -ukaž svazky disků
 
 * **lvs**
 -ukaž logické disky
 
 * **df -lh**
 -využití lokálního filesystemu v čitelných jednotkách
 
 * **pvcreate /dev/vdb**
 -vytvoř fyzický disk v adresáři vdb
 
  * **pvs**
 -ukaž fyzické disky
 
 * **vgs**
 -ukaž svazky disků
 
 * **vgextend rl /dev/vdb**
 -
 
 * **vgs**
 -ukaž svazky disků
 
  * **df -lh**
 -využití lokálního filesystemu v čitelných jednotkách
 
 * **lvextend =L +2G -r /dev/mapper/rl-root**
 -rosšiř logický disk o 2G
 
 * **df -lh**
  -využití lokálního filesystemu v čitelných jednotkách
 
