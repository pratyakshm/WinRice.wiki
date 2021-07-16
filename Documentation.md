## Contents
 - [Description](#-description---what-is-cleanwin)
 - [Prerequisites](#%EF%B8%8F-prerequisites)
 - [How to run](#-how-to-run)
 - [List of tasks](#-list-of-tasks)  
 - [Known issues](#-known-issues)
 - [Compatibility](#%EF%B8%8F-os-builds-compatibility)   
 - [Microsoft Docs](#%EF%B8%8F-microsoft-docs)
 
&nbsp;

***
## ✨ Description - What is CleanWin?
CleanWin removes a bunch of apps and automates a bunch of tasks that I do in a fresh Windows installation - including hardening privacy but without compromising on features and/or functionality of the OS.
&nbsp;

***

## ✔️ Prerequisites
### Windows Terminal  
Get it from [Microsoft Store](https://www.microsoft.com/store/productId/9N0DX20HK701) (recommended method for automatic updates).  
Other installation methods include: 
   - Getting the latest release from [GitHub](https://github.com/microsoft/terminal/releases)
   - Windows Package Manager CLI (winget): ``winget install --id=Microsoft.WindowsTerminal --source winget``   
### Windows version
CleanWin runs on the most recent Windows versions:
- Windows 10 21H1 
- Windows 11 21H2  
Windows Pro or up is recommended for all features to work.  
Older Windows versions are not supported.
### Internet connection
CleanWin needs an active internet connection for all features to work as documented.

***

## 🚀 How to run
### You can use either of the two following methods:
### 1. Main branch (recommended)
Open Windows Terminal as Administrator.  
To run **CLI**, paste  
`Invoke-Expression ((New-Object System.Net.WebClient).DownloadString('https://git.io/JmqTS'))`   
Or to run **GUI**, paste  
`Invoke-Expression ((New-Object System.Net.WebClient).DownloadString('https://git.io/Jqcr0'))`   
**Warning:** Its strongly recommended that users run CLI, since GUI is in maintenance mode.
### 2. GitHub release
   It's simple - tap [this link](https://github.com/pratyakshm/CleanWin/releases/latest) to get to the latest release or browse all releases [here](https://github.com/pratyakshm/CleanWin/releases).  

***

## 🤕 Known issues
I'm tracking currently known issues [here](https://github.com/pratyakshm/CleanWin/issues/16).

***

## License
[GPL version 3](https://github.com/pratyakshm/CleanWin/blob/main/LICENSE) ©️ Pratyaksh Mehrotra ([@pratyakshm](https://github.com/pratyakshm)).

***

## <❤️/> Microsoft Docs
- [Introducing Windows 11](https://blogs.windows.com/windowsexperience/2021/06/24/introducing-windows-11/)
- [Windows 10 Release Information](https://docs.microsoft.com/en-us/windows/release-information/)
- [Windows 10 21H1 "May 2021 Update" - Known Issues tracker](https://docs.microsoft.com/en-us/windows/release-information/status-windows-10-21h1)
- [Windows Blog](https://blogs.windows.com/)

## Advanced usage
  - Run CleanWin with your own custom preset - [Read here](https://github.com/pratyakshm/CleanWin/wiki/Using-a-custom-preset)
