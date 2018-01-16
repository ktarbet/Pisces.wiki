The Pisces API is a .net core 2.0 application

This page has configuration examples.

```
[Unit]
Description=Hydromet web services

[Service]
WorkingDirectory=/home/hydromet/bin/cgi/api
ExecStart=/bin/dotnet /home/hydromet/bin/cgi/api/PiscesAPI.dll
Restart=always
# Restart service after 10 seconds if dotnet service crashes
RestartSec=10
SyslogIdentifier=hydromet-webservice
User=apache
Environment=ASPNETCORE_ENVIRONMENT=Production
Environment="ConnectionString=server=hydromet12;database=timeseries;user id=downloader"
Environment=PiscesAPIDatabase=postgresql

[Install]
WantedBy=multi-user.target


```
