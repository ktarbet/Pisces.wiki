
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

