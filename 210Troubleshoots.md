[HOME](../../TemplateVM/wiki/home)  
  
[Return to the list of wikis](./home)  
### Redhat10/WikijsV3  
|[1- Network](./201Network)|[2- Nodejs](./202Nodejs)|[3- PostgreSQL](./203PostgreSQL)|[4- Wikijs](./204Wikijs)|[5- Nginx](./205Nginx)|  
|:---|:---|:---|:---|:---|  
|[6- Selinux](./206Selinux)|[7- UpdateWikijs](./207UpdateWikijs)|[8- Backup](./208Backup)|[9- GnomeShell](./209GnomeShell)|10- Troubleshoots|  
  
  
  
# 10. Troubleshoots.  
  
  
## December 14,2026.  
  
```  
Postgresql  18  
nginx  1.26.3-16  
nodejs  26  
wikijs  3.9.0  
```  
  
  
New installation completed on December 13, 2026.  
Import from version 2 to version 3 has been performed.  
  
During the first editing session, Markdown remains in "read-only" mode for the duration  
of the first three keystrokes.  
  
Administration Area.  
- Themes.  
Code Injection  
CSS Override.  
```  
/* Hide Monaco's "Cannot edit in read-only editor" tooltip */  
.monaco-editor .monaco-editor-overlaymessage {  
  display: none !important;  
}  
```  
Apply.  
