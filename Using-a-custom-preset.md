# What is a custom preset?
A custom preset is your own defined set of functions that will be called when the script runs. CleanWin-CLI supports this just as any other PowerShell script.   

 There are a lot of reasons why customizing presets can be useful. This especially comes in very handy when you want only a set of functions that you define to run, instead of running the entire script. Other reasons of customizing preset might be reverting changes done by CleanWin.


## Customizing the preset
1. Copy paste the below command into PowerShell to download the latest code
   ```
    curl -O https://raw.githubusercontent.com/pratyakshm/CleanWin/main/CW-CLI.ps1
    ```
1. Edit the CW-CLI.ps1 file using your desired text editor of choice.
2. Comment (#) the functions you don't want to run.  
For example, 
If ```DisableActivityHistory``` has a ```#``` before it, that function won't be called.   
If ```DisableActivityHistory``` does NOT have a # before it, it will be called.   
3. Once done customizing presets, save the file.


## Running the code
Check your ExecutionPolicy using PowerShell (Admin) using the following command:    
``` 
Get-ExecutionPolicy 
```

By default, ExecutionPolicy is set to Restricted on all PCs.   
Even though unrestricting ExecutionPolicy is compulsory for CleanWin to run, doing so has proved to increase malware attack surface.   
Thus, it is strongly recommended to bypass the ExecutionPolicy only for the current process. This means, only the active PowerShell window (which will run CleanWin) will bypass the ExecutionPolicy, whereas it will still be enforced everywhere else in the system.
This is more secure than setting ExecutionPolicy to Unrestricted systemwide.  

Use the following command to bypass ExecutionPolicy only for the current process:
``` 
Set-ExecutionPolicy Bypass -Scope Process -Force 
```

In PowerShell, ```Set-Location``` or ```cd``` to where the customized CW-CLI.ps1 file is, using the ```cd``` command.    
Ensuring you're in the same directory, use ```.\CW-CLI.ps1``` to run the script.


