[HOME](../../TemplateVM/wiki/home)  
  
[Return to the list of wikis](./home)  
  
### RedHat10/WikijsV3  
|[1- Network](./201Network)|[2- Nodejs](./202Nodejs)|3- PostgreSQL|[4- Wikijs](./204Wikijs)|[5- Nginx](./205Nginx)|  
|:---|:---|:---|:---|:---|  
|[6- Selinux](./206Selinux)|[7- UpdateWikijs](./207UpdateWikijs)|[8- Backup](./208Backup)|[9- GnomeShell](./209GnomeShell)|[10 Troubleshoots](./210Troubleshoots)|  
  
  
# 3. PostgreSQL.  
  
## 3.1 Installation.  
  
`https://www.stephane-robert.info/en/docs/databases/relational/postgresql/installation/`  
  
It is the version PostgreSQL 18.  
  
Install the repository configuration package for RHEL 10.  
`dnf install -y https://download.postgresql.org/pub/repos/yum/reporpms/EL-10-x86_64/pgdg-redhat-repo-latest.noarch.rpm`  
  
To avoid any package conflicts with the version included in RHEL 10, disable the default module.  
`dnf -qy module disable postgresql`  
  
Install the server as well as the client tools.  
`dnf install -y postgresql18-server postgresql18 postgresql18-contrib`  
  
PostgreSQL doesn't use a root superuser by default.  
Its default superuser is postgres.  
  
Init postgresql.  
`/usr/pgsql-18/bin/postgresql-18-setup initdb`  
  
Enable postgresql service.  
`systemctl enable --now  postgresql-18`  
  
Quick Ways to Connect Without a Password.  
`sudo -u postgres psql`  
`exit` to quit.  
  
  
## 3.2 Create wikijs database.  
`sudo -u postgres psql`  
  
```  
CREATE USER wikijs WITH PASSWORD '641fqAB4d';  
CREATE DATABASE wikijs OWNER wikijs;  
\c wikijs  
  
CREATE EXTENSION IF NOT EXISTS ltree;  
CREATE EXTENSION IF NOT EXISTS pg_trgm;  
  
CREATE SCHEMA IF NOT EXISTS wiki;  
ALTER EXTENSION ltree SET SCHEMA wiki;  
ALTER EXTENSION pg_trgm SET SCHEMA wiki;  
  
GRANT ALL PRIVILEGES ON SCHEMA wiki TO wikijs;  
GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA wiki TO wikijs;  
GRANT ALL PRIVILEGES ON ALL SEQUENCES IN SCHEMA wiki TO wikijs;  
ALTER DEFAULT PRIVILEGES IN SCHEMA wiki GRANT ALL ON TABLES TO wikijs;  
ALTER DEFAULT PRIVILEGES IN SCHEMA wiki GRANT ALL ON SEQUENCES TO wikijs;  
  
\q  
  
```  
  
## 3.4 Delete wikijs database.  
  
`sudo -u postgres psql`  
```  
\c wiki  
DROP SCHEMA IF EXISTS wiki CASCADE;  
\c postgres  
DROP DATABASE IF EXISTS wikijs;  
DROP USER IF EXISTS wikijs;  
```  
`systemctl stop postgresql-18`  
`systemctl start  postgresql-18`  
  
## 3.3 Useful command.  
  
Modify postgres password:  
```  
sudo -u postgres psql  
\password postgres  
```  
Useful command un psql.  
```  
• \dt: lists the tables visible in your search_path (often 'public').  
• \dt+: displays tables along with their size and description.  
• \dt *.*: displays tables from all schemas.  
• \d table_name: displays the columns, data types, and constraints of a specific table.  
• \c database_name: switches to a different database before listing the tables.  
```  
Line command for displaying users.  
Example :  
The wikijs database has been created.  
Email: `teacher@ol26modk.com`  
Name: `Administrator`  
  
```  
sudo -u postgres psql  
SELECT datname FROM pg_database;  
\dn  
\c wikijs  
SELECT format('SET search_path TO %I;', table_schema) FROM information_schema.tables WHERE table_name = 'users' \gexec  
  
\dt  
select auth  from users where email = 'teacher@ol26modk.com';  
select auth  from users where name = 'Administrator';  
```  
