Pisces meta data is contained in the following database tables and views.


## view of SeriesCatalog and SeriesProperties combined (view_seriescatalog)

AS select `a`.`id` AS `id`,`a`.`parentid` AS `parentid`,`a`.`isfolder` AS `isfolder`,`a`.`sortorder` AS `sortorder`,`a`.`iconname` AS `iconname`,`a`.`name` AS `name`,`a`.`siteid` AS `siteid`,`a`.`units` AS `units`,`a`.`timeinterval` AS `timeinterval`,`a`.`parameter` AS `parameter`,`a`.`tablename` AS `tablename`,`a`.`provider` AS `provider`,`a`.`connectionstring` AS `connectionstring`,`a`.`expression` AS `expression`,`a`.`notes` AS `notes`,`a`.`enabled` AS `enabled`,(case when ((`a`.`provider` = 'HydrometDailySeries') and (`a`.`connectionstring` like 'server=GreatPlains%')) then 'GreatPlains' when ((`a`.`provider` = 'HDBSeries') and (`a`.`connectionstring` like 'server=LCHDB2%')) then 'LCHDB2' when ((`a`.`provider` = 'HDBSeries') and (`a`.`connectionstring` like 'server=UCHDB2%')) then 'UCHDB2' when ((`a`.`provider` = 'HydrometDailySeries') and (`a`.`connectionstring` like 'server=PN;%')) then 'PN' else '' end) AS `server`,`b`.`value` AS `t1`,`c`.`value` AS `t2`,`d`.`value` AS `count` from (((`timeseries`.`seriescatalog` `a` left join `timeseries`.`seriesproperties` `b` on(((`b`.`seriesid` = `a`.`id`) and (`b`.`name` = 't1')))) left join `timeseries`.`seriesproperties` `c` on(((`c`.`seriesid` = `a`.`id`) and (`c`.`name` = 't2')))) left join `timeseries`.`seriesproperties` `d` on(((`d`.`seriesid` = `a`.`id`) and (`d`.`name` = 'count'))));



|column name |description |
|-----------|------------|
|id	|Primary key (integer)|
|parentid |	SiteDataTypeID of containing folder|
|isfolder |	When true this row represents a folder not a series|
|sortorder |	Sort order within a folder for user interface|
|iconname |	Use to render an icon based on the source of data|
|name	|Display Name and name for equations referencing this Series/row|
|siteid|	Reference to site/location information|
|units|	Units of measurement such as: feet,cfs, or acre-feet|
|timeinterval|	One of : (Instant, Daily, Monthly)|
|parameter|	Description for data such as: daily average flow|
|tablename|	Unique database table name for this Series/row|
|provider|	Name of a class derived from Reclamation.TimeSeries.Series (or Series)|
|connectionstring|	Provider specific connection information such as a path to an excel file, sheet name, or specific parameter code |
expression|	Equation expression for computed series|
notes|	User notes|
|enabled|	Used to active or deactive calculations and presentation of data|
|server| source database server|
|t1| beginning date/time of series|
|t2| endinning date/time of series|
|count| number of data points in this series|


## SiteCatalog table

The sitecatalog table is used to describe a point where timeseries data is collected.

|column name | description|
|-----------|------------|
|siteid | identifier for the site example: LakeMead|
|description | description for this site location|
|state| state code i.e. ID = Idaho|
|latitude| latitude of site|
|longitude| longitude of site|
|elevation|  elevation of the site (in units of vertical datum description) |
|timezone| full name example: US/Pacific|
|install | date site was installed|
|horizontal_datum | datum description for lat/long. Example: (WGS84)|
|vertical_datum| description of vertical datum for the site. example(NGVD29)|
|vertical accuracy| accuracy of elevation|
|elevation_method | method used to determine elevation|
|tz_offset| optional hours -08:00 |
|active_flag  | site is currently being used T/F  default T if blank|
|responsibility | maintenance responsibility|
|agency_region | grouping by organization regions|


## SeriesCatalog Table

The SeriesCatalog table is a list of all Series in the database along with properties such as units, parameter, name, and the name of a separate table that stores the time Series data.

Each Series data is stored in a separate table.  A table named ‘SeriesCatalog’ is a listing of these tables and each column of the SeriesCatalog maps to properties of Series such as database table names, units of measure, and parameter name for each table. 

