  
  
  
[Almalinux](../../TemplateVM/wiki/home)  
### Almalinux/Wikijs  
  
|1- Network|[2- NodejsRedis](./02NodejsRedis)|[3- MariaDB](./03MariaDB)|[4- Wikijs](./04Wikijs)|[5- Apache](./05Apache)|  
|:---|:---|:---|:---|:---|   
|[6- Selinux](./06Selinux)|[7- UpdateWikijs](./07UpdateWikijs)|[8- Backup](./08Backup)|[9- GnomeShell](./09GnomeShell)|[10- Troubleshoots](./10Troubleshoots)|    
# 1. Network.  
## 1.1 Prerequisites.  
- VM WikiJs is a clone of TemplateVM. See  [TemplateVM-Installation ](../../TemplateVM/wiki/01Installation).  
- A DNS server is recommended. See  [Powerdns-Installation](../../PowerDNS/wiki/01Network).  
- A mail server is recommended. See [Mail-Installation](../../Mail/wiki/01Network).  
  
The status of selinux is 'permissive.  
`vi /etc/crontab`  
```  
@reboot root setenforce 0  
```  
The 2 subnets were created by pfsense.  
DNS:&nbsp;&nbsp;  `192.168.90.0/24`   
SERVER:&nbsp;&nbsp;  `192.168.60.0/24`  
If you are an apprentice, you can put all the servers in the same subnet.  
  
Uninstall msmtp if you are using a mail server.  
`dnf remove msmtp`  
  
## 1.2 Network configuration.  
This procedure is based on this example.  
wikijs server ip :&nbsp;&nbsp; `192.168.60.50`  
Gateway :&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `192.168.60.254`  
dns1 server ip :&nbsp;&nbsp;&nbsp;&nbsp; `192.168.90.41`  
Mail server ip :&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `192.168.60.41`  
Domain :&nbsp;&nbsp;&nbsp;&nbsp; `ol26modk.com`  
Servers name:  
`wikijs.ol26modk.com`  
`dns1.ol26modk.com`  
`mail.ol26modk.com`  
  
`vi /etc/hostname`  
```  
wikijs  
```  
Au prompt vous aurez : `<username>@wikijs`.  
  
This file is consulted before access to the Internet.  
`vi /etc/hosts`  
```  
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4  
192.168.60.50  wikijs.ol26modk.com  wikijs  
```  
`vi /etc/sysconfig/network`  
```  
 # Created by anaconda  
# # Created by anaconda  
 networking=yes  
 HOSTNAME=wikijs.ol26modk.com  
```  
`vi /etc/sysconfig/network-scripts/ifcfg-eth0`  
Put a “#” in front of the line to deactivate the dhcp and  
remove the “#” for the static IP.  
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
Do not forget to change the mac address of the network card.  
  
Reset the network card.  
`ifconfig eth0 0.0.0.0`  
`systemctl restart NetworkManager`  
`ifconfig`  
  
Update :  
`dnf  update`  
## 1.3 Firewall.  
  Take over the rules of the TemplateVM firewall.  
  See [Firewall Configuration](../../TemplateVM/wiki/03Firewall).  
  Add the rules.  
  ```  
  ufw allow 'WWW Full'  
  ufw allow OUT 'WWW Full'  
   ```  
 `ufw status verbose`  
```  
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
Restart Wikijs server.  
`reboot` or `init6`  