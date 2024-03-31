[Almalinux](../../TemplateVM/wiki/home)  
  
[Return to the list of wikis](./home)  
  
### Almalinux/Wikijs  
|[1- Network](./01Network)|[2- NodejsRedis](./02NodejsRedis)|[3- Mariadb](./03Mariadb)|[4- Wikijs](./04Wikijs)|[5- Apache](./05Apache)|  
|:---|:---|:---|:---|:---|  
|6- Selinux|[7- UpdateWikijs](./07UpdateWikijs)|[8- Backup](./08Backup)|[9- GnomeShell](./09GnomeShell)|[10 Troubleshoots](./10Troubleshoots)|  
  
# 6. Selinux.  
  
See  [TemplateVM-selinux](../../TemplateVM/wiki/04Selinux).  
  
## 6.1 Selinux Enforcing.  
Check that setroubleshoot is present.  
`rpm -qa| grep setroubleshoot`  
If not present, it will have to be installed.  
`dnf install setroubleshoot`  

Enable selinux enforcing.  
`setenforce 1`  

Stop services.  
`systemctl stop httpd`  
`systemctl stop mariadb`  
`systemctl stop redis`  
`systemctl stop wikijs`  

 ## 6.2 Troubleshooting alerts.  
  
Open a console as root.  
`journalctl -f`  
  
Open another console as root.  
  
#### 6.2.1 Start each service one by one and view what is displayed `journalctl -f`.  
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
  
`systemctlstart mariadb`  
`systemctl status mariadb`  
`systemctlstart  httpd`  
`systemctl status httpd`  
`systemctlstart redis`  
`systemctl status redis`  
`systemctlstart  wikijs`  
`systemctl status wikijs`  

#### 6.2.2 Finally, you can permanently enable selinux enforcing.  
Switching to selinux "enforcing".   
`vi /etc/crontab`  
```  
# enable selinux enforcing  
#@reboot root setenforce 0  
```
restart your server.  
`reboot` ou `init 6`  
