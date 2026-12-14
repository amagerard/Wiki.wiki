[HOME](../../TemplateVM/wiki/home)  
  
[Return to the list of wikis](./home)  
  
### RedHat10/WikijsV3  
|[1- Network](./201Network)|[2- Nodejs](./202Nodejs)|[3- PostgreSQL](./203PostgreSQL)|4- Wikijs|[5- Nginx](./205Nginx)|  
|:---|:---|:---|:---|:---|  
|[6- Selinux](./206Selinux)|[7- UpdateWikijs](./207UpdateWikijs)|[8- Backup](./208Backup)|[9- GnomeShell](./209GnomeShell)|[10 Troubleshoots](./210Troubleshoots)|  
  
# 4. wikijs  
  
## 4.1 Create the system wikijs user.  
`groupadd wikijs`  
`useradd  -g wikijs -d /opt/wikijs  wikijs`  
  
## 4.2 Installation.  
`su - wikijs`  
  
  
Look for the lastest  version `https://github.com/requarks/wiki/releases/`.  
`wget  https://github.com/requarks/wiki/releases/download/3.9.0/wiki-js.tar.gz`  
  
`mkdir wiki`  
`tar xvzf wiki-js.tar.gz -C ./wiki`  
`cd ./wiki/backend`  
`npm ci --omit=dev`  
  
```  
npm warn deprecated whatwg-encoding@3.1.1: Use @exodus/bytes instead for a more spec-conformant and faster implementation  
npm warn deprecated node-domexception@1.0.0: Use your platform's native DOMException instead  
  
added 423 packages in 15s  
```  
The "npm warn deprecated" message will be addressed by the Wiki.js developers at a later time.  
  
Install bcrypt.  
`npm install bcryptjs`  
  
 `cd ../..`  
  
`mv ./wiki/config.sample.yml ./wiki/config.yml`  
  
`exit`  
  
## 4.3 Configuration.  
`su - wikijs`  
`vi ./wiki/config.yml`  
```  
port: 3000  
# ----------------------------------------------------------  
# Database  
# ---------------------------------------------------------  
# PostgreSQL 17 or later required:  
  
db:  
host: localhost  
port: 5432  
user: wikijs  
pass: 641fqAB4d  
db: wikijs  
schema: wiki  
ssl: false  
```  
`exit`  
  
## 4.4 First start.  
`su - wikijs`  
`cd ./wiki`  
  
Example:  
admin: `teacher@ol26modk.com`  
Temporary password: `Animal26!`  
  
`ADMIN_EMAIL=teacher@ol26modk.com ADMIN_PASS="Animal26!"  node --no-experimental-webstorage backend`  
  
  
If you have installed on the wikijs server  GnomeShell and Firefox.  
`http://localhost:3000`  
  
From another computer.  
`http://<IP>:3000`  
  
You will need to open port 3000 for internal http access.  
`ufw allow in from any to any port 3000`  
  
From the Wikijs server,  
open  the url : `http://localhost:3000`  
Enter your credentials `teacher@ol26modk.com` for the administration.  
Password : `Animal26!`  
  
__Administration Area__.  
At right top.  
Profile.  
Change Display name.  
Timezone.  
Save Changes.  
  
__Change password__.  
Authentication.  
Local Authentication.  
Change Password.  
Update  
  
__General__.  
Modify Site Hostname.  
__Warning__  
Enter a valid DNS name for your Wikijs server.  
The website will be accessible only via the DNS name.  
Apply.  
  
`CTRL + c` for exit node.  
  
## 4.5 Create the wikijs service.  
Create a startup service for wikijs.  
`vi  /etc/systemd/system/wikijs.service`  
```  
[Unit]  
Description=Wiki.js  
After=network.target  
  
[Service]  
Type=simple  
ExecStart=/usr/bin/node --no-experimental-webstorage backend  
Restart=always  
# Consider creating a dedicated user for Wiki.js here instead of using nobody:  
User=wikijs  
Group=wikijs  
Environment="NODE_OPTIONS=--use-system-ca"  
WorkingDirectory=/opt/wikijs/wiki/  
  
[Install]  
WantedBy=multi-user.target  
```  
`systemctl enable --now wikijs`  
  
  
