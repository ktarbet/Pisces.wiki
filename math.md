#Time Series Math

Besides importing different types of data you can calculate data in Pisces using a calculation Series.   From the Data Menu (or context menu) select ‘Add Calculation Series’.  You will then be prompted to enter a name for this series, units, and the equation.  

The equations you write will reference data you already have imported to Pisces.  The Series name in the Pisces tree can be used like a variable in time series equations.  (There is another method to define equations using table names not described here)  The name must begin with a letter, can contain numbers and the underscore (`_`) .   If your Series name has a space you will need to wrap it in single quotes in the expressions where it is used.  The table below shows examples of naming a series for use in an equation.


Name in Pisces|Example use in equation|Description
----| ----|-----
Series1|Series1*1.98347|Convert cfs to acre feet/day
Jck_af|Jck_af	Underscore ‘_’ can be used
Jck af|‘jck af’	Space separated names require double quotes in expressions
Jck af: Jackson Lake acre-feet|	‘jck af’|The colon ‘:’ separates the alias used in equations from the longer description

Please Don’t name your series the same as a function (see below) or one of the reserved words:  true or false.


The time component is optional and simplified in the expressions.   The actual time stamp, such as ‘12-25-2001 23:59.00’, is not part of the expression.  Instead the DateTime parameter “t” is used.  Variations such as “t-1” for previous time step are often used.   Higher level operations such Read(t1,t2), or Calculate(t1,t2), or Update(t1,t2) provide actual DateTime ranges. Where:  t1 and t2 represent beginning and ending dates and times.


Example 1: Compute approximate unregulated daily flow into a Reservoir 


(Jck_AF[t-1] – Jck_AF[t])/1.98347 + Jck_QD

Where: 
•	Jck_AF is Jackson lake content series of data (acre-feet)
•	Jck_QD  is daily outflow from Jackson Lake  (cfs)
•	The JCK_QU series contains the expression above and represents the unregulated daily inflow to Jackson Lake.


Example 3 : Convert  Fahrenheit to Celsius
"5/9*(jackson-32)"   		


In native Pisces the expressions are performed in memory using a recursive decent parser adapted for a mixture of scalar and time series data.   See Herbert Schidt’s C#: The Complete Reference (Chapter 26 2002) for an example of a recursive decent parser of parser.
 


