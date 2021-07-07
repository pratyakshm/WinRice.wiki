## Contents
 - [Description](#-description---what-is-cleanwin)
 - [How to run](#how-to-run)
 - [List of tasks](#list-of-tasks)  
 - [Known issues](#known-issues)
 - [Compatibility](#%EF%B8%8F-os-builds-compatibility)   
 - [Microsoft Docs](#%EF%B8%8F-microsoft-docs)
 
&nbsp;

***
## ✨ Description - What is CleanWin?
CleanWin removes a bunch of apps and automates a bunch of tasks that I do in a fresh Windows installation - including hardening privacy but without compromising on features and/or functionality of the OS.
&nbsp;
`
💡 Read documentation properly before running CleanWin
`
## 🚀How to run
   
#### Method 1 (recommended): Running the latest release    
   1. Download the latest release from [Releases](https://github.com/pratyakshm/CleanWin/releases).
   2. Unzip the ZIP file.
   3. Double tap to launch CLI or GUI.
        - CleanWin prebuilt binaries that ship via GitHub releases will not run unless administrator priviliges are provided.

#### Method 2: Running the latest code from main branch

   1. Choose if you want to run CleanWin CLI or GUI.
   2. Copy its corresponding code from the below section.
   3. Paste it into Windows PowerShell (Admin)  
   
  **CLI:**    
   ```
   Invoke-Expression ((New-Object System.Net.WebClient).DownloadString('https://git.io/JmqTS'))
   ```
  **GUI:**      
   ```
   Invoke-Expression ((New-Object System.Net.WebClient).DownloadString('https://git.io/Jqcr0'))
   ```    
⚠️ Code from main branch is not quality tested or validated, as oppossed to prebuilt binaries from GitHub releases. Proceed with caution.   
***

## 📝List of tasks 
[Click here](https://github.com/pratyakshm/CleanWin/wiki/Detailed-list-of-tasks-CleanWin-performs) to check out the list of tasks.

***


## 🤕Known issues
I'm tracking currently known issues [here](https://github.com/pratyakshm/CleanWin/issues/16).

## ⚠️ OS Builds compatibility
CleanWin is officially compatible Windows 10 21H1 and 20H2. CleanWin experimentally supports Windows 11 as well.
Each CleanWin release is tested on a fresh new copy of both Windows 10 Pro Semi Annual and Insider Dev channel. 
   - CleanWin vNext is tested on Windows 10 Pro 21H1 Build 19043.1052 in Semi Annual Servicing Channel and Windows 11 Pro Dev Build 22000.51 in Insider Dev Channel.

## <❤️/> Microsoft Docs
- [Introducing Windows 11](https://blogs.windows.com/windowsexperience/2021/06/24/introducing-windows-11/)
- [Windows 10 Release Information](https://docs.microsoft.com/en-us/windows/release-information/)
- [Windows 10 21H1 "May 2021 Update" - Known Issues tracker](https://docs.microsoft.com/en-us/windows/release-information/status-windows-10-21h1)
- [Windows Blog](https://blogs.windows.com/)

## Advanced usage
  - Run CleanWin with your own custom preset - [Read here](https://github.com/pratyakshm/CleanWin/wiki/Using-a-custom-preset)
