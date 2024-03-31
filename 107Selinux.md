[Almalinux](../../TemplateVM/wiki/home)  
  
[Return to the list of wikis](./home)  
  
### Almalinux/Xwiki  
  
|[1- Network](./101Network)|[2- Java](./102Java)|[3- Tomcat](./103Tomcat)|[4- Mariadb](./104Mariadb)|[5- Xwiki](./105Xwiki)|  
|:---|:---|:---|:---|:---|  
|[6- Apache](./106Apache)|7- selinux|[8- GnomeShell](./108GnomeShell)|[9 Troubleshoots](./109Troubleshoots)| |  
  
  
# 7. Selinux.  
  
See  [TemplateVM-selinux](../../TemplateVM/wiki/04Selinux).  
  
## 7.1 Selinux Enforcing.  
Check that setroubleshoot is present.  
`rpm -qa| grep setroubleshoot`  
If not present, it will have to be installed.  
`dnf install setroubleshoot`  

Enable selinux enforcing.  
`setenforce 1`  

Stop services.  
`systemctl stop httpd`  
`systemctl stop mariadb`  
`systemctl stop tomcat`  

 ## 7.2 Troubleshooting alerts.  
  
Open a console as root.  
`journalctl -f`  
  
Open another console as root.  
  
#### 7.2.1 Start each service one by one and view what is displayed `journalctl -f`.  
The log shows selinux errors and offers solution(s).  
`systemctl start  <service>`  
`systemctl status <service>`  

Example:  
``` 
When you should report this as a bug.
   You can generate a local policy module to allow this access.
   Do
   allow this access for now by executing:
   # ausearch -c 'php-fpm' --raw | audit2allow -M my-phpfpm
   # semodule -X 300 -i my-phpfpm.pp
```  
You must do.  
```  
ausearch -c 'php-fpm' --raw | audit2allow -M my-phpfpm 
```  
The answer will be.   
``` 
******************** IMPORTANT ***********************
To make this policy package active, execute:

semodule -i my-phpfpm.pp
```  
Type the answer.  
`semodule -i my-phpfpm.pp`  

Restart the service as many times until you no longer have selinux alert messages.  
  
After fixing all selinux alerts.  
Check services.  
`systemctl start  mariadb`  
`systemctl status  mariadb`  
`systemctl start   httpd`  
`systemctl status  httpd`  
`systemctl start   tomcat`  
`systemctl status  tomcat`  

#### 7.2.2 Finally, you can permanently enable selinux enforcing.  
Switching to selinux "enforcing".   
`vi /etc/crontab`  
```  
# enable selinux enforcing  
#@reboot root setenforce 0  
```
restart your server.  
`reboot` ou `init 6`  
