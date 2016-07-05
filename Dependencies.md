
Pisces [TimeSeriesDependency ](/usbr/Pisces/blob/master/TimeSeries/TimeSeriesDependency.cs) class is used during calculations to determine if other calculations should be updated.

This dependency feature is used:

  * when importing data from files with the [TimeSeriesImporter ](/usbr/Pisces/blob/master/TimeSeries/TimeSeriesImporter.cs) 

  * when running batch(cron) jobs the [TimeSeriesCalculator](/usbr/Pisces/blob/master/TimeSeries/TimeSeriesCalculator.cs) computes daily values each morning.