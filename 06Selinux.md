[Almalinux](../../TemplateVM/wiki/home)  
  
[Return to the list of wikis](./00Wiki)  
  
### Almalinux/Wikijs  
|[1- Network](./01Network)|[2- NodejsRedis](./02NodejsRedis)|[3- Mariadb](./03Mariadb)|[4- Wikijs](./04Wikijs)|[5- Apache](./05Apache)|  
|:---|:---|:---|:---|:---|  
|6- Selinux|[7- UpdateWikijs](./07UpdateWikijs)|[8- Backup](./08Backup)|[9- GnomeShell](./09GnomeShell)|[10 Troubleshoots](./10Troubleshoots)|  
  
# 6. Selinux.  
  
See [Template-selinux](../../TemplateVM/wiki/04Selinux). Chapitre 4.2.  
## 6.1 Selinux Enforcing.  
`vi /etc/crontab`  
```  
#@reboot root setenforce 0  
```  
Stop services on startup.  
`systemctl disable httpd`  
`systemctl disable mariadb`  
`systemctl disable redis`  
`systemctl disable wikijs`  
  
Check that setroubleshoot is present.  
`rpm -qa| grep setroubleshoot`  
If not present, it will have to be installed.  
`dnf install setroubleshoot`  
  
Restart the machine.  
`reboot` or `init 6`  
  
## 6.2 Troubleshooting alerts.  
  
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
`systemctl enable --now redis`  
`systemctl status redis`  
`systemctl enable --now  wikijs`  
`systemctl status wikijs`  
  
Finally, restart the server.  
`reboot` ou `init 6`  
