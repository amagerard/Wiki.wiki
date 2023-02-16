  
[Almalinux](../../TemplateVM/wiki/home)  
### Almalinux/WikiJs  
  
|[1- Reseau](./1Reseau)|[2- NodejsRedis](./2NodejsRedis)|[3- MariaDB](./3MariaDB)|[4- Wikijs](./4Wikijs)|[5- Apache](./5Apache)|  
|:---|:---|:---|:---|:---|  
|[6- Selinux](./6Selinux)|[7- UpdateWikijs](./7UpdateWikijs)|8- Sauvegarde|[9- GnomeShell](./9GnomeShell)|  
# 8. Sauvegarde.  
## 8.1 Sauvegarder la base wikijs.  
`mysqldump -u root -p wikijs > backup_wikijs.sql`  
## 8.2 Restaurer la base wikijs.  
`mysql -u root wikijs < backup_wikijs.sql`  
