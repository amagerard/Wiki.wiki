[Almalinux](../../TemplateVM/wiki/home)  
  
[Return to the list of wikis](./home)  
  
### Almalinux/Xwiki  
  
|[1- Network](./101Network)|[2- Java](./102Java)|[3- Tomcat](./103Tomcat)|[4- Mariadb](./104Mariadb)|5- Xwiki|  
|:---|:---|:---|:---|:---|  
|[6- Apache](./106Apache)|[7- selinux](./107selinux)|[8- GnomeShell](./108GnomeShell)|[9 Troubleshoots](./109Troubleshoots)| |  
# 5. Xwiki  
## 5.1 Download and configure xwiki.  
`su - tomcat`  
`wget -P /opt/tomcat https://nexus.xwiki.org/nexus/content/groups/public/org/xwiki/platform/xwiki-platform-distribution-war/15.10.1/xwiki-platform-distribution-war-15.10.1.war`  
`mv /opt/tomcat/xwiki-platform-distribution-war-15.10.1.war /opt/tomcat/webapps/xwiki.war`  
  
`cp /opt/tomcat/webapps/xwiki/WEB-INF/hibernate.cfg.xml /opt/tomcat/webapps/xwiki/WEB-INF/hibernate.cfg.xml_ori`  
  
  
`vi /opt/tomcat/webapps/xwiki/WEB-INF/hibernate.cfg.xml`  
  
Do not write to the file (...arrow...).  
It's just information .  
  
Deselect Configuration for Default Database.  
It's MariaDB configuration.  
  
account: xwiki  
password: 641fqAB4d  
  
```  
  
 <!-- Configuration for the default database.  
 X --> X   (removing arrow before line below)  
<property name="hibernate.connection.url">jdbc:hsqldb:file:${environment.permanentDirectory}/database/xwiki_db;shutdown=true</property>  
    <property name="hibernate.connection.username">sa</property>  
    <property name="hibernate.connection.password"></property>  
    <property name="hibernate.connection.driver_class">org.hsqldb.jdbcDriver</property>  
  
    <property name="hibernate.connection.charSet">UTF-8</property>  
    <property name="hibernate.connection.useUnicode">true</property>  
    <property name="hibernate.connection.characterEncoding">utf8</property>  
  
    <mapping resource="xwiki.hbm.xml"/>  
    <mapping resource="feeds.hbm.xml"/>  
    <mapping resource="instance.hbm.xml"/>  
    <mapping resource="notification-filter-preferences.hbm.xml"/>  
    <mapping resource="mailsender.hbm.xml"/>  
--> (adding arrow before line below )  
 <!-- MySQL configuration.  
<!-- MariaDB configuration.  
--> (adding arrow before line below)  
    <property name="connection.url">jdbc:mariadb://localhost/xwiki?useSSL=false</property>  
    <property name="connection.username">xwiki</property>  
    <property name="connection.password">641fqAB4d</property>  
    <property name="connection.driver_class">org.mariadb.jdbc.Driver</property>  
    <!--     ( added arrow ! before the line below)  
    <property name="dbcp.poolPreparedStatements">true</property>  
    <property name="dbcp.maxOpenPreparedStatements">20</property>  
    -->  (adding arrow after line above)  
  
    <property name="connection.charSet">UTF-8</property>  
    <property name="connection.useUnicode">true</property>  
    <property name="characterEncoding">utf8</property>  
  
    <mapping resource="xwiki.hbm.xml"/>  
    <mapping resource="feeds.hbm.xml"/>  
    <mapping resource="instance.hbm.xml"/>  
    <mapping resource="notification-filter-preferences.hbm.xml"/>  
    <mapping resource="mailsender.hbm.xml"/>  
X --> X  (removing arrow after line above)  
```  
The hibernate.cfg.xml file is very important because if there is a syntax error like a forgotten arrow, your xwiki will not start.  
  
mariadb-java-client.jar is very important because if not present your xwiki will not start.  
  
`wget -P /opt/tomcat/webapps/xwiki/WEB-INF/lib/   https://repo1.maven.org/maven2/org/mariadb/jdbc/mariadb-java-client/3.3.1/mariadb-java-client-3.3.1.jar`  
  
`exit`  
  
`systemctl restart tomcat`  
  
First access to xwiki.  
`http://localhost:8080/xwiki`  ou `http://<Ip>:8080/xwiki`  
  
