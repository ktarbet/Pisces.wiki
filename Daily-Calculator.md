
## Overview 

The Daily Calculator computes daily data from real-time data and other daily Data. For example the maximum daily temperature can be computed by using the [DailyMax](https://github.com/usbr/Pisces/wiki/math#list-of-pisces-functions) function that finds the maximum of real-time data throughout the day.  Another example is the [Evapotranspiration ASCE ](https://github.com/usbr/Pisces/wiki/math#list-of-pisces-functions) function that computes a daily values based on daily inputs.

The Daily Calculator feature is implemented in the command line program by [HydrometServer](https://github.com/usbr/Pisces/wiki/hydromet-server). 

## Example Usage:

HydrometServer.exe --calculate-daily --property-filter=program:hydromet

In this example above daily calculations are performed for all series in the database with key:value of 'program:hydromet' -- as shown in the Pisces properties image below.

![key value in properties](https://github.com/usbr/pisces/wiki/images/properties_properties.png)


## Design Notes

### time adjustments

input-interval|output-interval| use case | purpose/example   | adjustment
---|----- | ---- | --- | ---
instant/daily|daily |batch HydrometServer | data may be manually entered only twice a week so gaps may occur|  use DaysBack =10 (in series properties) to 'see' the new daily data
instant/daily | instant/daily|editor tool  | re-compute selected data |  no adjustment- user picks dates in UI
instant|instant| real-time data flow | compute streamflow using rating tables | no adjustment use dates of incoming data
instant|daily  | real-time data flow | compute daily values when midnight data arrives | no adjustment. use the days involved






