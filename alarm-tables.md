
![alarm tables](https://github.com/usbr/pisces/wiki/images/alarm_tables.jpg)


alarm_phone_queue table

|column name | description |
|---|---|
|id|integer primary key|
|list|reference to alarm_list for phone numbers|
|siteid|site identifier reference to sitecatalog|
|parameter| parameter at the site e.g  (flow, temperature, forebay level)|
|value| numeric value of parameter|
|status|status of phone alerts in asterisk  e.g. (new,confirmed,unconfirmed,cleared)|
|status_time|time status changed |
|confirmed_by|phone number/person that confirmed alert|
|event_time|time alert first occurred|
|cleared|boolean to indicate alarm is cleared. True allows new alarms to occur at this site|
 
The alarm_phone_queue table is used to store alarms and allow communication between the Data import process (HydrometServer) and asterisk.


alarm_recipient table

|column name | description |
|---|---|
|id|integer primary key|
|list|reference to alarm_list (grouping)|
|call_order|order of phone calls|
|phone|phone number|
|name|name for  phone number|
|email|email address|


alarm_list table

|column name | description |
|---|---|
|list|name of this group|


alarm_scripts table

|column name | description |
|---|---|
|id|integer primary key|
|text| message to be converted to wav file|
|filename|filename for wav file (includes extension)|

alarm_log table

|column name | description |
|---|---|
|datetime|event timestamp|
|alarm_phone_queue_id| reference to specific row in alarm_phone_queue|
|message|information about this event|



|Application|responsibility|
|---|---|
|Hydromet Server| Process incoming data and determine if an alarm has occurred.  Create records in alarm_phone_queue  (if current alarm does not already exist and cleared)|
|Hydromet Server| create call files for records in alarm_phone_queue (rotating different phone numbers), copies these files to the asterisk server |
|Asterisk |call the phone number, in a call file, asking someone to accept the call and acknowledge it. update status in alarm_phone_queue |



