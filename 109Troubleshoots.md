[Almalinux](../../TemplateVM/wiki/home)  
  
[Return to the list of wikis](./00Wiki)  
  
### Almalinux/Xwiki  
  
|[1- Network](./101Network)|[2- Java](./102Java)|[3- Tomcat](./103Tomcat)|[4- Mariadb](./104Mariadb)|[5- Xwiki](./105Xwiki)|  
|:---|:---|:---|:---|:---|   
|[6- Apache](./106Apache)|[7- selinux](./107selinux)|[8- GnomeShell](./108GnomeShell)|9 Troubleshoots| |  
  
# 9. TroubleShoots.  
### 9.1 Tuesday February 25, 2025 
#### 9.1.1 Updated Almalinux 9.5 
Xwiki supports Java 21 version.  
`dnf remove  java-latest-openjdk-headless`   
`dnf install java-21-openjdk-headless`  
`systemctl restart tomcat`  
 
#### 9.1.2 Update of httpd install ssl.conf.  
`rm /etc/httpd/conf.d/ssl.conf`  
`systemctl restart httpd`  


