
This example takes a [CSV file](HEII1_QINE.ESPF10.csv) with multiple columns representing different time series. The first column is the Date/Time.  The data is in 6 hour intervals and we wish to convert to daily data.  The column names represent different water years superimposed on the the year 2016.


The following code reads the csv file into a DataTable, computes the daily series for each column and finally saves the daily computed series in a Pisces database.

```c#
      SQLiteServer svr = new SQLiteServer(@"C:\temp\test.pdb");
            TimeSeriesDatabase db = new TimeSeriesDatabase(svr);
            string fn = @"c:\temp\HEII1_QINE.ESPF10.csv";
            CsvFile csv = new CsvFile(fn);

            for (int i = 1; i < csv.Columns.Count; i++)
            {
                DataTableSeries s = new DataTableSeries(csv, TimeInterval.Irregular, "Date", csv.Columns[i].ColumnName);
                s.Read();
               
                var daily = Reclamation.TimeSeries.Math.DailyAverage(s);
                daily.Table.TableName = csv.Columns[i].ColumnName;
                 daily.Name = daily.Table.TableName;
                db.AddSeries(daily);
            }

```