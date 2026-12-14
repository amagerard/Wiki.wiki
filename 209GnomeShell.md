[HOME](../../TemplateVM/wiki/home)  
  
[Return to the list of wikis](./home)  
  
### Redhat10/WikijsV3  
|[1- Network](./201Network)|[2- Nodejs](./202Nodejs)|[3- PostgreSQL](./203PostgreSQL)|[4- Wikijs](./204Wikijs)|[5- Nginx](./205Nginx)|  
|:---|:---|:---|:---|:---|  
|[6- Selinux](./206Selinux)|[7- UpdateWikijs](./207UpdateWikijs)|[8- Backup](./208Backup)|9- GnomeShell|[10 Troubleshoots](./210Troubleshoots)|  
# 9. Uninstall Gnome-Shell.  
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
