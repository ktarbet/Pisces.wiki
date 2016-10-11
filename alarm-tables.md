
![alarm tables](https://github.com/usbr/pisces/wiki/images/alarm_tables.jpg)


alarm_phone_queue table

|column name | description |
|---|---|
|id|integer primary key|
|phone_numbers|list of phone numbers to call|
|siteid|site identifier reference to sitecatalog|
|parameter| parameter at the site e.g  (flow, temperature, forebay level)|
|value| numeric value of parameter|
|status|status of phone alerts in asterisk  e.g. (new,confirmed,unconfirmed,cleared)|
|status_time|time status changed |
|confirmed_by|phone number/person that confirmed alert|
|event_time|time alert first occurred|
|priority|priority of calls.  Priority of 1 is higher than priority 10|
 
The alarm_queue table is used to store alarms and allow communication between the Data import process (HydrometServer) and asterisk controlling program (AlarmQueueManager).


alarm_recipient table

|column name | description |
|---|---|
|id|integer primary key|
|alarm_group|group of calls, emails|
|call_order|order of phone calls|
|phone|phone number|
|name|name for  phone number|
|email|email address|


alarm_group_names table

|column name | description |
|---|---|
|alarm_group|grouping FK to alarm_recipient_table|
|name|name of this group|


alarm_scripts table

|column name | description |
|---|---|
|id|integer primary key|
|text| message to be converted to wav file|
|filename|filename for wav file (includes extension)|



|Application|responsibility|
|---|---|
|Hydromet Server| Process incoming data and determine if an alarm has occurred.  Create record in alarm_queue manager (if current alarm does not already exist)|
|AlarmQueue Manager| Process records in alarm_queue with high level control of the asterisk PBX software. Start phone call outs and monitor status |
|Asterisk |call a list of phone numbers until someone answers and acknowledges |

The asterisk Database (DB) is used to pass parameters into the Asterisk dialplan.  This is done by the AlarmQueueManager using the command line CLI.  For example

Set status:

```asterisk -x "database put hydromet status busy" ```

set a list of numbers:

 ```asterisk -x "database put hydromet phone_list 18001234567-10005551212"```




