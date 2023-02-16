  
[Almalinux](../../TemplateVM/wiki/home)  
### Almalinux/WikiJs  
  
|[1- Reseau](./1Reseau)|[2- NodejsRedis](./2NodejsRedis)|[3- MariaDB](./3MariaDB)|4- Wikijs|[5- Apache](./5Apache)|  
|:---|:---|:---|:---|:---|  
|[6- Selinux](./6Selinux)|[7- UpdateWikijs](./7UpdateWikijs)|[8- Sauvegarde](./8Sauvegarde)|[9- GnomeShell](./9GnomeShell)|  
  
  
# 4. wikijs  
  
## 4.1 Création de l'utilisateur system wikijs.  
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
  
## 4.4 Premier démarrage.  
`cd /opt/wikijs/wiki`  
`node server`  
Entrer  un username@domain  pour l 'administration et le password.  
et l'url : `https://wikijs.domain`  
Exemple : `jean.emarre@ol26modk.com`  password : `876kijg4`  
`https://wikijs.ol26modk.com`  
La page web  `https://wikijs.ol26modk.com`  n'est pas accessible.  
## 4.5 Création du service wikijs.  
Créer un service de démarrage pour wikijs.  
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
`systemectl enable --now wikijs`  
  
