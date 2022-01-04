## Description
This document contains a comprehensible and detailed list of all the functions that WinRice consists of, and their jobs.


### Legend
* 🟩 Runs by default  
* 🟨 Is configured by user during runtime
* 🟥 Does not run by default
* 🟪 Conditional run 

# Apps & Features

Function     | State | Job
-------------|--------------- | ------------
**InstallVCLibs** | 🟩 | Installs Visual C++ libraries and runtimes. These are dependencies for some apps.
**InstallWinGet** | 🟩 | Installs [Windows Package Manager (WinGet)](https://docs.microsoft.com/en-us/windows/package-manager/).
**MicrosoftStore** | 🟩 | Updates to the new Microsoft Store on Windows 11.
**InstallNanaZip** | 🟩 | Installs [NanaZip](https://github.com/M2Team/NanaZip), an open-source 7-zip derivative that supports the modern context menu.
**UninstallNanaZip** | 🟥 | Uninstalls NanaZip.
**WinGetImport** | 🟨 | Allows the user to [import apps](https://docs.microsoft.com/en-us/windows/package-manager/winget/import); used in conjunction with [winget export](https://docs.microsoft.com/en-us/windows/package-manager/winget/export).
**Winstall** | 🟨 | Runs [Winstall](https://github.com/pratyakshm/WinRice/blob/main/doc/winget/winstall.md), a WinRice exclusive feature.
**InstallHEVC** | 🟩 | Installs HEVC Video Extensions that are used by some inbox apps to play HEVC content.
**UninstallHEVC** | 🟥 | Uninstalls HEVC Video Extensions.
**Widgets** | 🟨 | If configured by user, it removes Widgets functionality from Windows 11. If not configured, it will update Widgets to a more recent build if not already updated.
**EnableWSL** | 🟨 | Installs [Windows Subsystem for Linux ](https://docs.microsoft.com/en-us/windows/wsl/about).
**DisableWSL** | 🟥 | Uninstalls Windows Subsystem for Linux.
**EnabledotNET3.5** | 🟨 | Enables dotNET 3.5 which is used by legacy programs.
**DisabledotNET3.5** | 🟥 | Disables dotNET 3.5.
**EnableSandbox** | 🟨 | Enables [Windows Sandbox](https://docs.microsoft.com/en-us/windows/security/threat-protection/windows-sandbox/windows-sandbox-overview).
**DisableSandbox** | 🟥 | Disables Windows Sandbox.
**UninstallApps** | 🟨 | Uninstalls apps using one of three different methods: CLI, GUI or Lists. [Read more](https://github.com/pratyakshm/WinRice/blob/main/doc/App-uninstallation.md).
**WebApps** | 🟩 | Removes Office online web apps.
**UninstallConnect** | 🟩 | Uninstalls the Connect app. Even though Connect does not ship with newer Windows releases anymore, I have still kept this function for backward compat, more specifically for users who have upgraded from Windows 10 1909 or an older version.
**UnpinStartTiles** | 🟩 | [Windows 10 only] Unpins all apps / tiles from Start menu.
**UnpinAppsFromTaskbar** | 🟩 | Unpins Edge, Mail, Microsoft Store, Office, Teams, and Xbox apps from taskbar.
**UninstallOneDrive** | 🟨 | Uninstalls Microsoft OneDrive desktop client.
**InstallOneDrive** | 🟥 | Installs Microsoft OneDrive desktop client.
**UninstallFeatures** | 🟨 | Uninstalls mostly-used optional features. List includes: [tap here](https://github.com/pratyakshm/WinRice/blob/main/doc/Features.md#features-uninstalled).
**InstallFeatures** | 🟥 | Re-installs are features uninstalled by **UninstallFeatures** function.

&nbsp;

***

&nbsp;

# Privacy

Function     | State | Job
-------------|--------------- | ------------
**DisableActivityHistory** | 🟩 | Does not store your activity on your device.
**EnableActivityHistory** | 🟥 | Stores your activity on your device.
**DisableAdvertisingID** | 🟩 | Turns off Advertising ID
**EnableAdvertisingID**  | 🟥 | Turns on Advertising ID
**DisableBackgroundApps** | 🟩 | Turns off background activity of all UWP apps
**EnableBackgroundApps**  | 🟥 | Turns on background activity of all UWP apps
**DisableErrorReporting** | 🟩 | Turns off Windows Error Reporting.
**EnableErrorReporting**  | 🟥 | Turns on Windows Error Reporting.
**DisableFeedback** | 🟩 | Turns off notifications asking for feedback of your Windows experience.
**EnableFeedback**  | 🟥 | Turns on notifications asking for feedback of your Windows experience.
**DisableInkHarvesting** | 🟩 | Turns off inking and typing personalization, which learns from your typing and creates a personal dictionary.
**EnableInkHarvesting**  | 🟥 | Turns on inking and typing personalization, which learns from your typing and creates a personal dictionary.
**DisableLangAccess** | 🟩 | Restricts websites ability to personalize content delivered to you by accessing your language list
**EnableLangAccess**  | 🟥 | Allows websites to personalize content delivered to you by accessing your language list
**DisableLocationTracking** | 🟩 | Turns off location tracking and location permission for all apps.
**EnableLocationTracking**  | 🟥 | Turns on location tracking and location permission for all apps.
**DisableMapUpdates** | 🟩 | Turns off automatic updates of offline maps.
**EnableMapsUpdates**  | 🟥 | Turns on automatic updates of offline maps.
**DisableSpeechRecognition** | 🟩 | Turns off online speech recognition, which uses your voice for apps using Microsoft's online speech recognition technology.
**EnableSpeechRecognition** | 🟥 | Turns on online speech recognition, which uses your voice for apps using Microsoft's online speech recognition technology.
**DisableSilentInstallApps** | 🟩 | Turns off silent installation of recommended apps. **Warning:** This setting WILL affect installation of OEM apps. Hence it is strongly recommended to keep your device and apps up-to-date before using WinRice.
**EnableSilentInstallApps**  | 🟥 | Turns on silent installation of recommended apps.
**HideSuggestedContentInSettings** | 🟩 | Turns off Suggested content from appearing in Settings app
**ShowSuggestedContentInSettings**  | 🟥 | Turns on Suggested content to appear in Settings app
**HideSuggestedContentInStart** | 🟩 | Turns off ads from appearing in Start menu.
**ShowSuggestedContentInStart**  | 🟥 | Turns on ads in Start menu.
**DisableTailoredExperiences** | 🟩 | Restricts Microsoft from using your diagnostic data for personalized tips, ads and recommendations.
**EnableTailoredExperiences**  | 🟥 | Lets Microsoft use your diagnostic data for personalized tips, ads and recommendations.
**DisableTelemetry**           | 🟩 | Prevents your device from sending diagnostic data to Microsoft. 
**EnableTelemetry**            | 🟥 | Configures your device to send diagnostic data to Microsoft.
**EnableClipboard** | 🟩 | Configures your device to remember your clipboard history which can be accessed using Windows + V. Clipboard data stays on device.
**DisableClipboard**  | 🟥 | Turns off Clipboard History.
**AutoLoginPostUpdate** | 🟩 | Automatically login to last-active user account after the device is restarted after finishing a Windows Update.
**StayOnLockscreenPostUpdate**  | 🟥 | Stay on lock screen after the device is restarted after finishing a Windows Update.

&nbsp;
***
&nbsp;

# Security
Function     | State | Job
-------------|---------------|------------
**DisableVBS** | 🟪 | This function disables Virtualization-based security on devices that do not natively support MBEC. [Read more](https://github.com/pratyakshm/WinRice/blob/main/doc/Main-brief.md#virtualization-based-security).
**EnableVBS** | 🟥 | Enables Virtualization-based security.
**DisableCredentialCache** | 🟩 | Disables Windows credential caching. [Read more](https://github.com/pratyakshm/WinRice/blob/main/doc/Main-brief.md#windows-wdigest-credential-caching).
**EnableCredentialCache** | 🟥 | Enables Windows credential caching.
**DisableLLMNR** | 🟩 | Disables Link-Local Multicast Name Resolution. [Read more](https://www.blackhillsinfosec.com/how-to-disable-llmnr-why-you-want-to/).
**EnableLLMNR** | 🟥 | Enables Link-Local Multicast Name Resolution.

&nbsp;
***
&nbsp;

# Tasks & Services
Function     | State | Job
-------------|---------------|------------
**EnableStorageSense** | 🟩 | Turns on Storage Sense.
**DisableStorageSense** | 🟥 | Turns off Storage Sense.
**DisableReservedStorage** | 🟩 | Turns off Reserved storage.
**EnableReservedStorage** | 🟥 | Turns on Reserved storage.
**DisableAutoplay** | 🟩 | Turns off AutoPlay.
**EnableAutoplay** | 🟥 | Turns on AutoPlay.
**DisableAutorun** | 🟩 | Turns off Autorun.
**EnableAutorun** | 🟥 | Turns on Autorun
**DisableHibernation** | 🟩 | Turns off Hibernation only on desktops
**EnableHibernation** | 🟥 | Turns on Hibernation.
**SetBIOSTimeUTC** | 🟩 | Sets BIOS time to UTC.
**SetBIOSTimeLocal** | 🟥 | Sets BIOS time to local time.
**EnableNumLock** | 🟩 | Enables <kbd>Num lock</kbd> key on startup.
**DisableNumLock** | 🟥 | Disables <kbd>Num lock</kbd> key on startup.
**DisableServices** | 🟩 | Turns off DiagTrack and SysMain services and sets their startup type to disabled.
**EnableServices** | 🟥 | Reverts changes done by ``DisableServices``.
**DisableTasks** | 🟩 | Turns off [these tasks](https://github.com/pratyakshm/WinRice/blob/main/doc/Features.md#turn-off-the-following-tasks).
**DisableTasks** | 🟥 | Reverts changes done by ``DisableTasks``.
**SetupWindowsUpdate** | 🟩 | Sets up Windows Update policies with [these rules](https://github.com/pratyakshm/WinRice/blob/main/doc/Features.md#setup-windows-update).
**ResetWindowsUpdate** | 🟥 | Resets all Windows Update policies.
**EnablePowerdownAfterShutdown** | 🟩 | Fully powers down your computer on shut down where it is "Safe to unplug the power cable" which also stops a few specific laptops from automatically starting up after a shutdown. This registry edit isn't officially documented.
**DisablePowerdownAfterShutdown** | 🟥 | Reverts the full power down change by ``EnablePowerdownAfterShutdown``.

&nbsp;
***
&nbsp;

# Windows Explorer
Function     | State | Job
-------------|--------------- | ------------
**EnablePrtScrToSnip** | 🟩 | Opens screen snipping when <kbd>Prt Scr</kbd> is pressed.
**DisablePrtScrToSnip** | 🟥 | Reverts change done by ``EnablePrtScrToSnip``.
**ShowExtensions** | 🟥 | Show extensions of all files.
**HideExtensions** | 🟥 | Hides extensions of all files.
**HideRecentFilesInQuickAccess** | 🟩 | Restricts your recent files from showing up in Quick Access.
**ShowRecentFilesInQuickAccess** | 🟥 | Allows your recent files to show up in Quick Access.
**DisableStickyKeys** | 🟩 | Prevents Sticky keys prompt from launching when <kbd>Shift</kbd> is spammed.
**EnableStickyKeys** | 🟥 | Shows Sticky keys prompt when the <kbd>Shift</kbd> key is spammed.
**SetExplorerThisPC** | 🟩 | Sets ``This PC`` as the default view for File Explorer, so when <kbd>![winlogo](http://i.stack.imgur.com/Rfuw7.png) + E</kbd> is pressed it launches into ``This PC``.
**SetExplorerQuickAccess** | 🟥 | Sets ``Quick Access`` as the default view for File Explorer, so when <kbd>![winlogo](http://i.stack.imgur.com/Rfuw7.png) + E</kbd> is pressed it launches into ``Quick Access``.
**EnableWidgetsItem** | 🟥 | Restores the Widgets icon to Windows 11 Taskbar.
**DisableChatItem** | 🟩 | Hides the Chat icon from Windows 11 Taskbar.
**EnableChatItem** | 🟥 | Restores the Chat icon to Windows 11 Taskbar.
**Hide3DObjects** | 🟩 | Hides 3D Objects folder from File Explorer sidebar. Runs only on Windows 10.
**Restore3DObjects** | 🟥 | Restores 3D Objects folder from File Explorer sidebar. Runs only on Windows 10.
**HideSearchBar** | 🟩 | Hides Search icon (Windows 11) / Search bar (Windows 10) from Taskbar.
**RestoreSearchBar** | 🟥 | Restores Search bar / icon to Taskbar.
**HideTaskView** | 🟩 | Hides Task view icon from Taskbar.
**RestoreTaskView** | 🟥 | Restores Task view icon to Taskbar.
**HideCortana** | 🟩 | Hides Cortana icon from Taskbar.
**RestoreCortana** | 🟥 | Restores Cortana icon to Taskbar.
**HideMeetNow** | 🟩 | Hides the Meet now icon from Taskbar.
**RestoreMeetNow** | 🟥 | Restores the Meet now icon to Taskbar.
**DisableTaskbarFeed** | 🟩 | Hides News and interests from Windows 10 Taskbar.
**EnableTaskbarFeed** | 🟥 | Restores News and interests to Windows 10 Taskbar.

&nbsp;

*** 
&nbsp;

## Feedback
If you have observed an issue with docs or if there are accessibility issues, please consider [filing an issue](https://github.com/pratyakshm/WinRice/issues/new?assignees=pratyakshm&labels=Issue-Docs&template=doc_issue.yaml&title=Docs+issue%3A+).