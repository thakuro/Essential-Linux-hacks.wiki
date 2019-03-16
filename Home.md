Welcome to the Essential-Linux-hacks wiki!

1. If not pinging to the gateway then try to change the prefix
/etc/sysconfig/network-scripts/ifcfg-eth1

Change the prefix value with respect to the ip calculator (ull have to enter the address and the netmask)
Prefix is the net mask
With this you will be able to ping the gateway

Link:-  http://jodies.de/ipcalc?host=15.100.185.200&mask1=255.255.248.0&mask2=


2. Unlock the account ###
pam_tally2 --user thakurce --reset (Cent OS uses the pam authentication##
***This works well in cent os

3. Undo the mkfs ##
You can use data duplicator
dd if=/dev/zero of=/dev/sdb

(of= destination)

4. Add user with vipw###

5. Add path to .profile (to make it global. bashrc is for individual user)
export PATH=$PATH:/opt/wwtools/bin:/usr/local/bin:/opt/pb/bin
vi /etc/profile
pathmunge /opt/pb/bin after 

6.to configure backup link
ip link show (to show the links)
cat /proc/net/bonding/bond0 (see the slaves and rule them out)
do tcpdump on remaining nics
configure the remaining nics with the backup interface ip


7. Troubleshooting networking commands by ABD
ip route
service iptables status
traceroute p
route -netmv route-eth1 backup.route-eth1 ##refer g97151g ,g49571g


8. Edit fstab in readonly mode
mount -o remount,rw / 

9. Clear command line history                                  
export HISTCONTROL=ignorespace
<space> command
you can also delete by 
history -d <number>

10. To reactivate the vg
vgchange -ay vgname (in lvm.conf)

11. Forgot root password
u can go in LILO or GRUB and 
linux init=/bin/bash

with this rather than going with /sbin/init then /etc/rc.d/ 
you are asking for a shell (no passwords, file system checks)

at this moment the file system is mounted read only
mount -o remount,rw/

mounts the root file system to be remounted read-write

now set the pasword

now remount it as
mount -o remount,ro/


12. Change process priority by renice command

 ps axl | grep nice-test 
 renice 16 -p 13245
 
 
13. Rules of mounting and unmounting
When a filesystem is mounted, the user should own it and when it is unmounted, the owner should own it.

14. fstab with netdev (esssential for RHEL7)

/dev/vg01/lvol02 /opt/ais/                xfs defaults,_netdev 0 0
/dev/vg01/lvol01 /opt/ais/install         xfs defaults,_netdev 0 0
/dev/vg02/lvol01 /opt/ais/logs/httpd/alm  xfs defaults,_netdev 0 0
/dev/vg03/lvol01 /opt/ais/app/httpd/alm   xfs defaults,_netdev 0 0
/dev/vg04/lvol01 /opt/ais/logs/tomcat/alm xfs defaults,_netdev 0 0
/dev/vg05/lvol01 /opt/ais/app/tomcat/alm  xfs defaults,_netdev 0 0


15. If you get a error rebooting your server like this
    # reboot
    bash: /sbin/reboot: Input/output error
    # shutdown -r now
    bash: /sbin/shutdown: Input/output error

    then this is the solution

    echo 1 > /proc/sys/kernel/sysrq
    echo b > /proc/sysrq-trigger

    or 
    echo "kernel.sysrq = 1" >> /etc/sysctl.conf