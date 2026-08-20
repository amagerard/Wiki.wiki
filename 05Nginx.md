[HOME](../../TemplateVM/wiki/home)  
  
[Return to the list of wikis](./home)  
  
### RedHat10/Wikijs  
|[1- Network](./01Network)|[2- NodejsRedis](./02NodejsRedis)|[3- Mariadb](./03Mariadb)|[4- Wikijs](./04Wikijs)|5- Nginx|  
|:---|:---|:---|:---|:---|  
|[6- Selinux](./06Selinux)|[7- UpdateWikijs](./07UpdateWikijs)|[8- Backup](./08Backup)|[9- GnomeShell](./09GnomeShell)|[10 Troubleshoots](./10Troubleshoots)|  
# 5. Nginx.  
  
## 5.1 Installation.  
  
Access to wikijs with nginx from outside in secure mode.  
`dnf install nginx`  
  
You need to create an post-quantum digital signature self-signed certificate.  
__August 20, 2026, the Google Chrome, Chromium and Brave browsers support ML-DSA-65__.  
  
```  
/etc/ssl/certs/wikijs-mldsa.crt  (to be created).  
/etc/ssl/private/wikijs-mldsa.key  (to be created).  
/etc/ssl/certs/CA-mldsa.crt  (already exists).  
```  
Follow the  [Certificates](../../TemplateVM/wiki/106Certificates)  procedure Chapter 6.3.3.  
  
`openssl genpkey -algorithm mldsa65 -out /etc/ssl/private/wikijs-mldsa.key`  
`openssl req -new  -days 365 -key /etc/ssl/private/wikijs-mldsa.key -out /etc/ssl/certs/wikijs-mldsa.csr`  
```  
Country Name (2 letter code) [XX]:FR  
State or Province Name (full name) []:France  
Locality Name (eg, city) [Default City]:Versailles  
Organization Name (eg, company) [Default Company Ltd]:ol26modk  
Organizational Unit Name (eg, section) []:office  
Common Name (eg, your name or your server's hostname) []:wikijs.ol26modk.com  
Email Address []:support@ol26modk.com  
```  
  
`cp /etc/pki/tls/openssl.cnf_mldsa  /etc/pki/tls/openssl.cnf`  
  
`openssl ca -config /etc/ssl/openssl.cnf -out /etc/ssl/certs/wikijs-mldsa.crt -in /etc/ssl/certs/wikijs-mldsa.csr`  
  
`chmod 400 /etc/ssl/certs/wikijs-mldsa.crt`  
`chmod 400 /etc/ssl/certs/CA-mldsa.crt`  
`chmod 400 /etc/ssl/private/wikijs-mldsa.key`  
`chmod 400 /etc/ssl/private/CA-mldsa.key`  
  
Add permission nginx.  
```  
setfacl  -m u:nginx:r  /etc/pki/tls/private/wikijs-mldsa.key  
setfacl  -m u:nginx:r  /etc/pki/tls/private/CA-mldsa.key  
setfacl  -m u:nginx:r  /etc/pki/tls/certs/wikijs-mldsa.crt  
setfacl  -m u:nginx:r  /etc/pki/tls/certs/CA-mldsa.crt  
```  
## 5.2 Listen wikijs to 127.0.0.1.  
`su - wikijs`  
`vi ./wiki/config.yml`  
Change bindIP: 0.0.0.0 to 127.0.0.1.  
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
pid /run/nginx.pid;  [HOME](../../TemplateVM/wiki/home)  
  
[Return to the list of wikis](./home)  
  
### RedHat10/Wikijs  
|[1- Network](./01Network)|[2- NodejsRedis](./02NodejsRedis)|[3- Mariadb](./03Mariadb)|[4- Wikijs](./04Wikijs)|5- Nginx|  
|:---|:---|:---|:---|:---|  
|[6- Selinux](./06Selinux)|[7- UpdateWikijs](./07UpdateWikijs)|[8- Backup](./08Backup)|[9- GnomeShell](./09GnomeShell)|[10 Troubleshoots](./10Troubleshoots)|  
# 5. Nginx.  
  
## 5.1 Installation.  
  
Access to wikijs with nginx from outside in secure mode.  
`dnf install nginx`  
  
You need to create an post-quantum digital signature self-signed certificate.  
__August 20, 2026, the Google Chrome, Chromium and Brave browsers support ML-DSA-65__.  
  
```  
/etc/ssl/certs/wikijs-mldsa.crt  (to be created).  
/etc/ssl/private/wikijs-mldsa.key  (to be created).  
/etc/ssl/certs/CA-mldsa.crt  (already exists).  
```  
Follow the  [Certificates](../../TemplateVM/wiki/106Certificates)  procedure Chapter 6.3.3.  
  
`openssl genpkey -algorithm mldsa65 -out /etc/ssl/private/wikijs-mldsa.key`  
`openssl req -new  -days 365 -key /etc/ssl/private/wikijs-mldsa.key -out /etc/ssl/certs/wikijs-mldsa.csr`  
```  
Country Name (2 letter code) [XX]:FR  
State or Province Name (full name) []:France  
Locality Name (eg, city) [Default City]:Versailles  
Organization Name (eg, company) [Default Company Ltd]:ol26modk  
Organizational Unit Name (eg, section) []:office  
Common Name (eg, your name or your server's hostname) []:wikijs.ol26modk.com  
Email Address []:support@ol26modk.com  
```  
  
