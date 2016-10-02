
alarm_queue table

|column name | description |
|---|---|
|id|integer primary key|
|alarm_group|reference to list of email and phone numbers via alarm_recipients table|
|siteid|site identifier reference to sitecatalog|
|parameter| parameter at the site e.g  (flow, temperature, forebay level)|
|value| numeric value of parameter|
|status|status of phone alerts in asterisk  e.g. (busy, confirmed,unconfirmed)|
|confirmed_by|phone number/person that confirmed alert|
|deleted|alarm is deleted (true,false)|
|event_time|time alert first occurred|
 
The alarm_queue table is used to store alarms and allow communication between the Data import process (HydrometServer) and asterisk controlling program (AlarmQueueManager).

|Application|responsibility|
|---|---|
|Hydromet Server| determine if an alarm has occurred.  create record in alarm_queue manager|
|AlarmQueue Manager| high level control asterisk PBX software. (start phone call outs and monitor status)
|Asterisk |call a list of phone numbers untill somone answeres and acknowledgest |


