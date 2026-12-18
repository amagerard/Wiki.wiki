[HOME](../../TemplateVM/wiki/home)  
  
[Return to the list of wikis](./home)  
  
### RedHat10/WikijsV3  
|[1- Network](./201Network)|[2- Nodejs](./202Nodejs)|[3- PostgreSQL](./203PostgreSQL)|[4- Wikijs](./204Wikijs)|[5- Nginx](./205Nginx)|  
|:---|:---|:---|:---|:---|  
|[6- Selinux](./206Selinux)|7- UpdateWikijs|[8- Backup](./208Backup)|[9- GnomeShell](./209GnomeShell)|[10 Troubleshoots](./210Troubleshoots)|  
# 7. Update wikijs.  
## 7.1 Update wikijsv3 .  
- Stop the wikijs service.  
`systemctl stop wikijs`  
- Login wikijs session.  
`su - wikijs`  
- Backup.  
`cp ./wiki/config.yml config.yml.bak`  
- Delete.  
`rm -rf ./wiki/*`  
- Download.  
`wget  https://github.com/requarks/wiki/releases/latest/download/wiki-js.tar.gz`  
- Extract.  
`tar xzf wiki-js.tar.gz -C ./wiki`  
`cd ./wiki/backend`  
`npm ci --omit=dev`  
cd ../..
- Restore.  
`cp config.yml.bak ./wiki/config.yml`  
- Delete.  
`rm wiki-js.tar.gz`  
- Exit session wikijs.  
`exit`  
- Start the wikijs servic.  
`systemctl start wikijs`  

Under the Administration Area.  
Extensions page, install any missing extensions that were previously installed.   
  
## 7.2 Update from v2 to v3 .  
  
__Warning__.  
__Wikijs V2 has the latest version 2.5.317 +__  
  
### 7.2.1 Create a full backup for the V3 export.  
  
  
Administrator account is the same wikijs V2 and V3.  
It might not be necessary, but I migrated my database using the same account.  
  
Desktop computer.  
Debian 13, Kde Plasma 6.3.6, Kde Frameworks 6.13.0.  
The browser is Chromium 156.0.8078.  
  
1- From your web browser.  
Access the Wiki.js v2 web page.  
  
Administration Area.  
Utilities.  
Export for Wiki.js 3.x.  
All the boxes are ticked.  
Download  as you want the `wikijs-20261213T163535041Z.wkbackup`  
  
2- From your web browser.  
Access the Wiki.js v3 web page.  
  
Configure your profile to be in the same country as your Wikijs database.  
  
Administration Area.  
- Locale.  
FETCH UPDATES.  
Active Locales.  
INSTALL your Country.  
Active Locales.  
Enable your country.  
Apply.  
Locale Settings.  
Primary Locale : select your country.  
Force Locale Prefix : enable.  
Apply.  
  
- Users  
Edit your User.  
Select your country for:  
-Timezone.  
-Date Format.  
-Time format.  
-Preferred Language for Communications.  
Save.  
  
- Users  
USER DEFAULT.  
Select your country for:  
-Default Timezone.  
-Default Date Format.  
-Default Time Format.  
Save.  
  
  
Logout  and Log in.  
  
Administration Area.  
At the right top.  
Select your country.  
  
  
- Utilities.  
Migration - Backup.  
Import from Wiki.js 2.x.  
Select Archive and choose `wikijs-20261213T163535041Z.wkbackup`  
START IMPORT.  
ClOSE.  
Maintenance  
Rerender All Pages.  
START RENDERING.  
CLOSE.  
  
Logout.  
  
Log in.  
Access the Wiki.js v3 web page.  
You are on the home page of your wikijs.  


