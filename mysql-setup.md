### Linux

yum install mysql mysqld


### Windows  (Zip File method) -- for development on local computer

download zip file here: http://dev.mysql.com/downloads/mysql/

Install in c:\utils\mysql

edit c:\utils\mysql\my.ini

```
 [mysqld]

basedir=c:/utils/mysql
datadir=c:/utils/mysql/data 
# port = .....
# server_id = .....
sql_mode=NO_ENGINE_SUBSTITUTION,STRICT_TRANS_TABLES 
```

Initialize database

```c:\utils\mysql\bin\mysqld --initialize```

Start Database (safe mode no password checking)

`c:\utils\mysql\bin\mysqld --console --skip-grant-tables`

set the root password to mysql
`C:\utils\mysql>.\bin\mysql -u root  `

`mysql> use mysql`

`mysql> select user,host from user`
    
```+-----------+-----------+
| user      | host      |
+-----------+-----------+
| ktarbet   | %         |    
| web_user  | %         |
| mysql.sys | localhost |
| root      | localhost 
+-----------+-----------+
```

`mysql>UPDATE  USER SET authentication_string=PASSWORD('nice password') WHERE USER='root'  `

Note: in some versions of mysql use password instead of authentication_string

Start Database (normal way)

`c:\utils\mysql\bin\mysqld --console `

Download Database backup (timeseries.zip) on the following page

https://github.com/usbr/Pisces/releases

Unzip timeseries.zip and restore database

`c:\utils\mysql\bin\mysql -u root  < timeseries.sql `

Notes on Security

use an account like app_user for apps that only need read only access.  And of course set the appropriate permissions for the app_user (or other accounts)


