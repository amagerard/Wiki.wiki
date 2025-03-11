[Almalinux](../../TemplateVM/wiki/home)  
  
[Return to the list of wikis](./home)  
  
### Almalinux/Wikijs  
|[1- Network](./01Network)|[2- NodejsRedis](./02NodejsRedis)|[3- Mariadb](./03Mariadb)|[4- Wikijs](./04Wikijs)|5- Apache|  
|:---|:---|:---|:---|:---|   
|[6- Selinux](./06Selinux)|[7- UpdateWikijs](./07UpdateWikijs)|[8- Backup](./08Backup)|[9- GnomeShell](./09GnomeShell)|[10 Troubleshoots](./10Troubleshoots)|   
# 5. Nginx.  

## 5.1 Installation.  
  
Access to wikijs with nginx from outside in secure mode.  
`dnf install nginx`  
  
You need to create an RSA self-signed certificate.  
```  
/etc/ssl/certs/wikijs.crt  (to be created).  
/etc/ssl/private/wikijs.key  (to be created).  
/etc/ssl/certs/CA.crt  (already exists).  
```  
Follow the  [Certificates](../../TemplateVM/wiki/06Certificates)  procedure Chapter 6.3.1.  
  
```  
openssl genrsa  -out /etc/ssl/private/wikijs.key 4096  
openssl req -new  -days 365 -key /etc/ssl/private/wikijs.key -out /etc/ssl/certs/wikijs.csr  
openssl ca -config /etc/ssl/openssl.cnf -out /etc/ssl/certs/wikijs.crt -in /etc/ssl/certs/wikijs.csr  
chmod 400 /etc/ssl/certs/wikijs.crt  
chmod 400 /etc/ssl/certs/CA.crt  
chmod 400 /etc/ssl/private/wikijs.key  
chmod 400 /etc/ssl/private/CA.key  
  
```  
Add permission nginx.  
```  
setfacl  -m u:nginx:r  /etc/pki/tls/private/wikijs.key  
setfacl  -m u:nginx:r  /etc/pki/tls/private/CA.key  
setfacl  -m u:nginx:r  /etc/pki/tls/certs/wikijs.crt  
setfacl  -m u:nginx:r  /etc/pki/tls/certs/CA.crt  
```  
## 5.2 Listen wikijs to 127.0.0.1.  
`su - wikijs`  
`vi ./wiki/config.yml`  
Change bindIP 0.0.0.0 to 127.0.0.1.  
```  
# ---------------------------------------------------------------------  
# IP address the server should listen to  
# ---------------------------------------------------------------------  
# Leave 0.0.0.0 for all interfaces  
  
bindIP: 127.0.0.1  

```  
`exit`  
`systemctl restart wikijs`  
  
## 5.3 Custom configuration.  

This procedure is based on this example.  
IP wikijs:&nbsp;&nbsp;&nbsp;&nbsp; `192.168.60.50/24`  
Name Server:  
`wikijs.ol26modk.com`  
  
  
Site configuration file.  
`mkdir /etc/nginx/sites-available`  
Sites folder seen by  nginx.  
`mkdir /etc/nginx/sites-enabled`  
  
Edit nginx.conf  
Before making a backup of your nginx.conf.  
` cp /etc/nginx/nginx.conf /etc/nginx/nginx.conf_backup`  
Erase nginx.conf.  
` > /etc/nginx/nginx.conf`  
Edit nginx.conf.  
`vi /etc/nginx/nginx.conf`  

