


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



