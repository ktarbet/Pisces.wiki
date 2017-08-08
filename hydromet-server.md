## HydrometServer.exe


HydrometServer processes incoming data and stores it in a SQL database. Values are flagged are based on high and low limits, alarms (email/phone calls) are made, and computations, such as rating table lookups, are performed.  


### Configuration file options

[Configuration options](https://github.com/usbr/Pisces/blob/master/Applications/HydrometServer/App.config)

 

| property  |description   | valid values  |
|---|---|---|
| ProcessAlarms |  |TRUE |
| pbx_server |  |192.168.1.2 |
| pbx_username |  |hydromet |
| pbx_ssh_key |  |/home/user1/.ssh/id_rsa |
| pbx_callerid |  |Hydromet &lt;(000) 123-456&gt;  |
| pbx_channel_prefix | channel (ie SIP provider) |SIP/pn/  |
| pbx_context | pbx context |hydromet  |
| pbx_extension |extension to enter dial plan  |main  |
| pbx_priority | priority for call files |1 |
| email_reply | email address |email address |
| scp |  |/usr/bin/scp  |
| PostgresServer |  |localhost  |
| InternalNetworkPrefix |  |192.168 |
| PostgresUser |  |hydromet  <!--linux only --> |
| PostgresDatabase |  |timeseries  |
| PostgresTableOwner |  |hydromet  <!-- owner for new tables --> |
| piscesFolder |  |agrimet  |
| defaultProperties |  |program:agrimet |
| incoming |  |/home/agrimet/incoming |
| outgoing |  |/home/agrimet/outgoing |
| LocalConfigurationDataPath |  |/home/hydromet/configurationdata  |
| ValidLoggerNetPcodes |  |WC,WC2,FB,FB2,WF,… |




