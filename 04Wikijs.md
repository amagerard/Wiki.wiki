[Almalinux](../../TemplateVM/wiki/home)  
  
[Return to the list of wikis](./00Wiki)  
  
### Almalinux/Wikijs  
|[1- Network](./01Network)|[2- NodejsRedis](./02NodejsRedis)|[3- MariaDB](./03MariaDB)|4- Wikijs|[5- Apache](./05Apache)|  
|:---|:---|:---|:---|:---|  
|[6- Selinux](./06Selinux)|[7- UpdateWikijs](./07UpdateWikijs)|[8- Backup](./08Backup)|[9- GnomeShell](./09GnomeShell)|[10 Troubleshoots](./10Troubleshoots)|  
  
# 4. wikijs  
  
## 4.1 Create the system wikijs user.  
`groupadd wikijs`  
`useradd  -g wikijs -d /opt/wikijs  wikijs`  
  
## 4.2 Installation.  
`su - wikijs`  
`wget https://github.com/Requarks/wiki/releases/latest/download/wiki-js.tar.gz`  
`mkdir wiki`  
`tar xvzf wiki-js.tar.gz -C ./wiki`  
`mv ./wiki/config.sample.yml ./wiki/config.yml`  
  
## 4.3 Configuration.  
`vi ./wiki/config.yml`  
```  
db:  
type: mariadb  
  
# PostgreSQL / MySQL / MariaDB / MS SQL Server only:  
host: localhost  
port: 3306  
user: wikijs  
pass: 641fqAB4d  
db: wikijs  
ssl: false  
```  
`exit`  
  
## 4.4 First start.  
`cd /opt/wikijs/wiki`  
`node server`  
Open  the url : `https://wikijs.domain` or `https://<Your IP>`  
Enter a `username@domain` for the administration and the password.  
Example : `jean.emarre@ol26modk.com`  password : `876kijg4`  
`https://wikijs.ol26modk.com`  
The web page  `https://wikijs.ol26modk.com`   is now  accessible.  
## 4.5 Create the wikijs service.  
Create a startup service for wikijs.  
`vi  /etc/systemd/system/wikijs.service`  
```  
[Unit]  
Description=Wiki.js  
After=network.target  
  
[Service]  
Type=simple  
WorkingDirectory=/opt/wikijs/wiki  
  
ExecStart=/usr/bin/node  server  
ExecStop=/bin/kill -15 $MAINPID  
  
user=wikijs  
Group=wikijs  
UMask=0007  
Restart=on-failure  
RestartSec=10  
  
[Install]  
WantedBy=multi-user.target  
```  
`systemctl enable --now wikijs`  
  
