
## SeriesCatalog Table

The SeriesCatalog table is a list of all Series in the database along with properties such as units, parameter, name, and the name of a separate table that stores the time Series data.

Each Series data is stored in a separate table.  A table named ‘SeriesCatalog’ is a listing of these tables and each column of the SeriesCatalog maps to properties of Series such as database table names, units of measure, and parameter name for each table. 

|column name | description|
|-----------|------------|
|id	|Primary key (integer)|
|ParentID *|	SiteDataTypeID of containing folder|
|IsFolder *|	When true this row represents a folder not a series|
|SortOrder *|	Sort order within a folder for user interface|
|iconname *|	Use to render an icon based on the source of data|
|Name	|Display Name and name for equations referencing this Series/row|
|SiteID|	Reference to site/location information|
|Units|	Units of measurement such as: feet,cfs, or acre-feet|
|TimeInterval|	One of : (Instant, Daily, Monthly)|
|Parameter|	Description for data such as: daily average flow|
|TableName|	Unique database table name for this Series/row|
|Provider|	Name of a class derived from Reclamation.TimeSeries.Series (or Series)|
|ConnectionString|	Provider specific connection information such as a path to an excel file, sheet name, or specific parameter code |
Expression|	Equation expression for computed series|
Notes|	User notes|
Enabled|	Used to active or deactive calculations and presentation of data|


![schema for pisces database](https://github.com/usbr/Pisces/tree/master/Pisces_open/images/schema.png)

