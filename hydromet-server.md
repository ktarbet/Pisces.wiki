### HydrometServer.exe


HydrometServer processes incoming data and stores it in a SQL database. Values are flagged are based on high and low limits, alarms (email/phone calls) are made, and computations, such as rating table lookups, are performed.  


Calculations options when importing real-time data:

Option|Description
---|---
dependency=none|no calculations
dependency=realtime| compute real-time calculations, such as rating tables
dependency=daily| compute any dependent daily data
dependency=daily-midnight|compute daily values when midnight encountered
