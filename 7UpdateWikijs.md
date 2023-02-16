  
[Almalinux](../../TemplateVM/wiki/home)  
### Almalinux/WikiJs  
  
|[1- Reseau](./1Reseau)|[2- NodejsRedis](./2NodejsRedis)|[3- MariaDB](./3MariaDB)|[4- Wikijs](./4Wikijs)|[5- Apache](./5Apache)|  
|:---|:---|:---|:---|:---|  
|[6- Selinux](./6Selinux)|7- UpdateWikijs|[8- Sauvegarde](./8Sauvegarde)|[9- GnomeShell](./9GnomeShell)|  
  
# 8. Update wikijs.  
- Arret du service wikijs.  
`systemctl stop wikijs`  
- Entrée session wikijs.  
`su - wikijs`  
- Sauvegarde.  
`cp ./wiki/config.yml config.yml.bak`  
- Suppression.  
`rm -rf ./wiki/*`  
- Téléchargement.  
`wget  https://github.com/Requarks/wiki/releases/latest/download/wiki-js.tar.gz`  
- Installation.  
`tar xzf wiki-js.tar.gz -C ./wiki`  
- Restauration.  
`cp config.yml.bak ./wiki/config.yml`  
- Suppression.  
`rm wiki-js.tar.gz`  
- Sortie session wikijs.  
`exit`  
- Démarrage du service wikijs.  
`systemctl start wikijs`  
