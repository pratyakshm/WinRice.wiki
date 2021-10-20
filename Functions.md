
### Legend
Symbol | Meaning
-------|--------
   🟢  | Runs by default
   🟡  | Runs on user choice
   🔴  | Does not run by default

# Apps & Features

Function     | Default state | Task
-------------|--------------- | ------------
**InstallVCLibs** | 🟢 | Installs Visual C++ libraries and runtimes. These are dependencies for some apps.
**InstallWinGet** | 🟢 | Installs [Windows Package Manager (WinGet)](https://docs.microsoft.com/en-us/windows/package-manager/).
**EnableExperimentsWinGet** | 🟡 | Enable experimental features in WinGet.
**DisableExperimentsWinGet** | 🔴 | Disable experimental features in WinGet.
**MicrosoftStore** | 🟢 | Updates to the new Microsoft Store on Windows 11.
**InstallNanaZip** | 🟢 | Installs [NanaZip](https://github.com/M2Team/NanaZip), an open-source 7-zip derivative that supports the modern context menu.
**UninstallNanaZip** | 🔴 | Uninstalls NanaZip.
**WinGetImport** | 🟡 | Allows the user to [import apps](https://docs.microsoft.com/en-us/windows/package-manager/winget/import); used in conjunction with [winget export](https://docs.microsoft.com/en-us/windows/package-manager/winget/export).
**Winstall** | 🟡 | Runs [Winstall](https://github.com/pratyakshm/WinRice/blob/main/doc/winget/winstall.md), a WinRice exclusive feature.
**InstallHEVC** | 🟢 | Installs HEVC Video Extensions that are used by some inbox apps to play HEVC content.
**UninstallHEVC** | 🔴 | Uninstalls HEVC Video Extensions.
**Widgets** | 🟡 | If configured by user, it removes Widgets functionality from Windows 11. If not configured, it will update Widgets to a more recent build if not already updated.
**InstallFonts** | 🟢 | Installs [Cascadia Code](https://github.com/microsoft/cascadia-code) font, used in Windows Terminal.
**UninstallFonts** | 🔴 | Uninstalls Cascadia Code font.
**EnableWSL** | 🟡 | Installs [Windows Subsystem for Linux ](https://docs.microsoft.com/en-us/windows/wsl/about).
**DisableWSL** | 🔴 | Uninstalls Windows Subsystem for Linux.
**EnabledotNET3.5** | 🟡 | Enables dotNET 3.5 which is used by legacy programs.
**DisabledotNET3.5** | 🔴 | Disables dotNET 3.5.
**EnableSandbox** | 🟡 | Enables [Windows Sandbox](https://docs.microsoft.com/en-us/windows/security/threat-protection/windows-sandbox/windows-sandbox-overview).
**DisableSandbox** | 🔴 | Disables Windows Sandbox.
**UninstallApps** | 🟡 | Uninstalls apps using one of three different methods: CLI, GUI or Lists. [Read more](https://github.com/pratyakshm/WinRice/blob/main/doc/App-uninstallation.md).
**WebApps** | 🟢 | Removes Office online web apps.
**UninstallConnect** | 🟢 | Uninstalls the Connect app. Even though Connect does not ship with newer Windows releases anymore, I have still kept this function for backward compat, more specifically for users who have upgraded from Windows 10 1909 or an older version.
**UnpinStartTiles** | 🟢 | [Windows 10 only] Unpins all apps / tiles from Start menu.
**UnpinAppsFromTaskbar** | 🟢 | Unpins Edge, Mail, Microsoft Store, Office, Teams, and Xbox apps from taskbar.
**UninstallOneDrive** | 🟡 | Uninstalls Microsoft OneDrive desktop client.
**InstallOneDrive** | 🔴 | Installs Microsoft OneDrive desktop client.
**UninstallFeatures** | 🟡 | Uninstalls mostly-used optional features. List includes: [tap here](https://github.com/pratyakshm/WinRice/blob/main/doc/Features.md#features-uninstalled).
**InstallFeatures** | 🔴 | Re-installs are features uninstalled by **UninstallFeatures** function.
**SetPhotoViewerAssociation** | 🔴 | Adds Windows Photo Viewer (classic desktop program) to the list of apps that can open photos.
**UnsetPhotoViewerAssociation** | 🔴 | Reverts changes performed by **SetPhotoViewerAssociation**

&nbsp;

***

&nbsp;

# Privacy & Security 

### General
Function     | Default state | Task
-------------|--------------- | ------------
**DisableAdvertisingID** | 🟢 | Turns off Advertising ID
**EnableAdvertisingID**  | 🔴 | Turns on Advertising ID
**DisableLangAccess** | 🟢 | Restricts websites ability to personalize content delivered to you by accessing your language list
**EnableLangAccess**  | 🔴 | Allows websites to personalize content delivered to you by accessing your language list
**HideSuggestedContentInSettings** | 🟢 | Turns off Suggested content from appearing in Settings app
**ShowSuggestedContentInSettings**  | 🔴 | Turns on Suggested content to appear in Settings app

### Speech
Function     | Default state | Task
-------------|--------------- | ------------
**DisableSpeechRecognition** | 🟢 | Turns off online speech recognition, which uses your voice for apps using Microsoft's online speech recognition technology.
**EnableSpeechRecognition** | 🔴 | Turns on online speech recognition, which uses your voice for apps using Microsoft's online speech recognition technology.

### Inking and typing personalization
Function     | Default state | Task
-------------|--------------- | ------------
**DisableInkHarvesting** | 🟢 | Turns off inking and typing personalization, which learns from your typing and creates a personal dictionary.
**EnableInkHarvesting**  | 🔴 | Turns on inking and typing personalization, which learns from your typing and creates a personal dictionary.

### Diagnostics and feedback
Function     | Default state | Task
-------------|--------------- | ------------
**DisableTailoredExperiences** | 🟢 | Restricts Microsoft from using your diagnostic data for personalized tips, ads and recommendations.
**EnableTailoredExperiences**  | 🔴 | Lets Microsoft use your diagnostic data for personalized tips, ads and recommendations.
**DisableTelemetry**           | 🟢 | Prevents your device from sending diagnostic data to Microsoft. 
**EnableTelemetry**            | 🔴 | Configures your device to send diagnostic data to Microsoft.

### Activity History
Function     | Default state | Task
-------------|--------------- | ------------
**DisableActivityHistory** | 🟢 | Does not store your activity on your device.
**EnableActivityHistory** | 🔴 | Stores your activity on your device.


## Others

## Automatic login after an update
Function     | Default state | Task
-------------|--------------- | ------------
**AutoLoginPostUpdate** | 🟢 | Automatically login to last-active user account after the device is restarted after finishing a Windows Update.
**StayOnLockscreenPostUpdate**  | 🔴 | Stay on lock screen after the device is restarted after finishing a Windows Update.

## Ads
Function     | Default state | Task
-------------|--------------- | ------------
**HideSuggestedContentInStart** | 🟢 | Turns off ads from appearing in Start menu.
**ShowSuggestedContentInStart**  | 🔴 | Turns on ads in Start menu.
**DisableSilentInstallApps** | 🟢 | Turns off silent installation of recommended apps. **Warning:** This setting WILL affect installation of OEM apps. Hence it is strongly recommended to keep your device and apps up-to-date before using WinRice.
**EnableSilentInstallApps**  | 🔴 | Turns on silent installation of recommended apps.

### Background apps
Function     | Default state | Task
-------------|--------------- | ------------
**DisableBackgroundApps** | 🟢 | Turns off background activity of all UWP apps
**EnableBackgroundApps**  | 🔴 | Turns on background activity of all UWP apps

## Clipboard history
Function     | Default state | Task
-------------|--------------- | ------------
**EnableClipboard** | 🟢 | Configures your device to remember your clipboard history which can be accessed using Windows + V. Clipboard data stays on device.
**DisableClipboard**  | 🔴 | Turns off Clipboard History.

### Error reporting
Function     | Default state | Task
-------------|--------------- | ------------
**DisableErrorReporting** | 🟢 | Turns off Windows Error Reporting.
**EnableErrorReporting**  | 🔴 | Turns on Windows Error Reporting.

### Feedback notifications
Function     | Default state | Task
-------------|--------------- | ------------
**DisableFeedback** | 🟢 | Turns off notifications asking for feedback of your Windows experience.
**EnableFeedback**  | 🔴 | Turns on notifications asking for feedback of your Windows experience.

### Location permissions
Function     | Default state | Task
-------------|--------------- | ------------
**DisableLocationTracking** | 🟢 | Turns off location tracking and location permission for all apps.
**EnableLocationTracking**  | 🔴 | Turns on location tracking and location permission for all apps.
