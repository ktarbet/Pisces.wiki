
### calculation scenarios

Data can be imported in near real-time or edited with tools.  During the import dependent calculations are updated with the proper time ranges. Dependencies are not considered for the current day.

scenario|dependency logic
---|---
real-time import batch jobs |  compute daily dependencies when previous days data arrives 
editing    | optionally check for dependencies
daily data batch job | always check for dependencies


The following tables lists the primary scenarios for editing or importing time series data.  These are all based on the HydrometServer program.  This core functionality is also in the [Pisces](https://github.com/usbr/Pisces/tree/master/PiscesUI) user interface.

input|output|use case| description|adjustment
---|----- |----|---|---
instant/daily|daily | HydrometServer --calculate-daily | data may be manually entered only twice a week so gaps may occur|  use DaysBack =10 (in series properties) to 'see' the new daily data
instant/daily | instant/daily|editor tool  | re-compute selected data |  no adjustment- user picks dates in UI
instant|instant| real-time data flow HydrometServer --import="*.txt" --computeDependencies | compute streamflow using rating tables | no adjustment use dates of incoming data
instant|daily  | real-time data flow HydrometServer --import="*.txt" --computeDependencies  --computeDailyOnMidnight| compute daily values when midnight data arrives | Adjust daily as needed
