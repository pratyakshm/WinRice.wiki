## Contents
 - [Description](#-description)
 - [How to run](#-how-to-run)
 - [List of tasks](#-list-of-tasks)  
 - [Compatibility](#%EF%B8%8F-compatibility)
 - [Frequently Asked Questions](#-faq-frequently-asked-questions)
 - [Discussion](#-discussion)
 
&nbsp;

## ✨ Description
CleanWin project aims to detox and tweak Windows 10, its recommended to run this after a fresh installation or upgrade of Windows.

&nbsp;

## 🚀 How to run
1. Download your desired executable (.exe) file from the latest [GitHub Release](https://github.com/pratyakshm/CleanWin/releases/tag/0.3.2).
2. Launch the executable and give it administrator privileges when asked.

&nbsp;

## 📝 List of tasks
This section contains the list of tasks that are performed by this script. They're grouped in the following categories:
<details>
<summary>Apps</summary>
List of apps removed by default:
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
  <br><br> List of apps removed (optional):
  <br>Camera
  <br>Groove Music
  <br>Skype
  <br>Your Phone
  <br><br>List of apps installed (optional):
  <br>Chocolatey package manager
  <br>7-zip<br>Microsoft PowerToys<br>Revo Uninstaller<br>VLC Media Player</details>
<details>
 <summary>Optional features</summary>
  Turn on Windows Subsystem for Linux (optional)<br>Turn on Virtual Machine (optional)<br>Turn on Hyper-V (optional)<br>Turn on dotNET 3.5 (optional)<br>Turn off Internet Explorer<br>Turn off Work Folders<br>Turn off Windows Hello Face<br>Turn off Math Recognizer
</details>
<details>
 <summary>Privacy</summary>
  Turn off all data collection/telemetry (optional)
  <br>O&OShutup10 config (optional)
  <br>Turn off maps updates
  <br>Turn off feedback
  <br>Turn off advertising ID
  <br>Turn off location tracking
  <br>Turn off background apps
  <br>Turn off speech recognition and access to language list for personalization
</details>
<details>
<summary>Security</summary>
  Turn on automatic login when PC restarts after installing a Windows Update
  <br>Turn off Server Message Block
  <br>Turn off Meltdown compatibility flag
</details>   
<details>
 <summary>Services</summary>
  Turn off automatic Windows updates (optional)
  <br>Turn off Windows Update delivery via P2P and LAN
  <br>Turn off AutoPlay
  <br>Turn off Autorun
  <br>Turn off disk defragmentation (user-choice basis)
  <br>Set BIOS time to UTC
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
CleanWin is compatible with the Windows 10 October 2020 update.  
It could be working on older Windows builds, but it is neither officially tested nor supported.

&nbsp;

## 💬 Discussion
Below are the links to my Telegram group & channel so you can receive updates on my work and discuss about CleanWin and technology in general!  
[Channel](https://t.me/PratyakshProjects) | [Group](https://t.me/PratyakshChat)

&nbsp;

[Back to top](#contents)