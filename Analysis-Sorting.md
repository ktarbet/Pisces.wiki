## Sorting Analysis is used to develop cumulative distribution functions given time-series data

The Sorting Analysis features can quickly develop cumulative distribution functions for comparison and analysis. This is useful for figuring out what a reasonable range for data might be given historical trends. It is also useful for comparing several datasets to see what their distribution curves look like given a date range. 

The options available for this analysis feature is shown below. An explanation of what each option does directly follows.

<a href=https://github.com/usbr/pisces/wiki/images/AnalysisSorting1.png>
<img src="https://github.com/usbr/pisces/wiki/images/AnalysisSorting1.png" width="75%" height="75%"/>
</a>

## Options

Time Window Options
* This option group is fairly self explanatory. You may select a time range filter for the data you want to include in your hydrograph. Selecting the _period-of-record_ option will read all the data within your database for inclusion in the hydrograph.

Summary
* You may choose to summarize your data by performing aggregations on an annual tim-step given these options. Note that this option will not do anything if your data is already at a yearly time-step.
* As an example, if you have daily data for reservoir release volumes, selecting sum from this option group will first calculate a total annual release volume before building the distribution funtion.

Year Type & Range
* This one is also fairly self explanatory. You can either display your data in water years (Oct-Sep), calendar years (Jan-Dec), or a custom range of your choosing.

## Usage

Using the Sorted Data - Exceedance analysis option on some daily data for Lake Mohave and Lake Havasu release flow rates show the results below. The graph uses data from 01JAN1975 to 01SEP2017 and the default selections shown in the screenshot above. The raw data is shown on top and the resulting distribution function is shown on the bottom.

<a href=https://github.com/usbr/pisces/wiki/images/AnalysisSorting2.png>
<img src="https://github.com/usbr/pisces/wiki/images/AnalysisSorting2.png" width="75%" height="75%"/>
</a>
