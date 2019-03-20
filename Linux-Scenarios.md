1. Unable to ping the backup gateway....tried ifconfig...up down of nics..looked at network scripts...did tcp dump on them....saw adjoining server and came to know that it was in wrong vlan
2. DNS not configured...unable to see server subnet and gateway...tried reverse lookup.....went through the network cheatsheet and sorted by vlan to see the network id....found netmask and then sonverted it to subnet
3. Backup was not pinging and then checked the network script and changed the prefix(shortform of subnet mask and then it worked)
4. Backup not pinging and then tried TCP dump...still no output...thus there was problem with cabling.
5. Unable to kickstart from the waystation...tried pinging the waystation
6. Backup server was not able to ping a particular server...tried traceroute
7. Using commands like chshell instead on doing vi into the password file. This is because if comeone is doing chshell and there is vi on the file then a race condition takes place
   Due to which after vi is done, the the file is over written with only vi changes. Consider if chshell is ran in between vi session, the end result will only be a file with vi changes. Therefore, using only chell is a productive
   measure.
8. Mount command was removed once by using /dev/null on it. Directories had to be mounted without re installing. We used  edited the mtab and then sent it a signal for mounting files.
9.file transfefr scenario.. they were transferring whole file across boxes. I split the file using split and zipped it and transferred using scp. they were previously using FTP
10. One RHEL box with a certain application was rebooting every 2 days. There was no entry of it in /var/log/messages. I noted the approximate time when it is doing it. Stayed near console at that time and saw a watchdog prompt. 
Started searching for that prompt and then came to know that it was going in kernel panic mode because amd cpu was being used and that application supported intel one. 
11. RHEL 7 cluster missing vgs
did a vgchange -a y vgname on it and vg was reactivated
But again after boot up it used to go missing
so we put a script in init.d therefore the vgchange command ran on startup.
This was a temporary fix. However i found out that changing a value in lvm.conf 
solved the problem.

The /etc/hosts file has entries which causes server to look itself over there instead of going to the DNS