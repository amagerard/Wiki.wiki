[HOME](../../TemplateVM/wiki/home)  
  
[Return to the list of wikis](./home)  
  
### RedHat10/WikijsV3  
  
|[1- Network](./201Network)|[2- Nodejs](./202NodejsRedis)|[3- PostgreSQL](./203PostgreSQL)|[4- Wikijs](./204Wikijs)|[5- Nginx](./205Nginx)|  
|:---|:---|:---|:---|:---|  
|[6- Selinux](./206Selinux)|[7- UpdateWikijs](./207UpdateWikijs)|8- Backup|[9- GnomeShell](./209GnomeShell)|[10 Troubleshoots](./210Troubleshoots)|  
# 8. Backup.  
  
 Save the wikijs database.  
`pg_dump -U wikijs -h localhost -d wikijs  > backup-wikijs_12-12-2026.sql`  
  
Save only data.  
`pg_dump -U wikijs -h localhost -d wikijs --data-only  > backup_wikijs_data.sql`  
  
  
Restore the wikijs database.  
`pg_dump -U wikijs -h localhost -d wikijs  < backup-wikijs_12-12-2026.sql`  
  
Restore only date.  
`pg_dump -U wikijs -h localhost -d wikijs --data-only   < backup_wikijs_data.sql`  
  
  
Change password.  
`sudo -u postgres psql`  
```  
\password wikijs  
```  
