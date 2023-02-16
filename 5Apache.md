  
[Almalinux](../../TemplateVM/wiki/home)  
### Almalinux/WikiJs  
  
|[1- Reseau](./1Reseau)|[2- NodejsRedis](./2NodejsRedis)|[3- MariaDB](./3MariaDB)|[4- Wikijs](./4Wikijs)|5- Apache|  
|:---|:---|:---|:---|:---|  
|[6- Selinux](./6Selinux)|[7- UpdateWikijs](./7UpdateWikijs)|[8- Sauvegarde](./8Sauvegarde)|[9- GnomeShell](./9GnomeShell)|  
  
# 5. Apache(s)  
  
## 5.1 Installation.  
`dnf install httpd`  
`dnf install httpd mod_ssl`  
## 5.2 Certificats.  
Vous avez besoin de créer un certificat auto-signé RSA.  
```vim  
/etc/ssl/certs/wikijs.crt  
/etc/ssl/private/wikijs.key  
/etc/ssl/certs/CA.crt  
```  
Voir [Certificats auto-signés ](../../TemplateVM/wiki/Certificats)  
  
## 5.3 Configuration personnalisée.  
- Dossier de configuration des sites.  
`mkdir /etc/httpd/sites-available`  
- Dossier des sites pris en compte par apache.  
`mkdir /etc/httpd/sites-enable`  
- Déplacement du fichier par défaut ssl.conf  
`mv /etc/httpd/conf.d/ssl.conf /etc/httpd/sites-available`  
- Configuration de httpd.conf  
`vi /etc/httpd/conf/httpd.conf`  
Ajouter "Listen 443" après "Listen 80".  
```vim  
listen 80  
listen 443  
```  
Ajouter à la fin du fichier.  
```vim  
Include /etc/httpd/sites-enable  
```  
## 5.4 Configuration wikijs.  
vi /etc/httpd/sites-available/wikijs.conf  
```vim  
# Virtualhost écoutant sur le port 80  
<VirtualHost *:80>  
## Nom du serveur auquel le vhost doit repondre  
ServerName wikijs.ol26modk.com  
## redirection vers https  
redirect permanent  /  https://wikijs.ol26modk.com/  
</VirtualHost>  
  
<VirtualHost *:443>  
## Nom du serveur auquel le vhost doit repondre  
ServerName wikijs.ol26modk.com  
## mail du webmaster  
ServerAdmin support@ol26modk.com  
## racine de fichiers des sites  
DocumentRoot /opt/wikijs/  
  
DirectoryIndex index.php index.htm index.html  
  
# les fichiers logs pour apache  
CustomLog "/var/log/httpd/wikijs-access_log" combined  
ErrorLog  "/var/log/httpd/wikijs-error_log"  
  
# securité la plus forte  
SSLProtocol all -SSLv2 -SSLv3  
SSLCipherSuite HIGH:MEDIUM:!aNULL:!MD5:!SEED:!IDEA:!RC4  
SSLHonorCipherOrder on  
  
# dossiers ou se trouvent  vos certificats  
# /etc/ssl liens vers /etc/pki/tls/  
SSLCertificateFile         /etc/ssl/certs/wikijs.crt  
SSLCertificateKeyFile     /etc/ssl/private/wikijs.key  
#SSLCertificateChainFile     
SSLCACertificateFile     /etc/ssl/certs/CA.crt  
  
ProxyRequests off  
ProxyPass / http://127.0.0.1:3000/  
ProxyPassReverse / http://127.0.0.1:3000/  
</VirtualHost>  
```  
  
Création du lien du wikijs.conf dans le dossier sites-enable.  
`ln -s /etc/httpd/sites-available/wikijs.conf /etc/httpd/sites-enable/wikijs.conf`  
  
## 5.5 Parefeu.  
Ajout d'une règle.  
`ufw deny 3000 /tcp`  
`ufw reload`  
`ufw status verbose`  
```  
To                         Action      From  
--                         ------      ----  
22                         ALLOW IN    192.168.20.0/29  
80,443/tcp (WWW Full)      ALLOW IN    Anywhere  
3000                       DENY IN     Anywhere  
  
80,443/tcp (WWW Full)      ALLOW OUT   Anywhere  
25/tcp (SMTP)              ALLOW OUT   Anywhere  
53 (DNS)                   ALLOW OUT   Anywhere  
67,68/udp (DHCP)           ALLOW OUT   Anywhere  
123/udp (NTP2)             ALLOW OUT   Anywhere  
465/tcp (SMTP SSL)         ALLOW OUT   Anywhere  
587/tcp (SMTP TLS)         ALLOW OUT   Anywhere  
993/tcp (IMAP SSL)         ALLOW OUT   Anywhere  
143/tcp (IMAP TLS)         ALLOW OUT   Anywhere  
```  
## 5.6 Démarrer apache.  
`systemctl enable --now httpd`  
`systemctl status httpd`  
Ouvrir une session `http://wikijs.ol26modk.com` à partir d'une machine distante.  
Vous ne pourrez plus  ouvrir de session à distance `http://wikijs.ol26modk.com:3000`  
