[HOME](../../TemplateVM/wiki/home)  
  
[Return to the list of wikis](./home)  
  
### RedHat10/Xwiki  
  
|[1- Network](./101Network)|[2- Java](./102Java)|[3- Tomcat](./103Tomcat)|[4- Mariadb](./04Mariadb)|[5- Xwiki](./105Xwiki)|  
|:---|:---|:---|:---|:---|  
|[6- Nginx](./106Nginx)|[7- selinux](./107selinux)|8- GnomeShell|[9 Troubleshoots](./109Troubleshoots)| |  
  
  
# 8. Gnome-Shell.  
If you have set up the Gnome PowerShell graphics interface.  
See  [TemplateVM-GnomeShell](../../TemplateVM/wiki/109GnomeShell).  
  
Uninstalling GnomeShell.  
Restart without the graphical interface.  
`systemctl set-default multi-user.target`  
`reboot`  
  
 Before removing GnomeShell  you must install.  
`dnf groupinstall  'Minimal Install'`  
`dnf groupinstall  'Server'`  
  
Disable web console.  
`systemctl stop cockpit`  
`systemctl disable --now  cockpit.socket`  
`dnf remove  cockpit  cockpit-system cockpit-ws cockpit-storaged cockpit-podman `  
  
Remove GnomeShell.  
`dnf groupremove  "Server with GUI"`  
  
Remove firewalld.  
`dnf remove firewalld`  
  
