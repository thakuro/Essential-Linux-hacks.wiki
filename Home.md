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

####16. Activate scsi device by echo	
	for BUS in /sys/class/scsi_host/host*/scan
do
   echo "- - -" >  ${BUS}
done




17.How to get parent pid of a process
ps -o ppid=
pstree

The pstree relation is: pstree -s -p 2072:

init(1)───pulseaudio(2061)───gconf-helper(2072)


#### 18.find out the location of where a process was executed



So you got the process id, you can then look around the /proc/ virtual file system. Everything is there. For e.g.

    /proc/23124/cwd - the current directory of process 23124
    /proc/23124/cmdline - the full command line of the process.

#### 19.Determine which is the parent process of this defunct process and kill it. To know this run the command:
ps -ef | grep defunct


##### 20. A zombie is already dead, so you cannot kill it. To clean up a zombie, it must be waited on by its parent, so killing the parent should work to eliminate the zombie. (After the parent dies, the zombie will be inherited by pid 1, which will wait on it and clear its entry in the process table.) If your daemon is spawning children that become zombies, you have a bug. Your daemon should notice when its children die and wait on them to determine their exit status.

An example of how you might send a signal to every process that is the parent of a zombie (note that this is extremely crude and might kill processes that you do not intend. I do not recommend using this sort of sledge hammer):

kill $(ps -A -ostat,ppid | awk '/[zZ]/ && !a[$2]++ {print $2}')

###  21.Why kernel killed my process


If the user or sysadmin did not kill the program the kernel may have. The kernel would only kill a process under exceptional circumstances such as extreme resource starvation (think mem+swap exhaustion).


### 22.How to count all the lines of code in a directory recursively?

find . -name '*.php' | xargs wc -l

####  23.How do I find all files containing specific text on Linux?

grep -rnw '/path/to/somewhere/' -e 'pattern'


###  24.How do I change permissions for a folder and all of its subfolders and files in one step in Linux?



The other answers are correct, in that chmod -R 755 will set these permissions to all files and subfolders in the tree. But why on earth would you want to? It might make sense for the directories, but why set the execute bit on all the files?

I suspect what you really want to do is set the directories to 755 and either leave the files alone or set them to 644. For this, you can use the find command. For example:

To change all the directories to 755 (drwxr-xr-x):

find /opt/lampp/htdocs -type d -exec chmod 755 {} \;

To change all the files to 644 (-rw-r--r--):

find /opt/lampp/htdocs -type f -exec chmod 644 {} \;



#### 25.How to find a zombie process
a@SERVER:~$ ps aux | grep 'Z'

### 26.How to extend a filesystem
lvextend

### 27. View Kernel parameteres
ipcs -l or sysctl -a

### 28. Set kernel parameters
# echo 0 > /proc/sys/net/ipv4/ip_forward
# sysctl -w net.ipv4.ip_forward=0

then sysctl -p for applying changes.

### 29. Binary reverse engineering
go for strace for tracing system calls, ltrace to findout library calls
strings,objdump and radare2 also useful to findout keygens and stuff in a binary.


