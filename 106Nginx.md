[HOME](../../TemplateVM/wiki/home)  
  
[Return to the list of wikis](./home)  
  
### RedHat10/Xwiki  
| |  |  |  |  |  
|:---|:---|:---|:---|:---|  
|[1- Network](./101Network)|[2- Java](./102Java)|[3- Tomcat](./103Tomcat)|[4- Mariadb](./104Mariadb)|[5- Xwiki](./105Xwiki)|  
|6- Nginx|[7- selinux](./107selinux)|[8- GnomeShell](./108GnomeShell)|[9 Troubleshoots](./109Troubleshoots)| |  
  
# 6. Nginx.  
  
## 5.1 Installation.  
  
Access to xwiki with nginx from outside in secure mode.  
`dnf install nginx`  
  
You need to create an Elliptic Curve Cryptography self-signed certificate.  
```  
/etc/ssl/certs/xwiki-ecc.crt  (to be created).  
/etc/ssl/private/xwiki-ecc.key  (to be created).  
/etc/ssl/certs/CA-ecc.crt  (already exists).  
```  
Follow the  [Certificates](../../TemplateVM/wiki/106Certificates)  procedure Chapter 6.3.2.  
  
  
`cp /etc/pki/tls/openssl.cnf_ecc /etc/pki/tls/openssl.cnf`  
  
`openssl ecparam -genkey -name prime256v1 -out /etc/ssl/private/xwiki-ecc.key`  
  
`openssl req -new  -days 365 -key /etc/ssl/private/xwiki-ecc.key -out /etc/ssl/certs/xwiki-ecc.csr`  
  
```  
Country Name (2 letter code) [XX]:FR  
State or Province Name (full name) []:France  
Locality Name (eg, city) [Default City]:Versailles  
Organization Name (eg, company) [Default Company Ltd]:ol26modk  
Organizational Unit Name (eg, section) []:office  
Common Name (eg, your name or your server's hostname) []:xwiki.ol26modk.com  
Email Address []:support@ol26modk.com  
```  
  
`openssl ca -config /etc/ssl/openssl.cnf -out /etc/ssl/certs/xwiki-ecc.crt -in /etc/ssl/certs/xwiki-ecc.csr`  
  
```  
chmod 400 /etc/ssl/certs/xwiki-ecc.crt  
chmod 400 /etc/ssl/certs/CA-ecc.crt  
chmod 400 /etc/ssl/private/xwiki-ecc.key  
chmod 400 /etc/ssl/private/CA-ecc.key  
  
```  
Add permission nginx.  
```  
setfacl  -m u:nginx:r  /etc/pki/tls/private/xwiki-ecc.key  
setfacl  -m u:nginx:r  /etc/pki/tls/private/CA-ecc.key  
setfacl  -m u:nginx:r  /etc/pki/tls/certs/xwiki-ecc.crt  
setfacl  -m u:nginx:r  /etc/pki/tls/certs/CA-ecc.crt  
```  
## 5.2 Custom configuration.  
This procedure is based on this example.  
IP xwiki:&nbsp;&nbsp;&nbsp;&nbsp; `192.168.60.44/24`  
Name Server:  
`xwiki.ol26modk.com`  
  
Nginx custom reconfiguration.  
  - Site configuration folder.  
`mkdir /etc/nginx/sites-available`  
- Folder of sites taken into account by nginx.  
`mkdir /etc/nginx/sites-enabled`  
- logs folder.  
`mkdir -p /var/log/nginx/xwiki`  
  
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
Edit tomcat.conf.  
` vi /etc/nginx/sites-available/tomcat.conf`  
 Be careful,only the subnets `127.0.0.1  , 192.168.20.0/24 and 192.168.80.0/24` are allowed.  
```  
server {  
        listen       80;  
        server_name  xwiki.ol26modk.com;  
  
         # redirect to https  
         return 301 https://$host$request_uri;  
        }  
## Settings for a TLS enabled server.  
#  
server {  
         listen       443 ssl;  
         http2 on;  
  
         server_name  xwiki.ol26modk.com;  
         root         /opt/tomcat/;  
  
        access_log /var/log/nginx/xwiki/access.log;  
        error_log  /var/log/nginx/xwiki/error.log;  
  
         index  index.php index.html;  
#  
         ssl_certificate "/etc/ssl/certs/xwiki-ecc.crt";  
         ssl_certificate_key "/etc/ssl/private/xwiki-ecc.key";  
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
        rewrite ^ $scheme://$server_name/xwiki$request_uri? permanent;  
        }  
  
       location ^~ /xwiki {  
       proxy_pass http://localhost:8080;  
       proxy_set_header        X-Real-IP $remote_addr;  
       proxy_set_header        X-Forwarded-For $proxy_add_x_forwarded_for;  
       proxy_set_header        Host $http_host;  
       proxy_set_header        X-Forwarded-Proto $scheme;  
  
        allow 127.0.0.1;  
        allow 192.168.20.0/24;  
        allow 192.168.80.0/24;  
        deny all;  
        }  
  
  
# Block wget user agent  
              if ($http_user_agent ~* (wget|curl) ) {  
              return 403;  
              }  
  
# block access to files starting with.  
  
        if ($request_uri ~* "\.\.") {  
              return 403;  
              }  
  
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
Create the link of the tomcat.conf file in the sites-enabled folder.  
`ln -s /etc/nginx/sites-available/tomcat.conf /etc/nginx/sites-enabled/tomcat.conf`  
`systemctl enable --now nginx`  
  
Change rules on the firewall.  
```  
ufw allow "WWW Full"  
```  
  
Delete rule 8080.  
`ufw status numbered`  
```  
[n] 8080/tcp                   ALLOW IN    Anywhere  
```  
`ufw delete n`  
  
`ufw status verbose`  
```  
To                         Action      From  
--                         ------      ----  
80,443/tcp (WWW Full)      ALLOW IN    Anywhere  
```  
`netstat -pltn`  
```  
tcp        0      0 0.0.0.0:8080            0.0.0.0:*               LISTEN      975/java  
tcp        0      0 0.0.0.0:443             0.0.0.0:*               LISTEN      9292/nginx: master  
tcp        0      0 0.0.0.0:80              0.0.0.0:*               LISTEN      9292/nginx: master  
```  
Open a session `http://xwiki.ol26modk.com/xwiki` from a remote machine.  
You will no longer be able to log in remotely `http://xwiki.ol26modk.com:8080`  
  
