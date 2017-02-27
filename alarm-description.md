
## Phone Alarm Description

The phone alarm feature is used to make phone calls when a river rises to flood stage for example.

A simple language is use to define conditions that trigger an alert.

 
Language examples:

|example | description|
|---|---|
|above 4198.20 | water level above 4198.20' will trigger an alert|
|below 3.0 | battery voltage is below 3 volts|
|dropping 0.25|  water level dropping more that 0.25 feet / 15 minutes|
|rising 1.0 | water level rising more than 1.0 feet / 15 minutes|
| above 5338.00 **or** dropping 0.25|  water is above 5338.00' or dropping 0.25 feet/15 minutes|


The alarm system has two main components: HydrometServer, and asterisk.  These components communicate with each other using the database table alarm_phone_queue.


|Application|responsibility|
|---|---|
|Hydromet Server| Process incoming data and determine if an alarm has occurred.  Create records in alarm_phone_queue  (if current alarm does not already exist and cleared)|
|Hydromet Server| create call files for records in alarm_phone_queue (rotating different phone numbers), copies these files to the asterisk server |
|Asterisk |call the phone number, in a call file, asking someone to accept the call and acknowledge it. update status in alarm_phone_queue |



While HydrometServer imports data it checks for alarms.  When an alarm is found a record is created in the alarm_phone_queue table.   The records in this table are converted to asterisk call files.  A call file is copied to the asterisk system in the directory:  /var/spool/asterisk/outgoing/. When call files are put in that directory the asterisk system creates a phone call using the dial-plan in [extensions.conf](https://github.com/usbr/Pisces/blob/v3/TimeSeries/Alarms/extensions.conf).   During the phone call asterisk updates the status of the phone call in the tables alarm_phone_queue, and in alarm_log.

The table alarm_phone_queue is used as both a queue and a history.  The active column is used to distinguish between historical and current alarms. Active is initialized to true.   Active can get set to false either by a clear condition in the alarm_definition table, or my a user 'deleting' a specific alarm.





Example Call File
------------
```
Channel: SIP/pn/5272
Context: hydromet
Extension: main
Priority: 1
CallerID: Hydromet <(208) 555-1111>
Set: siteid=beu
Set: parameter=fb
Set: value=5432.1
Set: id=3
Set: phone=5272
```

Channel defines the phone number to call and technology in the asterisk system to make the call.  Context and extension defines the location in the dial plan to make the phone call.

The variables such as: "Set: siteid=beu"  define specific data so the phone call can be more specific.  The id=3 defines a specific row in the alarm_phone_queue for updates.




 