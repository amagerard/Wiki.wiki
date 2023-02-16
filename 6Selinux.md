  
[Almalinux](../../TemplateVM/wiki/home)  
### Almalinux/WikiJs  
  
|[1- Reseau](./1Reseau)|[2- NodejsRedis](./2NodejsRedis)|[3- MariaDB](./3MariaDB)|[4- Wikijs](./4Wikijs)|[5- Apache](./5Apache)|  
|:---|:---|:---|:---|:---|   
|6- Selinux|[7- UpdateWikijs](./7UpdateWikijs)|[8- Sauvegarde](./8Sauvegarde)|[9- GnomeShell](./9GnomeShell)|  
  
# 6. Selinux.  
  
Voir [TemplateVM/selinux](../../TemplateVM/wiki/selinux). Chapitre 4.2.  
## 6.1 Activer selinux.  
`vi /etc/crontab`  
```  
#@reboot root setenforce 0  
```  
Arrêt des services au demarrage.  
`systemctl disable httpd`  
`systemctl disable mariadb`  
`systemctl disable wikijs`  
  
Vérifier que setroubleshoot est bien present.  
`rpm -qa| grep setroubleshoot`  
Si pas présent, il faudra l'installer.  
`dnf install setroubleshoot`  
  
Redémarrer la machine.  
`reboot` ou `init 6`  
  
## 6.2 Correction des alertes.  
  
Ouvrir une console  en root.  
`journalctl -f`  
  
Ouvrir une autre console en root.  
  
1-Démarrer un par un chaque service et visualiser ce qu'affiche `journalctl -f`.  
Le journal affiche les erreurs selinux et propose une ou des solutions.  
`systemctl enable --now <service>`  
`systemctl status <service>`  
Redemarrer autant de fois le service jusqu'à ne plus avoir de messages d'alertes selinux.  
  
2- Aller sur l 'interface web de  wikijs pour ouvrir une session.  
Visualiser le journal qui affichera les erreurs selinux et vous proposera une solution.  
  
  
Après avoir corrigé toutes les alertes selinux.  
Vérifier les services.  
  
`systemctl enable --now mariadb`  
`systemctl status mariadb`  
`systemctl enable --now  httpd`  
`systemctl status httpd`  
`systemctl enable --now  wikijs`  
`systemctl status wikijs`  
  
Pour terminer, redemarrer le serveur.  
`reboot` ou `init 6`  
