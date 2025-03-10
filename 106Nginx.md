[Almalinux](../../TemplateVM/wiki/home)  
  
[Return to the list of wikis](./home)  
  
### Almalinux/Xwiki  
  
|[1- Network](./101Network)|[2- Java](./102Java)|[3- Tomcat](./103Tomcat)|[4- Mariadb](./104Mariadb)|[5- Xwiki](./105Xwiki)|  
|:---|:---|:---|:---|:---|  
|6- Apache|[7- selinux](./107selinux)|[8- GnomeShell](./108GnomeShell)|[9 Troubleshoots](./109Troubleshoots)| |  
  
# 6. Apache.  
  
Access to xwiki with Apache from outside in secure mode.  
`dnf install httpd`  
`dnf install httpd mod_ssl`  
  
Custom configuration of httpd.  
Site configuration file.  
`mkdir /etc/httpd/sites-available`  
Sites folder seen by Apache.  
`mkdir /etc/httpd/sites-enable`  
  
Moving the default ssl.conf file.  
Moving ssl.conf with each Apache update.  
`mv /etc/httpd/conf.d/ssl.conf /etc/httpd/sites-available/ssl.conf_ori`  
  
You need to create an RSA self-signed certificate.  
```  
/etc/ssl/certs/xwiki.crt  
/etc/ssl/private/xwiki.key  
/etc/ssl/certs/CA.crt  
```  
Follow the  [Certificates](../../TemplateVM/wiki/06Certificates)  procedure Chapter 6.3.1.  
  
```  
openssl genrsa  -out /etc/ssl/private/xwiki.key 4096  
openssl req -new  -days 365 -key /etc/ssl/private/xwiki.key -out /etc/ssl/certs/xwiki.csr  
openssl ca -config /etc/ssl/openssl.cnf -out /etc/ssl/certs/xwiki.crt -in /etc/ssl/certs/xwiki.csr  
rm /etc/ssl/certs/xwiki.csr  
chmod 400 /etc/ssl/certs/xwiki.crt  
chmod 400 /etc/ssl/private/xwiki.key  
```  
  
Configuring httpd.conf.  
`vi /etc/httpd/conf/httpd.conf`  
Add after  "Listen 80".  
Add line:  
```  
listen 443  
```  
Add to end of file httpd.conf.  
`Include /etc/httpd/sites-enable`  
  
Add tomcat.conf.  
This procedure is based on this example.  
IP xwiki:&nbsp;&nbsp;&nbsp;&nbsp; `192.168.60.44/24`  
Name Server:  
`xwiki.ol26modk.com`  
  
`vi /etc/httpd/sites-available/tomcat.conf`  
```  
#  virtualhost listening on port 80  
    <VirtualHost *:80>  
        ## Name of the server to which the vhost should respond  
        ServerName xwiki.ol26modk.com  
        ## redirect to  https  
        redirect permanent  /  https://xwiki.ol26modk.com/  
    </VirtualHost>  
  
    <VirtualHost *:443>  
        ## Name of the server to which the vhost should respond  
        ServerName xwiki.ol26modk.com  
        ##  webmaster mail  
        ServerAdmin support@ol26modk.com  
        ##site file root.  
        DocumentRoot /opt/tomcat/  
  
        DirectoryIndex index.php index.htm index.html  
  
        # log files for apache.  
        CustomLog "/var/log/httpd/xwiki-access_log" combined  
        ErrorLog  "/var/log/httpd/xwiki-error_log"  
  
        # strongest security.  
        SSLProtocol all -SSLv2 -SSLv3  
        SSLCipherSuite HIGH:MEDIUM:!aNULL:!MD5:!SEED:!IDEA:!RC4  
        SSLHonorCipherOrder on  
  
        # folders where your certificates are located  
        # /etc/ssl links to /etc/pki/tls/  
        SSLCertificateFile   /etc/ssl/certs/xwiki.crt  
        SSLCertificateKeyFile  /etc/ssl/private/xwiki.key  
        #SSLCertificateChainFile  
        SSLCACertificateFile     /etc/ssl/certs/CA.crt  
  
         ## url redirect to 8080.  
         ProxyRequests off  
         ProxyPass / http://127.0.0.1:8080/  
         ProxyPassReverse / http://127.0.0.1:8080/  
  
        </VirtualHost>  
  
```  
  
Create the link of the tomcat.conf file in the sites-enable folder.  
`ln -s /etc/httpd/sites-available/tomcat.conf /etc/httpd/sites-enable/tomcat.conf`  
  
Check WWW rules on the firewall.  
```  
ufw deny 8080 /tcp  
ufw allow "WWW Full"  
ufw allow OUT "WWW Full"  
ufw reload  
```  
`ufw status verbose`  
```  
To                         Action      From  
     --                         ------      ----  
[ 1] Anywhere                   ALLOW IN    192.168.20.0/29 22           
[ 2] WWW Full                   ALLOW IN    Anywhere                     
[ 3] 123                        ALLOW OUT   Anywhere                   (out)  
[ 4] SMTP                       ALLOW OUT   Anywhere                   (out)  
[ 5] 587/tcp                    ALLOW OUT   Anywhere                   (out)  
[ 6] DNS                        ALLOW OUT   Anywhere                   (out)  
[ 7] 8080/tcp                   DENY IN     Anywhere                    
  
```  
  
`netstat -pltn`  
```  
tcp        0      0 0.0.0.0:8080            0.0.0.0:*               LISTEN      10481/java  
tcp        0      0 127.0.0.1:8005          0.0.0.0:*               LISTEN      10481/java  
tcp        0      0 0.0.0.0:3306            0.0.0.0:*               LISTEN      8279/mariadbd  
tcp        0      0 0.0.0.0:443             0.0.0.0:*               LISTEN      10249/httpd  
tcp        0      0 127.0.0.1:631           0.0.0.0:*               LISTEN      942/cupsd  
tcp        0      0 0.0.0.0:80              0.0.0.0:*               LISTEN      10249/httpd  
tcp        0      0 0.0.0.0:22              0.0.0.0:*               LISTEN      943/sshd: /usr/sbin  
  
```  
`systemctl enable --now httpd`  
  
  
Open a session `http://xwiki.ol26modk.com/xwiki` from a remote machine.  
You will no longer be able to log in remotely `http://xwiki.ol26modk.com:8080`  
