[Almalinux](../../TemplateVM/wiki/home)  
  
[Return to the list of wikis](./home)  
  
### Almalinux/Xwiki  
  
|[1- Network](./101Network)|[2- Java](./102Java)|[3- Tomcat](./103Tomcat)|[4- Mariadb](./104Mariadb)|[5- Xwiki](./105Xwiki)|  
|:---|:---|:---|:---|:---|  
|[6- Apache](./106Apache)|7- selinux|[8- GnomeShell](./108GnomeShell)|[9 Troubleshoots](./109Troubleshoots)| |  
  
  
# 7. Selinux.  
  
See [Template-selinux](../../TemplateVM/wiki/04Selinux). Chapitre 4.2.  
## 7.1 Selinux Enforcing.  
`vi /etc/crontab`  
```  
#@reboot root setenforce 0  
```  
Stop services on startup.  
`systemctl disable httpd`  
`systemctl disable mariadb`  
`systemctl disable tomcat`  
  
  
Check that setroubleshoot is present.  
`rpm -qa| grep setroubleshoot`  
If not present, it will have to be installed.  
`dnf install setroubleshoot`  
  
Restart the machine.  
`reboot` or `init 6`  
  
## 7.2 Troubleshooting alerts.  
  
Open a console as root.  
`journalctl -f`  
  
Open another console as root.  
  
1-Start each service one by one and view what is displayed `journalctl -f`.  
The log shows selinux errors and offers solution(s).  
`systemctl enable --now <service>`  
`systemctl status <service>`  
Restart the service as many times until you no longer have selinux alert messages.  
  
2- Go to the wikijs web interface to open a session.  
View the log which will show selinux errors and offer you a solution.  
  
  
After fixing all selinux alerts.  
Check services.  
  
`systemctl enable --now mariadb`  
`systemctl status mariadb`  
`systemctl enable --now  httpd`  
`systemctl status httpd`  
`systemctl enable --now tomcat`  
`systemctl status tomcat`  
`  
  
Finally, restart the server.  
`reboot` ou `init 6`  
