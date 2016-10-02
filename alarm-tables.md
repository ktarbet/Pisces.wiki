
alarm_queue table

|column name | description |
|---|---|
|id|integer primary key|
|alarm_group|reference to list of email and phone numbers via alarm_recipients table|
|siteid|site identifier reference to sitecatalog|
|parameter|---|
|value|---|
|status|---|
|confirmed_by|---|
|deleted|---|
|event_time|---|
||---|
