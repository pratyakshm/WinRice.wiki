
### Legend
Symbol | Meaning
-------|--------
   🟢  | Runs by default
   🟡  | Runs on user choice
   🔴  | Does not run by default

## Functions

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
