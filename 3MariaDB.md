  
[Almalinux](../../TemplateVM/wiki/home)  
### Almalinux/WikiJs  
  
|[1- Reseau](./1Reseau)|[2- NodejsRedis](./2NodejsRedis)|3- MariaDB|[4- Wikijs](./4Wikijs)|[5- Apache](./5Apache)|  
|:---|:---|:---|:---|:---|  
|[6- Selinux](./6Selinux)|[7- UpdateWikijs](./7UpdateWikijs)|[8- Sauvegarde](./8Sauvegarde)|[9- GnomeShell](./9GnomeShell)|  
  
  
# 3. MariaDB  
  
## 3.1 Installation.  
Mise à jour mariadb.  
`curl -LsS https://r.mariadb.com/downloads/mariadb_repo_setup |  bash -`  
`dnf update`  
`dnf install MariaDB-server`  
`systemctl enable --now mariadb`  
  
## 3.2 Sécuriser MariaDB.  
`mariadb-secure-installation`  
Le mot de passe de root dans cet exemple est : X2m56AB50!  
```  
Enter current password for root (enter for none):  
Switch to unix_socket authentication [Y/n] n  
 ... skipping.  
You already have your root account protected, so you can safely answer 'n'.  
Change the root password? [Y/n] y  
New password: X2m56AB50!  
 ... Success!  
Remove anonymous users? [Y/n] y  
 ... Success!  
Disallow root login remotely? [Y/n] y  
 ... Success!  
Remove test database and access to it? [Y/n] y  
 - Dropping test database...  
 ... Success!  
 - Removing privileges on test database...  
 ... Success!  
Reload privilege tables now? [Y/n] y  
 ... Success!  
Cleaning up...  
All done!  
```  
## 3.3 Création de la base wikijs.  
wikijs@locahost et  password :641fqAB4d.  
`mysql -u root -e "create database wikijs  default character set utf8mb4 collate utf8mb4_bin;"`  
`mysql -u root -e "CREATE USER 'wikijs'@'localhost' IDENTIFIED BY '641fqAB4d';"`  
`mysql -u root -e "grant all privileges on *.* to wikijs@localhost;"`  
`mysql -u root -e "flush privileges;"`  
  
