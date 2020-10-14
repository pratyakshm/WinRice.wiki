### Logging:
If you'd like to store output from the script execution, you can do so using -log parameter followed by a filename of the log file you want to create. For example:

`powershell.exe -NoProfile -ExecutionPolicy Bypass -File CleanWin.ps1 -log myoutput.log`  

The logging is done using PowerShell Start-Transcript cmdlet, which writes extra information about current environment (date, machine and user name, command used for execution etc.) to the beginning of the file and logs both standard output and standard error streams.