  
  
[Almalinux](../../TemplateVM/wiki/home)  
### Almalinux/Wikijs  
|[1- Network](./01Network)|[2- NodejsRedis](./02NodejsRedis)|[3- MariaDB](./03MariaDB)|[4- Wikijs](./04Wikijs)|5- Apache|  
|:---|:---|:---|:---|:---|  
|[6- Selinux](./06Selinux)|[7- UpdateWikijs](./07UpdateWikijs)|[8- Backup](./08Backup)|[9- GnomeShell](./09GnomeShell)|[10- Troubleshoots](./10Troubleshoots)|     
# 5. Apache(s)  
  
## 5.1 Installation.  
`dnf install httpd`  
`dnf install httpd mod_ssl`  
## 5.2 Certificates.  
You need to create an RSA self-signed certificate.  
  
/etc/ssl/certs/wikijs.crt (to be created).  
/etc/ssl/certs/CA.crt  (already exists).  
/etc/ssl/private/wikijs.key (to be created).  
Repeat the [TemplateVM/certificate chapter 6.3.1](../../TemplateVM/wiki/06Certificates) procedure to create wikijs.key and wikijs.crt.  
```  
openssl genrsa  -out /etc/ssl/private/wikijs.key 4096  
openssl req -new  -days 365 -key /etc/ssl/private/wikijs.key -out /etc/ssl/certs/wikijs.csr  
openssl ca -config /etc/ssl/openssl.cnf -out /etc/ssl/certs/wikijs.crt -in /etc/ssl/certs/wikijs.csr  
rm /etc/ssl/certs/wikijs.csr
chmod 400 /etc/ssl/certs/wikijs.crt
chmod 400 /etc/ssl/private/wikijs.key
```    
## 5.3 Custom configuration.  
- Site configuration folder.  
`mkdir /etc/httpd/sites-available`  
- Folder of sites taken into account by apache.  
`mkdir /etc/httpd/sites-enabled`  
- Move the default ssl.conf file.  
`mv /etc/httpd/conf.d/ssl.conf /etc/httpd/sites-available/ssl_ori.conf`  
```
Be careful after update httpd.    
Update httpd restore `/etc/httpd/conf.d/ssl.conf`.    
`mv /etc/httpd/conf.d/ssl.conf  /etc/httpd/sites-available/ssl_ori.conf`
```  
- Configure httpd.conf.  
`vi /etc/httpd/conf/httpd.conf`  
```  
#Add the line "Listen 443" after "Listen 80".  
Listen 80  
Listen 443  
# Add at the end of the file.  
Include /etc/httpd/sites-enabled  
```  
## 5.4 Configuration wikijs.  
vi /etc/httpd/sites-available/wikijs.conf  
```  
# Virtualhost listening to Port 80  
<VirtualHost *:80>  
## Name of the server to which the VHOST must answer  
ServerName wikijs.ol26modk.com  
## Redirection to https  
redirect permanent  /  https://wikijs.ol26modk.com/  
</VirtualHost>  
  
<VirtualHost *:443>  
## Name of the server to which the VHOST must answer  
ServerName wikijs.ol26modk.com  
# Webmaster's email  
ServerAdmin support@ol26modk.com  
## Site file root  
DocumentRoot /opt/wikijs/  
  
DirectoryIndex index.php index.htm index.html  
  
# Logs files for Apache  
CustomLog "/var/log/httpd/wikijs-access_log" combined  
ErrorLog  "/var/log/httpd/wikijs-error_log"  
  
# strongest security  
SSLProtocol all -SSLv2 -SSLv3  
SSLCipherSuite HIGH:MEDIUM:!aNULL:!MD5:!SEED:!IDEA:!RC4  
SSLHonorCipherOrder on  
  
# files or are your certificates  
# /etc/ssl  links to /etc/pki/tls/  
SSLCertificateFile         /etc/ssl/certs/wikijs.crt  
SSLCertificateKeyFile     /etc/ssl/private/wikijs.key  
#SSLCertificateChainFile     
SSLCACertificateFile     /etc/ssl/certs/CA.crt  
  
## Proxy redirect to port 3000  
ProxyRequests off  
ProxyPass / http://127.0.0.1:3000/  
ProxyPassReverse / http://127.0.0.1:3000/  
</VirtualHost>  
```  
  
Create of the wikijs.conf link in the sites-enabled folder.  
`ln -s /etc/httpd/sites-available/wikijs.conf /etc/httpd/sites-enabled/wikijs.conf`  
  
## 5.5 Firewall.  
See [Firewall](../../TemplateVM/wiki/03Firewall).  
Added a rule.  
`ufw deny 3000 /tcp`  
`ufw reload`  
`ufw status verbose`  
```  
To                         Action      From  
--                         ------      ----  
22                         ALLOW IN    192.168.20.0/29  
80,443/tcp (WWW Full)      ALLOW IN    Anywhere  
3000                       DENY IN     Anywhere  
  
80,443/tcp (WWW Full)      ALLOW OUT   Anywhere  
25/tcp (SMTP)              ALLOW OUT   Anywhere  
53 (DNS)                   ALLOW OUT   Anywhere  
67,68/udp (DHCP)           ALLOW OUT   Anywhere  
123/udp (NTP2)             ALLOW OUT   Anywhere  
465/tcp (SMTP SSL)         ALLOW OUT   Anywhere  
587/tcp (SMTP TLS)         ALLOW OUT   Anywhere  
993/tcp (IMAP SSL)         ALLOW OUT   Anywhere  
143/tcp (IMAP TLS)         ALLOW OUT   Anywhere  
```  
## 5.6 Start apache.  
`systemctl enable --now httpd`  
`systemctl status httpd`  
Open a session `http://wikijs.ol26modk.com` from a remote machine.  
You will no longer be able to log in remotely`http://wikijs.ol26modk.com:3000`.  
