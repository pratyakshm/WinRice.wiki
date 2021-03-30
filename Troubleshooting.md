# Index
[Windows Maps showing important service failure](https://github.com/pratyakshm/CleanWin/wiki/_new#windows-maps-important-service-failure)

### Windows Maps important service failure
Windows Maps fails to work properly, with an error similar to "An important service is not service". This happens because the MapsBroker service is disabled.   
To enable back the service, copy paste the below commands one by one into an elevated PowerShell instance:    
``Start-Service MapsBroker``    
``Set-Service MapsBroker -StartupType Automatic``   
Once the commands are executed successfully, Maps shall no longer face this issue.