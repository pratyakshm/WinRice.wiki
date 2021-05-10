## Contents
 - [Description](#-description---what-is-cleanwin)
 - [How to run](#-how-to-run)
 - [List of tasks](#-list-of-tasks)  
 - [Compatibility](#%EF%B8%8F-compatibility)   
 - [Testing](#-testing)
 - [Frequently Asked Questions](#-faq-frequently-asked-questions)
 - [Discussion](#-discussion)
 
&nbsp;

## ✨ Description - What is CleanWin?
Probably the simplest and most straight forward project on 🌍 that makes Windows 10 so fast - its beyond your imagination.
&nbsp;

## 🚀 How to run
1. Download the zip file from the latest [GitHub Release](https://github.com/pratyakshm/CleanWin)
2. Launch the executable and give it administrator privileges when asked.

&nbsp;

## 📝List of tasks 
This section contains the list of tasks that CleanWin performs. They're grouped in the following categories:

### Apps & Features
<details>
  <summary>Apps</summary>

  - Apps installed:
    - Windows Package Manager ([GitHub](https://github.com/microsoft/winget-cli/))
    - [7-zip](https://www.7-zip.org/)
    - Install your desired apps using [Winstall](https://github.com/pratyakshm/CleanWin/wiki/Winstall:-Installing-your-own-set-of-apps-using-a-simple-list).

  - Apps uninstalled:
    - 3D Viewer   
    - Alarms & Clock
    - Cortana  
    - Camera  
    - Connect
    - Feedback Hub 
    - Films & TV  
    - Get Help      
    - Get started  
    - Groove Music 
    - Mail and Calendar  
    - Messaging  
    - Maps  
    - Microsoft OneDrive (64-bit variants can also be uninstalled)
    - Microsoft News  
    - Microsoft Solitaire Collection  
    - Mixed Reality Portal
    - Network Speed Test
    - OneConnect  
    - OneNote  
    - Office
    - Office Lens
    - Paint 3D  
    - Power Automate Desktop
    - Print 3D
    - People  
    - Sway
    - Snip & Sketch
    - Sticky Notes  
    - Skype
    - Voice Recorder
    - Windows Terminal
    - Whiteboard
    - Weather
    - Xbox
    - Xbox Game bar
    - Your Phone
  - More changes include:
    - Turn off automatic/silent installation of "suggested apps" / bloatware in layman's terms.
</details>

<details>
  <summary>Features</summary>

  - Features installed:
    - Windows Subsystem for Linux
    - dotNET 3.5 


  - Features uninstalled:
    - Hello Face
    - Internet Explorer
    - Math Recognizer
    - Microsoft Paint (Desktop app)
    - OpenSSH Client
    - PowerShell ISE
    - Quick Assist
    - Steps Recorder
    - Snipping Tool
    - Work Folders
    - Windows Media Player
    - WordPad
    - Windows Fax & Scan
    - XPS Viewer
    - XPS Printer
</details>


### Privacy & Security
<details><summary>Privacy</summary>

#### Turn off the following:
  - Activity History
  - Advertising ID 
  - App suggestions
  - Feedback
  - Inking personalization
  - Location tracking 
  - Maps updates
  - Online speech recognition
  - Tailored Experiences
  - Telemetry
  - Websites' access to language list to provide loaclly relevant content
  </details>

<details><summary>Security</summary>

  - Turn on auto login post restart after Windows is updated.
  - Turn off Meltdown compatibility.
</details>



### Tasks & Services
<details>
  <summary>Tasks</summary>

#### Turn off the following tasks:
- Consolidator
- DmClient
- DmClientOnScenarioDownload
- Disk Diagnostics Data Collector
- Disk Defragmentation (optional)
- Feedback Notifications task
- Microsoft Compatibility Appraiser
- ProgramDataUpdater
- QueueReporting
- UsbCeip
  </details>

<details><summary>Services</summary>

#### Turn off the following services:
- DiagTrack
- DMWAppPushService
- SysMain
- RetailDemo
- diagnosticshub.standardcollector.service
- MapsBroker
- NetTcpPortSharing
- RemoteRegistry
- SharedAccess
- TrkWks
</details>

<details><summary>Windows Update</summary>

- Setup Windows Update with the following settings:
  - Turn off automatic updates
  - Do not auto restart PC if users are signed in
  - Delay feature updates by 20 days
  - Delay quality updates by 4 days
  - Turn off re-installation of bloatware after feature update
  - Set Windows Update to download updates only from Microsoft's servers by turning off Delivery through P2P and LAN

- Reset Windows Update is also available for users who want to switch back to stock Windows Update settings.

  </details>

  <details><summary>More changes</summary>

  - Turn off AutoPlay
  - Turn off Autorun
  - Turn off Reserved Storage
    - This setting will only take place after an update is installed.
  - Set BIOS time to UTC
  </details>

</details>


### Windows Explorer
<details><summary>Cleanup</summary>

#### Hide/cleanup the following:
  -  3D Objects
  -  Cortana button
  -  Meet now button
  -  News and interests
  -  Search bar
  -  Task View button</details>
<details><summary>Improvements</summary>

  - Set This PC as default view
  - Turn off sticky keys prompt
  - Use Print Screen key to open Snip & Sketch overlay
</details>

&nbsp;


## ⚠️ Compatibility
CleanWin is officially compatible with Windows 10 20H2 and Windows 10 21H1. Every CleanWin release is tested for compatibility conflicts and issues.
CleanWin could be working on older Windows builds, but isn't officially tested or supported.
To know more about the testing phase, please read [testing section here](#-testing).

&nbsp;

## 🧪 Testing
Each CleanWin release is tested on a fresh new copy of Windows 10 Pro with build (the latest available RTM revision). 
   - CleanWin v0.3.7.1 is tested on Windows 10 Pro 20H2 Build 19042.964 in Semi Annual Servicing Channel and Windows 10 Pro Dev Build 21376 in Dev Channel.
