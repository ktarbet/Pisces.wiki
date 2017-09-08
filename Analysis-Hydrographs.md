## Hydrograph Analysis is used to determine historical patterns and ranges given time-series data

The Hydrograph Analysis feature can summarize a Series by exposing your data's patterns and observed ranges in an annual context. This is helpful when trying to QA/QC data by seeing what the reasonable data ranges might be given past observations. This feature is also helpful in figuring out what a reasonable future projection might be given historical trends.

The options available for this analysis feature is shown below. An explanation of what each option does directly follows.

<a href=https://github.com/usbr/hdbpoet/wiki/images/AnalysisHydrograph1.png>
<img src="https://github.com/usbr/hdbpoet/wiki/images/AnalysisHydrograph1.png" width="50%" height="50%"/>
</a>

## Options

Time Window Options
* This option group is fairly self explanatory. You may select a time range filter for the data you want to include in your hydrograph. Selecting the _period-of-record_ option will read all the data within your database for inclusion in the hydrograph.

Exceedance Levels
* Placing a check on any of these options will include a line on your graph showing the n-th exceedance percentile given your data. The value at each percentile is determined via a [Weibull](https://en.wikipedia.org/wiki/Weibull_distribution) ranking at each time-step given your data. 
* As an example, if you have 100 years of continuous monthly data, all the January values will be ranked from smallest to largest. The 75th percentile exceedance value is set as the 25th value out of this ranked array. This means that this value is exceeded 75% of the time out of the last 100 years of January monthly data. More plainly, there are 75 values in the array that are larger than the 25th value.

Additional Lines
* These options adds additional lines to the graph. You can either select the per-time-step maximum, minimum, or average given your data. You may also add a specific year of your choosing to the plot if you want to for example see how the current year is shaping up given historical trends.

Year Type
* This one is also fairly self explanatory. You can either display your data in water years (Oct-Sep), calendar years (Jan-Dec), or a custom range of your choosing.

## Usage

Using the hydrograph analysis option on some daily data for Lake Mohave water surface elevation show the results below. The hydrograph uses the 10-50-90 percentile options for the time range, plots an additional line for the current year (2017), and uses the time range from 01JAN1975 to 01SEP2017. The raw data is shown on top and the resulting hydrograph is shown on the bottom.

<a href=https://github.com/usbr/hdbpoet/wiki/images/AnalysisHydrograph2.png>
<img src="https://github.com/usbr/hdbpoet/wiki/images/AnalysisHydrograph2.png" width="50%" height="50%"/>
</a>
