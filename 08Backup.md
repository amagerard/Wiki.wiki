[Almalinux](../../TemplateVM/wiki/home)  
  
[Return to the list of wikis](./home)  
  
### Almalinux/Wikijs  
  
|[1- Network](./01Network)|[2- NodejsRedis](./02NodejsRedis)|[3- MariaDB](./03MariaDB)|[4- Wikijs](./04Wikijs)|[5- Apache](./05Apache)|  
|:---|:---|:---|:---|:---|   
|[6- Selinux](./06Selinux)|[7- UpdateWikijs](./07UpdateWikijs)|8- Backup|[9- GnomeShell](./09GnomeShell)|[10 Troubleshoots](./10Troubleshoots)|  
# 8. Backup.  
## 8.1 Save the Wikijs database.  
`mariadb-dump -u root -p wikijs > backup_wikijs.sql`  
## 8.2 Restore the Wikijs base.  
`mariadb -u root wikijs < backup_wikijs.sql`  
