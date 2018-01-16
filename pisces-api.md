The Pisces API is a .net core 2.0 application

This page has configuration information, adapted from https://docs.microsoft.com/en-us/aspnet/core/host-and-deploy/linux-apache



### Configure Apache to send some requests to the web service (reverse proxy)

```

/etc/httpd/conf.d/hydromet.conf
<VirtualHost *:80>
    ProxyPreserveHost On
    ProxyPass /pn-bin/api/ http://127.0.0.1:5000/
    ProxyPassReverse /pn-bin/api/ http://127.0.0.1:5000/
    ErrorLog /var/log/httpd/hydromet-error.log
    CustomLog /var/log/httpd/hydromet-access.log common
</VirtualHost>
~



```


### Configure as Linux Service

[root@lrgs2 conf.d]# service httpd configtest
Syntax OK
[root@lrgs2 conf.d]# systemctl restart httpd
[root@lrgs2 conf.d]# systemctl enable httpd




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
