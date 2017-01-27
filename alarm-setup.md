#Alarm Management Overview
##Define Alarm Tab
![Define Alarm](https://github.com/usbr/Pisces/wiki/images/test-alarm-definition.JPG)
The Define Alarm tab on the Alarm Management window allows testing for alarm definitions. The table row must be filled out completely and selected before the test button, value, and contact list can be modified. The information in the table can be saved to the database as long as each cell constraints are not violated. 

The test button will initiate a phone call to the provided list and the value entered will be used as the alarm value in the phone call. 

##Alarms Tab
![Alarms](https://github.com/usbr/Pisces/wiki/images/alarms-tab.JPG)
This tab window displays the current active alarms and a history of prior alarms. Details about the alarm can be monitored and once the alarm is confirmed the cell "confirmed by" will show who acknowledged the alarm.

##Setup Tab
![Setup](https://github.com/usbr/Pisces/wiki/images/setup-tab.JPG)
This tab allows the setup for groups of those who will be notified for an alarm. 

##Sound Files Tab
![Sound Files](https://github.com/usbr/Pisces/wiki/images/sound-files-tab.JPG)
This tab can generate new sound files for newly created sites and these files can be copied into the directory that asterisk uses for the calls.

#Initial Alarm Setup

* Pisces database
* Hydromet Server
* Alarm Queue Manager
* Asterisk

### AlarmQueueManager

AlarmQueueManager is a c# program that requires .net (windows) or Mono (Linux) to work. 
Edit the AlarmQueueManager.exe.config for your database and asterisk setup.  setup a cron job to run AlarmQueue Manager every minute or scheduled task if AlarmQueuManager is running on windows.

```  XML
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <appSettings>
    <add key="asterisk_executable" value="/usr/sbin/asterisk"/>
    <add key="pbx_username" value="asterisk"/>
    <add key="pbx_password" value=""/>
    <add key="pbx_callerid" value="Hydromet &lt;(208) 555-1111&gt;" />
    <add key="pbx_channel_prefix" value="SIP/pn" />
    <add key="pbx_context" value="hydromet" />
    <add key="pbx_extension" value="main" />
    <add key="pbx_priority" value="1" />

    <add key="PostgresServer" value="lrgs2"/>
    <add key="PostgresDatabase" value="timeseries"/>
    <add key="PostgresUser" value="hydromet"/>

  </appSettings>
</configuration>

```

###Asterisk

Asterisk runs on a linux server (this could be a virtual machine). These instructions are for CentOS 7 - We use a software called ansible to simplify and automate the installation.  Installation for other distributions of linux is described in "Asterisk The Definitive Guide"  4th Edition.

Basic Server setup with ansible


```
sudo yum -y install epel-release 
sudo yum -y install ansible
sudo yum -y install git
sudo yum -y install ntp
git clone https://github.com/dougbtv/install-asterisk.git
source <Path-to-ansible>/ansible/hacking/env-setup
```

in the ./install-asterisk directory create two files:

aws.inventory  -- this example is for a linux computer in the Amazon E2C cloud. You may need to adjust for your environment
```
localhost ansible_ssh_host=localhost ansible_ssh_user=centos  configure_user=true

[asterisk_machines]
localhost ansible_ssh_private_key_file=~/.ssh/aws.pem
```

aws.yml -- this is the ansible playbook
```
- hosts: asterisk_machines
  vars_files:
    - vars/main.yml
  tasks:
    - include: 'tasks/main.yml'
      become: true
```

now run the ansible playbook 
ansible-playbook   -i aws.inventory  aws.yml


configure /etc/asterisk/sip.config for asterisk

```
[general]
context=unauthenticated
allowguest=no
srvlookup=yes
udpbindaddr=0.0.0.0
tcpenable=no
callerid="Hydromet" <123456789>

; office phone system
[pn]  
type=peer
host=192.168.50.123
disallow=all
allow=ulaw
  
```

configure /etc/asterisk/extensions.conf for asterisk

```
; 2016-10-4  Hydromet alert extensions.conf
; this asterisk configuration file is stored in a linux
; asterisk server  /etc/asterisk/extensions.conf
;
; 
; asterisk -x "channel originate local/main@hydromet extension"


[globals]
SIP=SIP/pn ; defined in /etc/asterisk/sip.conf

;asterisk -rx "channel originate local/main@hydromet extension "
[hydromet]
exten => main,1,NoOp(begin hydromet alert call)

; --- database variables required (set external)
;   same => n,Set(DB(hydromet/value)=1234.56)
;   same => n,Set(DB(hydromet/siteid)=LOW)
;   same => n,Set(DB(hydromet/parameter)=FB)
;   same => n,Set(DB(hydromet/phone1)=5272)
;   same => n,Set(DB(hydromet/phone2)=5272)
;   same => n,Set(DB(hydromet/phone3)=5272)
;----------------------------------------------------

   same => n,Gosub(log_status,start,1(unconfirmed))
   same => n,Set(DB(hydromet/phone)=0)

   same => n(callnext),NoOp(call the next phone)
   same => n,Set(phone=${DB(hydromet/phone)})
   same => n,Set(phone=$[${phone} + 1}])
   same => n,Set(DB(hydromet/phone)=${phone})
   same => n,Gosub(log,start,1(calling ${phone}))

   same => n,Originate(${SIP}/${DB(hydromet/phone${phone})},exten,confirm,alarmmsg,1,30)
   same => n,GotoIf($[${ORIGINATE_STATUS} = SUCCESS]?end)

   same => n,Gosub(log_status,start,1(unconfirmed))   
   same => n(end),NoOp(someone answered)

[confirm]
exten => alarmmsg,1,NoOp(begining to play alarm message)
   same => n,Gosub(log_status,start,1(unconfirmed))
   same => n,Background(beep)
   same => n,Read(ackDigit,hydromet/incoming_call,1,,2,5) ; press 1 to accept this call
   same => n,GotoIf($["${ackDigit}" = "1"]?ackalert:unconfirmed)

; --- tell the recipeint about this alarm
   same => n(ackalert),NoOp()
   same => n,Playback(hydromet/boise_hydromet)
   same => n,Playback(hydromet/alarm_condition)
   same => n,Gosub(log,start,1(there is an alarm condition at site ${DB(hydromet/sound_file)}))
   same => n,Playback(hydromet/${DB(hydromet/siteid)}_site)
   same => n,Background(hydromet/hydromet_cbtt); the hydromet code for this site is
   same => n,SayAlpha(${DB(hydromet/siteid)})
   same => n,Playback(hydromet/hydromet_parameter) ; the parameter is
   same => n,Playback(hydromet/${DB(hydromet/parameter)}_parameter) ; Forebay
   same => n,Playback(hydromet/hydromet_pcode) ; the hydromet code for this parameter
   same => n,SayAlpha(${DB(hydromet/parameter)})
   same => n,Background(hydromet/alarm_value) ; the alarm value is
   same => n,SayAlpha(${DB(hydromet/value)})
   same => n,Background(hydromet/ack_responibility)
   same => n,Read(ackDigit,hydromet/press1or5,1,,2,5) ;press 1 to accept responsibility, to repeat press 5
   same => n,GotoIf($["${ackDigit}" = "5"]?ackalert)
   same => n,GotoIf($["${ackDigit}" = "1"]?confirmed)
   same => n,Goto(unconfirmed)

; --- confirmed ---
   same => n(confirmed),NoOp()
   same => n,Gosub(log_status,start,1(confirmed))
   same => n,Set(phone=${DB(hydromet/phone)})
   same => n,Gosub(log,start,1(confirmed by ${DB(hydromet/phone${phone})} ))
   same => n,Playback(auth-thankyou)
   same => n,Playback(vm-goodbye)
   same => n,Hangup()

; --- unconfirmed ---
   same => n(unconfirmed),NoOp()
   same => n,Gosub(log_status,start,1(unconfirmed))
   same => n,Goto(hydromet,main,callnext)

exten => i,1,Goto(confirm,alarmmsg,1)

exten => e,1,NoOp(hey this might work)


[log_status]
exten => start,1,NoOp(log)
  same => n,Set(DB(hydromet/status)=${ARG1})
  same => n,Set(DB(hydromet/status_time)=${STRFTIME(${EPOCH},,%Y-%m-%d %H:%M:%S)} )
  same => n,Return()


[log]
 exten => start,1,NoOp(log_status)
  same => n,Set(DB(hydromet/log)=${ARG1})
  same => n,Set(DB(hydromet/log_time)=${STRFTIME(${EPOCH},,%Y-%m-%d %H:%M.%S)}) 
  same => n,Return()

```


Configure sound files for asterisk.  Use the Pisces windows user interface to configure and generate sounds.
Select the Alarm Manager from the tools menu. Copy the generate wav files to /var/lib/asterisk/sounds/hydromet

