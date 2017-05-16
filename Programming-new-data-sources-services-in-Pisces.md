# Programming a new data source/service so it can be queried by Pisces

This programming guide is aimed at helping developers add a new data source in Pisces so that other users may perform a right-click>add on the Pisces tree and automatically query and add time-series data into the Pisces DB. The screenshots and instructions below shows how users may add another option in the 'Add' menu bar of the Pisces tree.

# Pisces UI Modifications

With the PiscesForm.cs UI open, developers can 1) click on contextMenuStripTree, 2) click on the Add menu option, and 3) click on the ellipsis '...' next to the (Collection) property.

<img src="https://github.com/usbr/pisces/wiki/images/newSource1.png" width="600" height="600" />

Doing the steps above yields the dialog below to view the available options under the Add menu option. To add another option to the Add menu, click on 1) Add, and then 2) define your desired display text, and then 3) define the variable name of this option for calling it in the code.

<img src="https://github.com/usbr/pisces/wiki/images/newSource2.png" width="400" height="300" />

With the new menu option in place, we then need to tell Pisces what operation to perform when the new option is selected. Adding a new C# method in PiscesForm.Add.cs will tell the code what operation to perform, and adding a Click-Event to PiscesForm.Designer.cs will tell the UI to execute the operation as shown in the screenshots below.

<img src="https://github.com/usbr/pisces/wiki/images/newSource3.png" width="600" height="200" />

With the UI modification in place, the next step is building the behind-the-scenes code for how Pisces will get your data and if needed a custom UI for how to bring your data into Pisces. This will vary based on your desired data source. Some useful examples in the Pisces codebase for varying data sources are shown below:

* JSON responses from API Web Services - IDWRDailySeries.cs
* Parsing specially formatted text files from the web - UsgsDailiyValueSeries.cs
* Parsing specially formatted text files locally - ShefSeries.cs
* Connecting to and requesting data from an Oracle DB - HDBSeries.cs



