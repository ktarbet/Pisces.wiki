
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
|event_time|time alert first occured|
||---|
