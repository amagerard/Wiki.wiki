[HOME](../../TemplateVM/wiki/home)  
  
[Return to the list of wikis](./home)  
  
### RedHat10/Wikijs  
|[1- Network](./01Network)|[2- NodejsRedis](./02NodejsRedis)|[3- Mariadb](./03Mariadb)|[4- Wikijs](./04Wikijs)|[5- Nginx](./05Nginx)|  
|:---|:---|:---|:---|:---|  
|[6- Selinux](./06Selinux)|7- UpdateWikijs|[8- Backup](./08Backup)|[9- GnomeShell](./09GnomeShell)|[10 Troubleshoots](./10Troubleshoots)|  
# 7. Update wikijs.  
- Stop the wikijs service.  
`systemctl stop wikijs`  
- Login wikijs session.  
`su - wikijs`  
- Backup.  
`cp ./wiki/config.yml config.yml.bak`  
- Delete.  
`rm -rf ./wiki/*`  
- Download.  
Look for the lastest  version `https://github.com/requarks/wiki/releases/`.  
`wget  https://github.com/requarks/wiki/releases/download/v2.5.314/wiki-js.tar.gz`  
- Extract.  
`tar xzf wiki-js.tar.gz -C ./wiki`  
- Restore.  
`cp config.yml.bak ./wiki/config.yml`  
- Delete.  
`rm wiki-js.tar.gz`  
- Exit session wikijs.  
`exit`  
- Start the wikijs servic.  
`systemctl start wikijs`  
