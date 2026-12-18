[HOME](../../TemplateVM/wiki/home)  
  
[Return to the list of wikis](./home)  
  
### RedHat10/Xwiki  
| |  |  |  |  |  
|:---|:---|:---|:---|:---|   
|[1- Network](./101Network)|[2- Java](./102Java)|[3- Tomcat](./103Tomcat)|[4- Mariadb](./04Mariadb)|[5- Xwiki](./105Xwiki)|  
|[6- Nginx](./106Nginx)|[7- selinux](./107selinux)|8- GnomeShell|[9 Troubleshoots](./109Troubleshoots)| |  
  
  
# 8. Uninstall Gnome-Shell.  
Instead of uninstalling Gnome Shell you can only stop the GUI from launching.  
`systemctl set-default multi-user.target`  
  
Disable web console.  
`systemctl stop cockpit`  
`systemctl disable --now  cockpit.socket`  
`dnf remove  cockpit  cockpit-system cockpit-ws cockpit-storaged cockpit-podman `  
  
  
If you want to remove Gnome Shell.  
 `dnf groupremove  'Server with GUI'`  
  
Before rebooting, check if the Minimal Install  and Server  groups are installed.  
  
`dnf group list --installed`  
If the groups are not installed, you must reinstall them.  
`dnf groupinstall  "Minimal Install"`  
`dnf groupinstall "Server"`  
  
Remove firewalld if you use ufw.  
`dnf remove firewalld`  
  
