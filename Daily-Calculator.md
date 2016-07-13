
The Daily Calculator computes daily data from real-time data and other daily Data. For example the maximum daily temperature can be computed by using the [DailyMax](https://github.com/usbr/Pisces/wiki/math#list-of-pisces-functions) function that finds the maximum of real-time data throughout the day.  Another example is the [Evapotranspiration ASCE ]() function that computes a daily values based on daily inputs.

The Daily Calculator feature is implemented with the command line program by [HydrometServer](https://github.com/usbr/Pisces/wiki/hydromet-server). 

Example Usage:

HydrometServer.exe --calculate-daily --property-filter=program:hydromet

In this example above daily calculations are performed for all series in the database with key:value of 'program:hydromet' 


The daily calculator 