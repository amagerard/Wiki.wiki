  
[Almalinux](../../TemplateVM/wiki/home)  
### Almalinux/WikiJs  
  
|[1- Reseau](./1Reseau)|2- NodejsRedis|[3- MariaDB](./3MariaDB)|[4- Wikijs](./4Wikijs)|[5- Apache](./5Apache)|  
|:---|:---|:---|:---|:---|  
|[6- Selinux](./6Selinux)|[7- UpdateWikijs](./7UpdateWikijs)|[8- Sauvegarde](./8Sauvegarde)|[9- GnomeShell](./9GnomeShell)|  
# 2. Nodejs et Redis.  
## 2.1 nodejs.  
Date 1-02-2023, la version 16 est compatible avec wikijs.  
`curl -fsSL https://rpm.nodesource.com/setup_16.x | bash -`  
`dnf install -y nodejs`  
  
## 2.2 redis.  
`dnf install redis`  
`systemctl enable --now redis`  
