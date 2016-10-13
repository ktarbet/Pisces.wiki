
## Phone Alarm Description

The phone alarm feature is used to make phone calls when a river rises to flood stage for example.

A simple language is use to define conditions that trigger an alert.

TODO screen shot of series properties with Alarm Tab selected.

Language examples:

|example | description|
|---|---|
|above 4198.20 | water level above 4198.20' will trigger an alert|
|below 3.0 | battery voltage is below 3 volts|
|dropping 0.25|  water level dropping more that 0.25 feet / 15 minutes|
|rising 1.0 | water level rising more than 1.0 feet / 15 minutes|
| above 5338.00 **or** dropping 0.25|  water is above 5338.00' or dropping 0.25 feet/15 minutes|




The alarm system has three main components: 1) HydrometServer, 2) AlarmQueueManager, 3)asterisk.  These three componets communicat with eachother using database tables.

![paper design alarm check](https://github.com/usbr/pisces/wiki/images/alarm_check_paper_design.jpg)


 
HydrometServer.exe imports data from different sources.  When data is imported that indicates an alarm (Based on the pisces configuration). HydrometSever creates an alarm record in the table alarm_phone_queue.

AlarmQueueManager monitors the table alarm_phone_queue for alarms.  When a record is inserted from HydrometServer with status='new'. AlarmQueue Manager iniatiates an phone call-out list by passing multiple parameters to the asterisk database then activates an asterisk extension. AlarmQueueManager interacts with asterisk using the Asterisk command line interface (CLI). 

Here is the sequence of events:

	* Clear the phone line
	* Clear previous parameters
	* Sets parameters. example:  (asterisk -x "database put hydromet status busy")
	* sets a list of phone numbers to call
      * tells asterisk to start calling ( asterisk -x "channel originate local/boia_emm@hydromet_groups extension")
      * monitors progress of calling and updates the alarm_phone_queue table
      * if some acknowledges the alarm update the alarm_queue_manager table.
	* if nobody answers, or 15 minutes passes, repeat the process again.
	
	
Asterisk has a built in SQLite database that is used to share data between the asterisk process and the AlarmQueueManager.
AlarmQueueManager sets variables in the SQLite database using the command line interface such as:

``` asterisk -x "database put hydromet phone1 915554444 ```

AlarmQueueManager reads status from the SQLite database in a similar manner:

``` asterisk -x "database show hydromet status" ```
    
    
Asterisk reads and writes to the SQLite database using the dialplan database application.
``` 
[log_status]
exten => start,1,NoOp(log)
  same => n,Set(DB(hydromet/status)=${ARG1})
  same => n,Set(DB(hydromet/status_time)=${STRFTIME(${EPOCH},,%Y-%m-%d %H:%M:%S)} )
  same => n,Return()
```
