 * **PV**  
 Physical Volumes  
 fyzické disky  
 
 * **VG**  
 Volume Groups  
 vsazky disků  
 
 * **LV**  
 Logical Volumes  
 logické disky  
 
 
 
 
 
 
 
 
 * **pvs**
 -ukaž fyzické disky
 
 * **fdisk -l /dev/vda**
 -
 
 * **fdisk -l /dev/vdb**
 -
 
 * **vgs**
 -ukaž svazky disků
 
 * **lvs**
 -ukaž logické disky
 
 * **df -lh**
 -
 
 * **pvcreate /dev/vdb**
 -
 
  * **pvs**
 -ukaž fyzické disky
 
 * **vgs**
 -ukaž svazky disků
 
 * **vgextend rl /dev/vdb**
 -
 
 * **vgs**
 -ukaž svazky disků
 
  * **df -lh**
 -
 
 * **lvextend =L +2G -r /dev/mapper/rl-root
 -
 
 * **df -lh**
 -
 
