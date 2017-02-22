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

### HydrometServer

HydrometServer is a c# program that requires .net (windows) or Mono (Linux) to work. 
Edit the HydrometServer .exe.config for your database and asterisk setup.   

```  XML
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <appSettings>
    <add key="pbx_server" value="dectalk" />
    <add key="pbx_username" value="asterisk"/>
    <add key="pbx_ssh_key" value="C:\secrets\dectalk_rsa_putty.ppk"/>
    <add key="pbx_callerid" value="Hydromet &lt;(208) 555-1111&gt;" />
    <add key="pbx_channel_prefix" value="SIP/pn" />
    <add key="pbx_context" value="hydromet" />
    <add key="pbx_extension" value="main" />
    <add key="ProcessAlarms" value="true"/>

    <add key="PostgresServer" value="svr1"/>
    <add key="PostgresDatabase" value="timeseries"/>
    <add key="PostgresUser" value="hydromet"/>

  </appSettings>
</configuration>

```
pbx_server is the linux host running asterisk.

pbx_username is linux login name used to copy call files.

pbx_ssh_key is ssh key used to copy call files

pbx_callerid is caller id for phone calls

pbx_channel_prefix is use for to connect your asterisk to a specific VOIP system. (define in asterisk sip.conf)

pbx_context is asterisk context in extensions.conf

pbx_extension is asterisk extension in extensions.conf

ProcessAlarms is a switch to enable Hydromet server to check for alarms.


###Asterisk

The following are instructions to setup a linux server with asterisk installed. This example is for CentOS 7.

The linux server could be a virtual machine.  Ansible is used to simplify and automate the installation.  Installation for other distributions of linux is described in "Asterisk The Definitive Guide"  4th Edition.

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
callerid="Hydromet" <(111) 555-1111>

; office phone system
[pn]  
type=peer
host=192.168.50.123
disallow=all
allow=ulaw
  
```

configure /etc/asterisk/extensions.conf for asterisk

```
; 2017-Jan  Hydromet alert extensions.conf
; Karl Tarbet 
; this asterisk configuration file is stored in a linux
; asterisk server  /etc/asterisk/extensions.conf
;
; this dialplan is entered using a call file such as the following:
;
;Channel: SIP/pn/5272
;Context: hydromet
;Extension: main
;Priority: 1
;CallerID: Hydromet <(111) 555-1111>
;Set: siteid=beu
;Set: parameter=fb
;Set: value=5432.1
;Set: id=3
;Set: phone=5272
;
;
[globals]
SIP=SIP/pn ; defined in /etc/asterisk/sip.conf

[hydromet]
exten => main,1,NoOp(begin hydromet alert call)
   same => n,Gosub(log,start,1( ${phone} has answered))
   same => n,DumpChan()
   same => n,Gosub(update_status,start,1(unconfirmed))
   same => n,Background(beep)
   ; press 1 to accept this call from Hydromet
   same => n,Read(ackDigit,hydromet/incoming_call&hydromet/${siteid}_site&hydromet/press1,1,,2,5)
   same => n,GotoIf($["${ackDigit}" = "1"]?ackalert:unconfirmed)
   
   same => n(ackalert),NoOp() ; user has accepted the call by pressing 1
   same => n,Gosub(log,start,1( ${phone} has pressed 1 to accept the call))
   same => n,Playback(hydromet/boise_hydromet)
   same => n,Playback(hydromet/alarm_condition)
   same => n,Gosub(log,start,1(there is an alarm condition at site ${siteid}/${parameter}=${value} ))
   same => n,Playback(hydromet/${siteid}_site)
   same => n,Background(hydromet/hydromet_cbtt); the hydromet code for this site is
   same => n,SayAlpha(${siteid})
   same => n,Playback(hydromet/hydromet_parameter) ; the parameter is
   same => n,Playback(hydromet/${parameter}_parameter) ; Forebay
   same => n,Playback(hydromet/hydromet_pcode) ; the hydromet code for this parameter
   same => n,SayAlpha(${parameter})
   same => n,Background(hydromet/alarm_value) ; the alarm value is
   same => n,SayAlpha(${value})
   same => n,Background(hydromet/ack_responibility)
   same => n,Read(ackDigit,hydromet/press1or5,1,,2,5) ;press 1 to accept responsibility, to repeat press 5
   same => n,GotoIf($["${ackDigit}" = "5"]?ackalert)
   same => n,GotoIf($["${ackDigit}" = "1"]?confirmed)
   same => n,Goto(unconfirmed)

; --- confirmed ---
   same => n(confirmed),NoOp()
   same => n,Gosub(update_status,start,1(confirmed))
   same => n,Gosub(log,start,1(confirmed by ${phone} ))
   same => n,Playback(auth-thankyou)
   same => n,Playback(vm-goodbye)
   same => n,Hangup()

; --- unconfirmed ---
   same => n(unconfirmed),NoOp()
   same => n,Gosub(update_status,start,1(unconfirmed))

exten => i,1,Goto(hydromet,main,1)

exten => e,1,NoOp(error )

exten => h,1,NoOp(hangup extension)


; log info to alarm_log table
[log]
 exten => start,1,NoOp(log)
  same => n,Set(sql=insert into alarm_log values('${STRFTIME(${EPOCH},,%Y-%m-%d %H:%M:%S)}','${SQL_ESC(${ARG1
})}',${id}))
  same => n,NoOp(${sql})
  same => n,Set(DB_CMD()="${sql}")
  same => n,Verbose(1,ODBCROWS is ${ODBCROWS})
  same => n,Return()

; update the alarm_phone_queue
;
; update_queue(status,confirmed_by)
; example update_queue(confirmed,5272)
[update_queue]
 exten => start,1,NoOp(log)
  same => n,Set(sql="update alarm_phone_queue set status = '${SQL_ESC(${ARG1})}' where id = ${id}")
  same => n,NoOp(${sql})
  same => n,Set(DB_CMD()="${sql}")
  same => n,Verbose(1,ODBCROWS is ${ODBCROWS})
 ; -- confirmed by
  same => n,Set(sql="update alarm_phone_queue set confirmed_by = '${SQL_ESC(${ARG2})}' where id = ${id}")
  same => n,NoOp(${sql})
  same => n,Set(DB_CMD()="${sql}")
  same => n,Verbose(1,ODBCROWS is ${ODBCROWS})
;
; -- update status_time
  same => n,Set(sql="update alarm_phone_queue set status_time = '${STRFTIME(${EPOCH},,%Y-%m-%d %H:%M:%S)}' where id = ${id}")
  same => n,NoOp(${sql})
  same => n,Set(DB_CMD()="${sql}")
  same => n,Verbose(1,ODBCROWS is ${ODBCROWS})

  same => n,Return()

```


Configure sound files for asterisk.  Use the Pisces windows user interface to configure and generate sounds.
Select the Alarm Manager from the tools menu. Copy the generate wav files to /var/lib/asterisk/sounds/hydromet