```  
# For more information on configuration, see:  
#   * Official English Documentation: http://nginx.org/en/docs/  
#   * Official Russian Documentation: http://nginx.org/ru/docs/  
  
user nginx;  
worker_processes auto;  
error_log /var/log/nginx/error.log;  
pid /run/nginx.pid;  
  
# Load dynamic modules. See /usr/share/doc/nginx/README.dynamic.  
include /usr/share/nginx/modules/*.conf;  
  
events {  
    worker_connections 1024;  
}  
  
http {  
    log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '  
                      '$status $body_bytes_sent "$http_referer" '  
                      '"$http_user_agent" "$http_x_forwarded_for"';  
  
    access_log  /var/log/nginx/access.log  main;  
  
# -- nginx paranoia--  
  
    client_body_buffer_size 1m;  
    client_max_body_size    1m;  
    large_client_header_buffers 4 8k;  
  
  
    # Prevent clickjacking attacks  
    add_header X-Frame-Options "SAMEORIGIN" always;  
  
    # Add an HSTS header to your nginx server  
    add_header Strict-Transport-Security "max-age=31536000; includeSubdomains; always";  
  
    # Cross-site scripting protection  
    add_header X-XSS-Protection "1; mode=block";  
  
    # Prevention of MIME confusion-based attacks  
    add_header X-Content-Type-Options "nosniff" always;  
  
    #  Hide X-Powered-By header  
    proxy_hide_header X-Powered-By;  
  
    # Referrer policy  
    add_header Referrer-Policy "origin-when-cross-origin" always;  
  
    #--End  nginx paranoia --  
  
    server_tokens      off;  
    sendfile            on;  
    tcp_nopush          on;  
    tcp_nodelay         on;  
    keepalive_timeout   65;  
    types_hash_max_size 4096;  
  
    include             /etc/nginx/mime.types;  
    default_type        application/octet-stream;  
  
    # Load modular configuration files from the /etc/nginx/conf.d directory.  
    # See http://nginx.org/en/docs/ngx_core_module.html#include  
    # for more information.  
    include /etc/nginx/conf.d/*.conf;  
    include /etc/nginx/sites-enabled/*;  
}  

```  
Edit wikijs.conf.  
` vi /etc/nginx/sites-available/wikijs.conf`  
 Be careful,only the subnets `127.0.0.1  , 192.168.20.0/24 and 192.168.80.0/24` are allowed.  
```  
server {  
        listen       80;  
#        listen       [::]:80;  
        server_name  _;  
  
         # redirect to https  
         return 301 https://$host$request_uri;  
        }  
## Settings for a TLS enabled server.  
#  
server {  
         listen       443 ssl http2;  
#        listen       [::]:443 ssl http2;  
         server_name  _;  
         root         /opt/wikijs/;  
         index  index.php index.html;  
#  
         ssl_certificate "/etc/ssl/certs/wikijs.crt";  
         ssl_certificate_key "/etc/ssl/private/wikijs.key";  
         ssl_session_cache shared:SSL:1m;  
         ssl_session_timeout  10m;  
         ssl_ciphers PROFILE=SYSTEM;  
         ssl_prefer_server_ciphers on;  
#        # Load configuration files for the default server block.  
         include /etc/nginx/default.d/*.conf;  
#  
# Be careful,only the subnets below are allowed.  
# restrictions access  tomcat and redirect to 8080  
        location / {  
        proxy_set_header   X-Forwarded-For $remote_addr;  
        proxy_set_header   Host $http_host;  
        proxy_pass  http://127.0.0.1:3000;  
        allow 127.0.0.1;  
        allow 192.168.20.0/24;  
        allow 192.168.80.0/24;  
        deny all;  
        }  
  
   # block access to files starting with.  
             location ~ /\. {  
             deny all; access_log off;  
             log_not_found off;  
              }  
  
        error_page 404 /404.html;  
        location = /40x.html {  
        }  
#  
        error_page 500 502 503 504 /50x.html;  
        location = /50x.html {  
        }  
  
        charset utf8;  
 }  
  
```  
Create the link of the wikijs.conf file in the sites-enabled folder.  
`ln -s /etc/nginx/sites-available/wikijs.conf /etc/nginx/sites-enabled/wikijs.conf`  
`systemctl enable --now nginx`  
  
Change rules on the firewall.  
```  
ufw allow "WWW Full"  (already exists)

```  

`ufw status verbose`  
```  
To                         Action      From  
--                         ------      ----  
80,443/tcp (WWW Full)      ALLOW IN    Anywhere  
```  
`netstat -pltn`  
```  
tcp        0      0 0.0.0.0:3000            0.0.0.0:*               LISTEN      222/node  
tcp        0      0 0.0.0.0:443             0.0.0.0:*               LISTEN      9292/nginx: master  
tcp        0      0 0.0.0.0:80              0.0.0.0:*               LISTEN      9292/nginx: master  
```  
Open a session `http://wikijs.ol26modk.com/` from a remote machine.  
You will no longer be able to log in remotely `http://wikijs.ol26modk.com:3000`  





















## 5.3 Custom configuration.  
- Site configuration folder.  
`mkdir /etc/httpd/sites-available`  
- Folder of sites taken into account by apache.  
`mkdir /etc/httpd/sites-enable`  
- Move the default ssl.conf file.  
`mv /etc/httpd/conf.d/ssl.conf /etc/httpd/sites-available`  
- Configure httpd.conf.  
`vi /etc/httpd/conf/httpd.conf`  
```  
#Add the line after "Listen 80".  
Listen 443  
# Add at the end of the file.  
Include /etc/httpd/sites-enable  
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
  
Create of the wikijs.conf link in the sites-enable folder.  
`ln -s /etc/httpd/sites-available/wikijs.conf /etc/httpd/sites-enable/wikijs.conf`  
  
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
