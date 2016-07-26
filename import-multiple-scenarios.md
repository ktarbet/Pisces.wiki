### Tools Menu -- Hydrologic model import

This feature is used to import many scenarios using an excel spreadsheet, as meta-data, to define the details of multiple scenario data on disk. The spreadsheet includes naming conventions/mapping between the hydrologic model and Pisces database. The names used in Pisces map directly to river and reservoir simulation models.   This is useful to mange thousands of climate based time series data sets.

[Example Spreadsheet](https://github.com/usbr/Pisces/tree/master/PiscesTestData/data/Scenarios/InputScenarioConfig.xlsx?raw=true)

### Internal database technique for scenarios.
  
The seriescatalog stores each series in a database table named: 
```cs
s.Table.TableName = (externalSiteID +"_"+ scenarioName).ToLower();
```



![diagram showing model management files](https://github.com/usbr/pisces/wiki/images/model-management-tools.png)