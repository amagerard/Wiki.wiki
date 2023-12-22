[Almalinux](../../TemplateVM/wiki/home)  
  
[Return to the list of wikis](./home)  
  
### Almalinux/Xwiki  
  
|1- Network|[2- Java](./102Java)|[3- Tomcat](./103Tomcat)|[4- Mariadb](./104Mariadb)|[5- Xwiki](./105Xwiki)|  
|:---|:---|:---|:---|:---|  
|[6- Apache](./106Apache)|[7- selinux](./107selinux)|[8- GnomeShell](./108GnomeShell)|[9 Troubleshoots](./109Troubleshoots)| |  
# 1. Network.  
## 1.1 Prerequisites.  
- VM Xwiki is a clone of TemplateVM. See  [TemplateVM-Installation ](../../TemplateVM/wiki/01Installation).  
- A DNS server is recommended. See  [Powerdns-Installation](../../PowerDNS/wiki/01Network).  
- A mail server is recommended. See [Mail-Installation](../../Mail/wiki/01Network).  
  
Xwiki imposes prerequisites:  
December 19, 2023  
`https://www.xwiki.org/xwiki/bin/view/ReleaseNotes/Data/XWiki/15.10.1/`  
- mariadb 11.2.2  
- Tomcat 9.0.84  
- java-21-openjdk  
- mariadb-java-client-3.3.1.jar  
  
The status of selinux is 'permissive.  
`vi /etc/crontab`  
```  
@reboot root setenforce 0  
```  
The 2 subnets `192.168.90.0/24` and `192.168.60.0/24`  
were created by pfsense.  
If you are an apprentice, you can put all the servers in the same subnet.  
  
Uninstall msmtp if you are using a mail server.  
`dnf remove msmtp`  
  
## 1.2 Network Setup.  
This procedure is based on this example.  
IP xwiki:&nbsp;&nbsp;&nbsp;&nbsp; `192.168.60.44/24`  
Gateway :&nbsp;&nbsp; `192.168.60.254`  
Ip dns1 :&nbsp;&nbsp;&nbsp;&nbsp; `192.168.90.41/24`  
Ip mail :&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `192.168.60.41/24`  
Domain :&nbsp;&nbsp;&nbsp;&nbsp; `ol26modk.com`  
Names Server:  
`xwiki.ol26modk.com`  
`dns1.ol26modk.com`  
`mail.ol26modk.com`  
  
`vi /etc/hostname`  
```  
xwiki  
```  
Au prompt vous aurez : `<username>@xwiki`.  
  
This file is consulted before access to the Internet.  
`vi /etc/hosts`  
```  
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4  
192.168.60.44  xwiki.ol26modk.com  xwiki  
```  
`vi /etc/sysconfig/network`  
```  
 # Created by anaconda  
# # Created by anaconda  
 networking=yes  
 HOSTNAME=xwiki.ol26modk.com  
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
IPADDR=192.168.60.44  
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
  ufw allow 8080/tcp  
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
8080/tcp                   ALLOW IN    Anywhere  
  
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
