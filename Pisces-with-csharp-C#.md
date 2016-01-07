# Writing code to manage a Pisces Database

All the operations that you perform using the Pisces user interface can be done with .net code.  For managing a large number of series -- writing code is the way to go. 

## Connect to a Database

The database connection is specific to your favorite database. But don't worry  -- the rest of your code is the same regardless of what database you use.  Pisces is setup to work with mysql, postgresql, sqlite, or sqlserver.  Below are examples for each database.

Sqlite  http://www.sqlite.org  (Pisces default for working on a local file based database)

var filename = @"c:\data\mydb.pdf";
var server = SQLiteServer(filename);

Postgresql

var connectionString = "Server=127.0.0.1;Database=bigdata;User id=npgsql_tests;password=1234;";
var server = PostgreSQL.GetPostgresServer(connectionString );





