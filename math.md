#Time Series Math

Besides importing different types of data you can calculate data in Pisces using a calculation Series.   From the Data Menu (or context menu) select ‘Add Calculation Series’    .  You will then be prompted to enter a name for this series, units, and the equation.  

The equations you write will reference data you already have imported to Pisces.  The Series name in the Pisces tree can be used like a variable in time series equations.  The name must begin with a letter, can contain numbers and the underscore (`_`) .   If your Series name has a space you will need to wrap it in single quotes in the expressions where it is used.  The table below shows examples of naming a series for use in an equation.


Name in Pisces|Example use in equation|Description
----| ----|-----
Series1|Series1*1.98347|Convert cfs to acre feet/day
Jck_af|Jck_af	Underscore ‘_’ can be used
Jck af|‘jck af’	Space separated names require double quotes in expressions
Jck af: Jackson Lake acre-feet|	‘jck af’|The colon ‘:’ separates the alias used in equations from the longer description


