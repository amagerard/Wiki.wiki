 [HOME](../../TemplateVM/wiki/home)  
  
[Return to the list of wikis](./home)  
  
### RedHat/Wikijs  
  
|[1- Network](./01Network)|2- NodejsRedis|[3- Mariadb](./03Mariadb)|[4- Wikijs](./04Wikijs)|[5- Nginx](./05Nginx)|  
|:---|:---|:---|:---|:---|  
|[6- Selinux](./06Selinux)|[7- UpdateWikijs](./07UpdateWikijs)|[8- Backup](./08Backup)|[9- GnomeShell](./09GnomeShell)|[10 Troubleshoots](./10Troubleshoots)|  
# 2. Nodejs et Redis.  
## 2.1 nodejs.  
Date 12-15-2023, version 20 is compatible with wikijs.  

Old:  
Source: `https://github.com/nodesource/distributions#enterprise-linux-based-distributions`  
`dnf install https://rpm.nodesource.com/pub_20.x/nodistro/repo/nodesource-release-nodistro-1.noarch.rpm -y`  
`dnf --nogpgcheck  install nodejs -y --setopt=nodesource-nodejs.module_hotfixes=1`  

New version 22:  
`curl -fsSL https://rpm.nodesource.com/setup_22.x | sudo bash -`  
`dnf install nodejs -y`  

## 2.2 redis.  
`dnf install redis`  
`dnf install https://rpms.remirepo.net/enterprise/10/modular/x86_64/redis-8.4.0-1.module_redis.8.4.el10.remi.x86_64.rpm`  
`systemctl enable --now redis`  
