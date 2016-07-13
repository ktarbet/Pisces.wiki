
### time adjustments

input-interval|output-interval| use case | purpose/example   | adjustment
---|----- | ---- | --- | ---
instant/daily|daily | HydrometServer --calculate-daily | data may be manually entered only twice a week so gaps may occur|  use DaysBack =10 (in series properties) to 'see' the new daily data
instant/daily | instant/daily|editor tool  | re-compute selected data |  no adjustment- user picks dates in UI
instant|instant| real-time data flow HydrometServer --import="*.txt" --computeDependencies | compute streamflow using rating tables | no adjustment use dates of incoming data
instant|daily  | real-time data flow HydrometServer --import="*.txt" --computeDependencies  --computeDailyOnMidnight| compute daily values when midnight data arrives | no adjustment. use the days involved


