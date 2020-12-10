## Contents
 - [Description](#-description)
 - [How to run](#-how-to-run)
 - [List of tasks](#-list-of-tasks)  
 - [Compatibility](#%EF%B8%8F-compatibility)   
 - [Testing](#-testing)
 - [Frequently Asked Questions](#-faq-frequently-asked-questions)
 - [Discussion](#-discussion)
 
&nbsp;

## ✨ Description
CleanWin is a project aimed to make a better Windows 10 for everyone. Please go through the [List of tasks below](#-list-of-tasks) to know what it does.

&nbsp;

## 🚀 How to run
1. Download your desired executable (.exe) file from the latest [GitHub Release](https://github.com/pratyakshm/CleanWin/releases/tag/0.3.2).
2. Launch the executable and give it administrator privileges when asked.

&nbsp;

## 📝 List of tasks:
This section contains the list of tasks that CleanWin performs. They're grouped in the following categories (sorted by alphabetical order):
<details>
<summary>Apps & Features</summary>
Apps removed (default):
  <br>3D Viewer   
  <br>Alarms
  <br>Cortana  
  <br>Feedback Hub 
  <br>Get Help      
  <br>Get started  
  <br>Mail and Calendar  
  <br>Messaging  
  <br>Maps  
  <br>Microsoft News  
  <br>Microsoft Solitaire Collection  
  <br>Mixed Reality Portal
  <br>Movies & TV  
  <br>OneConnect  
  <br>OneNote  
  <br>Office
  <br>Office Lens
  <br>Paint 3D  
  <br>People  
  <br>Sway  
  <br>Sticky Notes  
  <br>Whiteboard
  <br>Xbox
  <br>Xbox Game bar
  <br><br>Apps removed (optional):
  <br>Camera
  <br>Groove Music
  <br>Skype
  <br>Your Phone
  <br><br>Apps installed:
  <br>Windows Package Manager
  <br>7-zip<br>Microsoft PowerToys (optional)<br>Revo Uninstaller (optional)<br>VLC Media Player (optional)
  <br><br>Optional features:
  <br>Turn on Windows Subsystem for Linux (optional)
  <br>Turn on Hyper-V (optional)
  <br>Turn on Virtual Machine (optional)
  <br>Turn on dotNET 3.5 (optional)
  <br>Turn off Internet Explorer
  <br>Turn off Math Recognizer 
  <br>Turn off Windows Hello Face
  <br>Turn off Work Folders
</details>

<details>
 <summary>Privacy & Security</summary>
  Privacy:
  <br>Turn off data collection/telemetry (level full, optional)
  <br>O&OShutup10 config (optional)
  <br>Turn off maps updates
  <br>Turn off feedback
  <br>Turn off advertising ID
  <br>Turn off location tracking
  <br>Turn off background apps
  <br>Turn off speech recognition and access to language list for personalization
  <br>Turn on automatic login when PC restarts after installing a Windows Update
  <br><br>Security:
  <br>Turn off Server Message Block
  <br>Turn off Meltdown compatibility flag
</details>

<details>
 <summary>Tasks & Services</summary>
  Services:
  <br>Turn off automatic Windows updates (optional)
  <br>Turn off Windows Update delivery via P2P and LAN
  <br>Turn off AutoPlay
  <br>Turn off Autorun
  <br>Turn off disk defragmentation (optional)
  <br>Set BIOS time to UTC
  <br><br>Tasks:
  <br>Turn off Consolidator
  <br>Turn off DmClient
  <br>Turn off DmClientOnScenarioDownload
  <br>Turn off Disk Diagnostics Data Collector
  <br>Turn off Disk Defragmentation (optional)
  <br>Turn off Feedback Notifications task
  <br>Turn off Microsoft Compatibility Appraiser
  <br>Turn off ProgramDataUpdater
  <br>Turn off QueueReporting
  <br>Turn off UsbCeip
</details>

<details>
 <summary>Windows Explorer</summary>
  Set Explorer to open This PC instead of Quick access
  <br>Turn off sticky keys prompt
  <br>Use Print Screen key to open Snip & Sketch overlay
  <br>Hide 3D Objects tabs from This PC and Quick Access
  <br>Hide task view icon from taskbar
  <br>Hide Cortana icon from taskbar
  <br>Hide search bar from taskbar
  <br>Show seconds in taskbar clock (optional)
  <br>Show verbose status
</details>

&nbsp;

## 👩‍💻 Is it possible to install my own set of apps using a custom list?
Yes, CleanWin now supports this feature. To use this, create a file called winstall.txt with your desired app monikers. You may take a look at this [sample winstall](https://raw.githubusercontent.com/pratyakshm/CleanWin/main/files/sample-winstall.txt) file to get an idea of how to do that. Ensure that winstall.txt is placed in the same directory as CleanWin. When CleanWin is running, it will ask if you want to install apps using custom winstall.txt file. Say "Y" to that to proceed. 

&nbsp;

## ⚠️ Compatibility
CleanWin is officially compatible with the Windows 10 October 2020 update. Every CleanWin release is tested for compatibility conflicts and issues.
It could be working on older Windows builds, but isn't officially tested.
To know more about the testing phase, please read [testing section here](#-testing).

&nbsp;

## 🧪 Testing
Every CleanWin release is tested on the latest Windows 10 Pro or Enterprise RTM builds, with all available revisions upreved and updates patched. My PC is relatively less powerful (specs: i3-2100, 4GB DDR3 RAM, HD2000 iGPU) so its really difficult to test given the conditions. If somebody is willing to test CleanWin releases (in VM), please reach out to me via [Email](mailto:pratyakshm@protonmail.com) or [Telegram](https://t.me/pratyakshm). Please note that the testing phase isn't as simplified or easy as you might think, as long as you're not willing to exactly do what it requires (like using the latest Build with all the latest updates applied), you're not recommended to test. I do not want people to just fresh install a copy of latest RTM release in VM, do no updates and run the executables. Better not test in that case.

## 💬 Discussion
Below are the links to my Telegram group & channel so you can receive updates on my work and discuss about CleanWin and technology in general!  
[Channel](https://t.me/PratyakshProjects) | [Group](https://t.me/PratyakshChat)

&nbsp;

[Back to top](#contents)