  
  
  
[Almalinux](../../TemplateVM/wiki/home)  
### Almalinux/Wikijs  
  
|[1- Network](./01Network)|2- NodejsRedis|[3- MariaDB](./03MariaDB)|[4- Wikijs](./04Wikijs)|[5- Apache](./05Apache)|  
|:---|:---|:---|:---|:---|   
|[6- Selinux](./06Selinux)|[7- UpdateWikijs](./07UpdateWikijs)|[8- Backup](./08Backup)|[9- GnomeShell](./09GnomeShell)||  
# 2. Nodejs et Redis.  
## 2.1 nodejs.  
Date 1-02-2023, version 16 is compatible with wikijs.  
`curl -fsSL https://rpm.nodesource.com/setup_16.x | bash -`  
`dnf install -y nodejs`  
  
## 2.2 redis.  
`dnf install redis`  
`systemctl enable --now redis`  
