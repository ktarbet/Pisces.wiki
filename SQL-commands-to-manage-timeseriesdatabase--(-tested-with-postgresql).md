
## set readonly permissions to all tables

```sql
GRANT SELECT ON ALL TABLES IN SCHEMA hydromet TO grp_readonly;
```

## Set siteid 
This is based on splitting tablename (taking second component). For example extract 'siteid' from daily_siteid_flow

```sql
update seriescatalog set siteid = split_part(tablename,'_',2) where siteid='' 
    and isfolder =0 and position('_' in tablename) >2

```

## set parameter

```sql
update seriescatalog set parameter= split_part(tablename,'_',3) where parameter='' 
    and isfolder =0 and position('_' in tablename) >2

```

## select series that are not listed in the sitecatalog with type='agrimet'

```sql
select siteid,parameter from seriescatalog 
 WHERE isfolder=0 and siteid  in ( select siteid from sitecatalog where type <>'agrimet')

```
## create Common Table Expression (recursive ) to display the tree structure

```sql
WITH Recursive tree (id,parentid,name,isfolder,tablename,depth,ppath,id_path,cycle) AS (
select sc.id,sc.parentid,(sc.name||'')::varchar,sc.isfolder,sc.tablename,0,
        ARRAY[(sc.name||'')::varchar]::varchar[],ARRAY[sc.id], false
          from seriescatalog sc
           where  sc.name ='hydromet' and isfolder =1
  union ALL
select sc.id,sc.parentid,sc.name,sc.isfolder, sc.tablename, t.depth+1,
      array_append(t.ppath ,sc.name::varchar(200)) ,t.id_path || sc.id, sc.id = ANY(t.id_path)
      from seriescatalog sc, tree t
      where sc.parentid = t.id and not cycle
    )
    --select distinct depth from tree;
    select  *, id= any(id_path) from tree where isfolder = 0 order by depth desc --      limit 12000;

```


## generate postgres commands to change data type from 'double precision' to 'real' (from 4 byte too 8 byte storage)

```sql
select B.parameter, table_schema, table_name,column_name,data_type

,'alter table '|| table_name|| ' alter column value TYPE real ;'  as sql
FROM information_schema.columns A left outer join seriescatalog B on B.tablename = A.TAble_name 
where table_schema = 'hydromet'
and column_name = 'value'
and data_type = 'double precision'
and B.parameter in ('batvolt','lenerr','power','msglen','timeerr','parity','battery')
--and parameter is null
--and table_name like '%anto_ch'
-- parameter = 'hj'
--and parameter = 'parity'

```


## find orphan tables (defined in PostgreSQL, but not in the Pisces seriescatalog) 

```sql

SELECT table_schema,table_name, tablename
FROM information_schema.tables A LEFT join seriescatalog S on A.table_name = s.tablename
where
table_schema = 'hydromet'
and table_type = 'BASE TABLE'
and ( table_name like 'instant_%' or table_name like 'daily_%')  
and s.tablename is null
ORDER BY table_schema,table_name;

```


## find parameters not defined in parametercatalog (but used in alarms)

```sql

select siteid,"parameter", ( select name from parametercatalog P where P.id=A.parameter and P.timeinterval ='Irregular' ) as name  
 from alarm_definition A 
 order by name 


```


## find tables that are using the most space

```sql

--select pg_database_size('timeseries')/1024.0/1024.0/1024.0

SELECT
  schema_name,
  relname,
  pg_size_pretty(table_size) AS size,
  table_size
FROM (
       SELECT
         pg_catalog.pg_namespace.nspname           AS schema_name,
         relname,
         pg_relation_size(pg_catalog.pg_class.oid) AS table_size

       FROM pg_catalog.pg_class
         JOIN pg_catalog.pg_namespace ON relnamespace = pg_catalog.pg_namespace.oid
     ) t
WHERE schema_name ='hydromet'
and relname like 'instant_%'
ORDER BY table_size DESC;
```