`cp /etc/pki/tls/openssl.cnf_mldsa  /etc/pki/tls/openssl.cnf`  
  
`openssl ca -config /etc/ssl/openssl.cnf -out /etc/ssl/certs/wikijs-mldsa.crt -in /etc/ssl/certs/wikijs-mldsa.csr`  
  
`chmod 400 /etc/ssl/certs/wikijs-mldsa.crt`  
`chmod 400 /etc/ssl/certs/CA-mldsa.crt`  
`chmod 400 /etc/ssl/private/wikijs-mldsa.key`  
`chmod 400 /etc/ssl/private/CA-mldsa.key`  
  
Add permission nginx.  
```  
setfacl  -m u:nginx:r  /etc/pki/tls/private/wikijs-mldsa.key  
setfacl  -m u:nginx:r  /etc/pki/tls/private/CA-mldsa.key  
setfacl  -m u:nginx:r  /etc/pki/tls/certs/wikijs-mldsa.crt  
setfacl  -m u:nginx:r  /etc/pki/tls/certs/CA-mldsa.crt  
```  
## 5.2 Listen wikijs to 127.0.0.1.  
`su - wikijs`  
`vi ./wiki/config.yml`  
Change bindIP: 0.0.0.0 to 127.0.0.1.  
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
         listen       443 ssl;  
         http2 on;  
#        listen       [::]:443 ssl http2;  
         server_name  _;  
         root         /opt/wikijs/;  
         index  index.php index.html;  
#  
         ssl_certificate "/etc/ssl/certs/wikijs-mldsa.crt";  
         ssl_certificate_key "/etc/ssl/private/wikijs-mldsa.key";  
  
        # TLS PROTOCOL REQUIREMENT (PQC requires TLS 1.3)  
        ssl_protocols TLSv1.3;  
        ssl_prefer_server_ciphers off;  
  
        # OPENSSL PQC ALGORITHM DIRECTIVES  
        ssl_conf_command  Groups X25519MLKEM768;  
  
        # Force ML-DSA as the signature algorithm for certificates  
        ssl_conf_command SignatureAlgorithms ML-DSA-65;  
  
         ssl_session_cache shared:SSL:1m;  
         ssl_session_timeout  10m;  
         ssl_ciphers PROFILE=SYSTEM;  
         ssl_prefer_server_ciphers off;  
#        # Load configuration files for the default server block.  
         include /etc/nginx/default.d/*.conf;  
#  
# Be careful,only the subnets below are allowed.  
# restrictions access  tomcat and redirect to 8080  
        location / {  
        proxy_pass http://localhost:3000;  
        proxy_set_header        X-Real-IP $remote_addr;  
        proxy_set_header        X-Forwarded-For $proxy_add_x_forwarded_for;  
        proxy_set_header        Host $http_host;  
        proxy_set_header        X-Forwarded-Proto $scheme;  
  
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
ufw allow IN  "WWW Full"  (already exists)  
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
  
Delete the rule for port 3000.  
`ufw status numbered`  
```  
[11] 3000                       ALLOW IN    192.168.80.0/29  
  
```  
`ufw delete 11`  
  
  
  

  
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
         listen       443 ssl;  
         http2 on;  
#        listen       [::]:443 ssl http2;  
         server_name  _;  
         root         /opt/wikijs/;  
         index  index.php index.html;  
#  
         ssl_certificate "/etc/ssl/certs/wikijs-mldsa.crt";  
         ssl_certificate_key "/etc/ssl/private/wikijs-mldsa.key";  
  
        # TLS PROTOCOL REQUIREMENT (PQC requires TLS 1.3)  
        ssl_protocols TLSv1.3;  
        ssl_prefer_server_ciphers off;  
  
        # OPENSSL PQC ALGORITHM DIRECTIVES  
        ssl_conf_command  Groups X25519MLKEM768;  
  
        # Force ML-DSA as the signature algorithm for certificates  
        ssl_conf_command SignatureAlgorithms ML-DSA-65;  
  
         ssl_session_cache shared:SSL:1m;  
         ssl_session_timeout  10m;  
         ssl_ciphers PROFILE=SYSTEM;  
         ssl_prefer_server_ciphers off;  
#        # Load configuration files for the default server block.  
         include /etc/nginx/default.d/*.conf;  
#  
# Be careful,only the subnets below are allowed.  
# restrictions access  tomcat and redirect to 8080  
        location / {  
        proxy_pass http://localhost:3000;  
        proxy_set_header        X-Real-IP $remote_addr;  
        proxy_set_header        X-Forwarded-For $proxy_add_x_forwarded_for;  
        proxy_set_header        Host $http_host;  
        proxy_set_header        X-Forwarded-Proto $scheme;  
  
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
https://wikijs.ol26modk.com/e/fr/Wiki/wiki/01Network  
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
  
Delete the rule for port 3000.  
`ufw status numbered`  
```  
[11] 3000                       ALLOW IN    192.168.80.0/29  
  
```  
`ufw delete 11`  
  
  
  
