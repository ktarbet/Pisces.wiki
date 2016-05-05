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

Start Database (normal way)

`c:\utils\mysql\bin\mysqld --console `

Download Database backup


