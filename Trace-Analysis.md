## Trace Analysis is used to summarize large data-sets comprised of outputs from different modeling scenarios

The Trace Analysis feature can summarize data-sets with numerous time series traces; data-sets with tens to several hundreds of traces.  This is helpful when trying to analyze and define all the possible combinations and/or probabilistic occurrences of certain model outputs to support decision making.  This analysis allows users to comparatively and/or statistically analyze a data-set that contains several traces/scenarios which usually result from iterative model runs with varying model inputs, assumptions, and conditions. 

As an example, simulating x-number (traces) of different head-water and/or hydrologic flow conditions through a water resources model would result in x-number (traces) of corresponding outputs. This analysis allows the user to:

1. Isolate certain traces by input hydrologic condition (wet, dry, or average) or some other threshold and analyze their outputs
2. Determine the per-time-step exceedance probabilities of the entire data-set based on the traces 
3. Perform comparative analysis between each of the traces within a data-set

![Trace Analysis ](https://github.com/usbr/pisces/wiki/images/traceanalysis.png)

Users may now also filter and sort their desired traces/scenarios via the scenario selection interface. Using the menu on the lower left corner of the screen below, traces may be sorted by the desired metric. The example below shows traces sorted by the Lake Powell Outflow CY sum for the first year. Run14 on the table shows that it has the largest value for this metric. Selecting only the traces that have high values for this metric allows the user to analyze the impacts to other model outputs that result from high Lake Powell outflows. In short, this is useful in sorting/filtering analysis to just traces that meet a desired condition.

![Trace Analysis ](https://github.com/usbr/pisces/wiki/images/traceInterface.png)

The 2 images below show this in action. The first image is the 10-50-90 exceedance percentiles for Lake Mead elevations resulting in 107 traces of varying hydrologic assumptions. The second image shows the same exceedance percentiles after filtering the traces and only using the 20% lowest outflows from Lake Powell.

![Trace Analysis ](https://github.com/usbr/pisces/wiki/images/allTraces.png)
![Trace Analysis ](https://github.com/usbr/pisces/wiki/images/dryTraces.png)

## In Development:
1. Addition of an embedded window that would allow users to dynamically filter traces based on defined thresholds, and to sort traces based on some surrogate (flow volume, value at a specific time-step, etc) - DONE!
2. Canned reports to support Colorado River operations for the USBR LC and UC regions