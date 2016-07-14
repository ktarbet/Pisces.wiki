
### calculation scenarios

Data can be imported in near real-time or edited with tools.  If data is imported dependent calculations are updated with the proper time ranges. If the data is withing the current day no dependencies are considered.

scenario|dependency logic
---|---
real-time import batch jobs | look for midnight values before computing daily dependencies
editing    | check for dependencies
daily data batch job | check for dependencies


The following tables lists the primary scenarios for editing or importing time series data.  These are all based on the HydrometServer program.  This core functionality is also in the [Pisces](https://github.com/usbr/Pisces/tree/master/PiscesUI) user interface.

input|output|use case| description|adjustment
---|----- |----|---|---
instant/daily|daily | HydrometServer --calculate-daily | data may be manually entered only twice a week so gaps may occur|  use DaysBack =10 (in series properties) to 'see' the new daily data
instant/daily | instant/daily|editor tool  | re-compute selected data |  no adjustment- user picks dates in UI
instant|instant| real-time data flow HydrometServer --import="*.txt" --computeDependencies | compute streamflow using rating tables | no adjustment use dates of incoming data
instant|daily  | real-time data flow HydrometServer --import="*.txt" --computeDependencies  --computeDailyOnMidnight| compute daily values when midnight data arrives | no adjustment. use the days involved
