  
[Almalinux](../../TemplateVM/wiki/home)  
### Almalinux/WikiJs  
  
|1- Reseau|[2- NodejsRedis](./2NodejsRedis)|[3- MariaDB](./3MariaDB)|[4- Wikijs](./4Wikijs)|[5- Apache](./5Apache)|  
|:---|:---|:---|:---|:---|   
|[6- Selinux](./6Selinux)|[7- UpdateWikijs](./7UpdateWikijs)|[8- Sauvegarde](./8Sauvegarde)|[9- GnomeShell](./9GnomeShell)|  
# 1. Réseau.  
## 1.1 Prérequis.  
- VM WikiJs  est un clone de TemplateVM. Voir [TemplateVM/Installation ](../../TemplateVM/wiki/installation).  
- Un serveur DNS est conseillé.Voir [/Powerdns/Installation](../../PowerDNS/wiki/reseau).  
- Un serveur de messagerie est conseillé.Voir [/Mail/Installation](../../Mail/wiki/reseau).  
  
Le status de selinux est 'permissive'.  
`vi /etc/crontab`  
```  
@reboot root setenforce 0  
```  
Les 2 subnets `192.168.90.0/24` et `192.168.60.0/24`  
ont été créés par pfsense.  
Si vous êtes un apprenti, vous pouvez mettre dans le même subnet tous les serveurs.  
  
Désinstaller msmtp  si vous utilisez un serveur de messagerie.  
`dnf remove msmtp`  
  
## 1.2 Configuration Réseau.  
Cette procédure est sur la base de cet exemple.  
IP wikijs: 192.168.60.50/24  
Passerelle: 192.168.60.254  
IP dns1: 192.168.90.41/24  
Ip mail: 192.168.60.41/24  
Parefeu: Pfsense  
Domaine : ol26modk.com  
Nom des serveurs:  
wikijs.ol26modk.com  
dns1.ol26modk.com  
mail.ol26modk.com  
  
`vi /etc/hostname`  
```  
wikijs  
```  
Au prompt vous aurez : <username>@wikijs  
  
Ce fichier est consulté avant l ‘accès à l ‘internet.  
`vi /etc/hosts`  
```vim  
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4  
192.168.60.50  wikijs.ol26modk.com  wikijs  
```  
`vi /etc/sysconfig/network`  
```vim  
 # Created by anaconda  
# # Created by anaconda  
 networking=yes  
 HOSTNAME=wikijs.ol26modk.com  
```  
`vi /etc/sysconfig/network-scripts/ifcfg-eth0`  
Mettre un «# » devant la ligne pour désactiver le dhcp et  
supprimer les « # » pour l’IP statique.  
```  
# config ethernet card -------  
NAME=eth0  
DEVICE=eth0  
HWADDR="00:0C:29:F7:26:15"  
ONBOOT="yes  
#  
### mode dhcp ------  
#BOOTPROTO="dhcp"  
#  
### mode static -------  
BOOTPROTO="none"  
IPADDR=192.168.60.50  
# prefix CIDR as netmask  
PREFIX=24  
GATEWAY=192.168.60.254  
#  
###  DNS  
DNS1=192.168.90.41  
#DNS2=  
DOMAIN="ol26modk.com"  
```  
Ne pas oublier de modifier l’adresse mac de la carte réseau.  
  
 Réinitialiser la carte reseau.  
`ifconfig eth0 0.0.0.0`  
`systemctl restart NetworkManager`  
`ifconfig`  
  
  
Mise à jour :  
`dnf  update`  
## 1.3 Pare-feu.  
  Reprendre les règles du Parefeu de TemplateVM.  
  voir [Configuration du pare-feu](/TemplateVM/wiki/pare-feu).  
  Ajouter les règles.  
  ```  
  ufw allow 'WWW Full'  
  ufw allow OUT 'WWW Full'  
   ```  
 `ufw status verbose`  
```vim  
Status: active  
Logging: on (medium)  
Default: deny (incoming), deny (outgoing), disabled (routed)  
New profiles: skip  
  
 To                         Action      From  
--                         ------      ----  
22                         ALLOW IN    192.168.1.0/29  
80,443/tcp (WWW Full)      ALLOW IN    Anywhere  
  
80,443/tcp (WWW Full)      ALLOW OUT   Anywhere  
25/tcp (SMTP)              ALLOW OUT   Anywhere  
53 (DNS)                   ALLOW OUT   Anywhere  
67,68/udp (DHCP)           ALLOW OUT   Anywhere  
123/udp (NTP2)             ALLOW OUT   Anywhere  
465/tcp (SMTP SSL)         ALLOW OUT   Anywhere  
587/tcp (SMTP TLS)         ALLOW OUT   Anywhere  
993/tcp (IMAP SSL)         ALLOW OUT   Anywhere  
143/tcp (IMAP TLS)         ALLOW OUT   Anywhere  
22/tcp (SSH)               ALLOW OUT   Anywhere  
```  
  
  
  
  
  
  
  
