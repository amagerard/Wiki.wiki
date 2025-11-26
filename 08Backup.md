[HOME](../../TemplateVM/wiki/home)  
  
[Return to the list of wikis](./home)  
  
### RedHat10/Wikijs  
  
|[1- Network](./01Network)|[2- NodejsRedis](./02NodejsRedis)|[3- MariaDB](./03MariaDB)|[4- Wikijs](./04Wikijs)|[5- Nginx](./05Nginx)|  
|:---|:---|:---|:---|:---|   
|[6- Selinux](./06Selinux)|[7- UpdateWikijs](./07UpdateWikijs)|8- Backup|[9- GnomeShell](./09GnomeShell)|[10 Troubleshoots](./10Troubleshoots)|  
# 8. Backup.  

 Save the wikijs database.  
`mariadb-dump -u root  -p wikijs   > backup_wikijs.sql`  
  
Save only data.  
`mariadb-dump -u root -p  --no-create-db --no-create-info wikijs  > backup_wikijs_data.sql`  


Restore the wikijs database.  
`mariadb -u root -p wikijs < backup_wikijs.sql`  
  
Restore only date.  
`mariadb -u root -p wikijs < backup_wikijs_data.sql`  


Change password.  
`mariadb -u root -p mysql`  
`MariaDB [mysql]> select user,host,password from mysql.user;`  
`alter user 'username'@'localhost' identified by 'NewPassword';`  

if you get this error message as a result of a restore.  
```  
ERROR 1045 (28000): Access denied for user 'root'@'localhost' (using password: YES)
```  
Add  skip-grant-tables into `/etc/my.cnf.d/server.cnf`.  
`vi /etc/my.cnf.d/server.cnf`  
```  
[mysqld]
skip-grant-tables  
```  
`systemctl restart mariadb`  