|column name | description|
|-----------|------------|
|id	|Primary key (integer)|
|parentid *|	id of containing folder|
|isfolder *|	When true this row represents a folder not a series|
|sortorder *|	Sort order within a folder for user interface|
|iconname *|	Use to render an icon based on the source of data|
|name	|Display Name and name for equations referencing this Series/row|
|siteid|	Reference to site/location information|
|units|	Units of measurement such as: feet,cfs, or acre-feet|
|timeinterval|	One of : (Instant, Daily, Monthly)|
|parameter|	Description for data such as: daily average flow|
|tablename|	Unique database table name for this Series/row|
|provider|	Name of a class derived from Reclamation.TimeSeries.Series (or Series)|
|connectionstring|	Provider specific connection information such as a path to an excel file, sheet name, or specific parameter code |
expression|	Equation expression for computed series|
notes|	User notes|
|enabled|	Used to active or deactivate calculations and presentation of data|


![schema for pisces database](https://raw.githubusercontent.com/usbr/Pisces/master/Pisces_open/images/schema.png)


## SeriesProperties Table

The seriesproperties table is used to store series specific information.  This is supplemental or additional data to the seriescatalog.  For example the period of record information is stored as properties t1,t2,count.  Where t1 is the date of the first record, t2 is the data of the last record, and count is the total number of records in a series.

|column name | description|
|-----------|------------|
|id	|Primary key (integer)|
|seriesid| link to seriescatalog id|
|name| property name|
|value|property value|

## ParameterCatalog table

The parameter catalog table is used to describe the parameters. The ID and timeinterval are linked to seriescatalog parameter, and timeinterval

|column name | description|
|-----------|------------|
|id	|parameterID|
|timeinterval| Daily, Irregular, Monthly, etc.|
|units| acre-feet, cfs, 1000 af, etc..|
|statistic|Avg,Sum,Inst,Max,Min, etc..|
|name|description|



Here is the SQLite command to create seriescatalog. 

```sql
CREATE TABLE seriescatalog  (  id int not null primary key , parentid int not null default 0,  isfolder smallint not null default 0,  sortorder int not null default 0, iconname  nvarchar(100)  not null default '', name  nvarchar(200)  not null default '', siteid  nvarchar(2600)  not null default '', units  nvarchar(100)  not null default '', timeinterval  nvarchar(100)  not null default 'irregular', parameter  nvarchar(100)  not null default '', tablename  nvarchar(128)  not null default '', provider  nvarchar(200)  not null default '',  connectionstring  nvarchar(2600)  not null default '',  expression  nvarchar(2048)  not null default '',  notes  nvarchar(2048)  not null default '',  enabled smallint not null default 1  );
```

For individual series/variables the command is like this:
```sql
CREATE TABLE instant_karl_fb( datetime DateTime primary key, value float, flag  nvarchar(50)  );
INSERT INTO instant_karl_fb VALUES('2013-01-01 00:00:00',1.0,'');
INSERT INTO instant_karl_fb VALUES('2013-01-02 00:00:00',2.0,'');
INSERT INTO instant_karl_fb VALUES('2013-01-03 00:00:00',3.0,'');
INSERT INTO instant_karl_fb VALUES('2013-01-04 00:00:00',4.0,''); 
```


Or for more efficient, limited to one second in the time stamp it looks like this:


```sql
CREATE TABLE piscesinfo ( name   nvarchar(255)  not null primary key,  value  nvarchar(1024)  not null default ''  );
INSERT INTO piscesinfo VALUES('FileVersion',2);
INSERT INTO piscesinfo VALUES('LookupOption','SeriesName');
INSERT INTO piscesinfo VALUES('UnixDateTime','True');

CREATE TABLE test_series( datetime DateTime primary key, value float, flag  nvarchar(50)  );
INSERT INTO test_series VALUES(1423785600,0.0,'');
INSERT INTO test_series VALUES(1423872000,1.0,'');
INSERT INTO test_series VALUES(1423958400,2.0,'');
INSERT INTO test_series VALUES(1424044800,3.0,'');
INSERT INTO test_series VALUES(1424131200,4.0,'');
 ```
