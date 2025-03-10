[HOME](../../TemplateVM/wiki/home)  
  
[Return to the list of wikis](./home)  
  
### RedHat/Xwiki  
  
|[1- Network](./101Network)|[2- Java](./102Java)|[3- Tomcat](./103Tomcat)|[4- Mariadb](./04Mariadb)|[5- Xwiki](./105Xwiki)|  
|:---|:---|:---|:---|:---|  
|[6- Nginx](./106Nginx)|[7- selinux](./107selinux)|8- GnomeShell|[9 Troubleshoots](./109Troubleshoots)| |  
  
[HOME](../../TemplateVM/wiki/home)  
### RedHat/SambaAd  
  
|[01- Synoptic](./301ADserver)|[02- Samba-AD](./302SambaAD)|[03- PdnsRecursor](./304PdnsRecursor)| [04- Settings](./304Settings)|  
|:---|:---|:---|:---|  
|[05- Maintenance](./305Maintenance)|[06- Selinux](./306Selinux)|07- GnomeShell | |  
|[FreeRadius](./01FreeRadius)|[DaloRadius](./101DaloRadius)|[OpenLdap](./201OpenLdap)|  |  
  
  
  
# 8. Gnome-Shell.  
If you have set up the Gnome PowerShell graphics interface.  
See  [TemplateVM-GnomeShell](../../TemplateVM/wiki/10GnomeShell).  
  
Uninstalling GnomeShell.  
Restart without the graphical interface.  
`systemctl set-default multi-user.target`  
`reboot`  
  
 Before removing GnomeShell  you must install.  
`dnf groupinstall  'Minimal Install'`  
`dnf groupinstall  'Server'`  
  
Remove GnomeShell.  
`dnf groupremove  "Server with GUI"`  
  
Remove Firewalld.  
`dnf remove firewalld`  
  
Reinstall the missing packages.  
`dnf install setroubleshoot wget open-vm-tools`  
