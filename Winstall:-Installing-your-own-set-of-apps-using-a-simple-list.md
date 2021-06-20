### CleanWin lets you install your desired apps using a simple text file.   
⚠ Winstall depends on 'WinGet' dependency. 
### Various methods to install WinGet (skip this step if you already have WinGet installed)
- **Install WinGet** button in CleanWin GUI
- Join [App Installer Preview](http://aka.ms/winget-InsiderProgram)
- Join [Windows Insider Program](https://insider.windows.com/)
- Manually get the .APPXBUNDLE file on [GitHub Releases](https://github.com/microsoft/winget-cli/releases/latest)

### Creating the list

In the same folder as CleanWin PS1/EXE, create a file named `Winstall.txt` (case-sensitive).  
**Note:** If you're running the latest code from main branch, Winstall.txt shall be created in the current directory of your PowerShell window.  
 Use `Get-Location` command to find out your current directory in PowerShell.
- If you are using CleanWin v0.3.8 or below, use the following syntax:
```
7zip.7zip             
Mozilla.Firefox
```
Since we wrote App IDs for 7zip and Mozilla Firefox, it will install those two apps.
&nbsp;

- If you are using the latest code from the main branch, use the following newer and simpler syntax:
```
Firefox
Visual Studio Code
Windows Terminal
7zip
```
Future releases of CleanWin will come with support for the newer syntax.
&nbsp;   
## Syntaxes
`⚠️Users who are running the latest code from main branch are not supposed to follow these syntaxes.`
#### ❌ Incorrect:
```
7zip firefox terminal
```
#### ✅ Correct:
```
7zip.7zip  
Mozilla.Firefox
Microsoft.WindowsTerminal
```
**TL;DR:** Unless using code from the main branch, write App IDs with line breaks.
&nbsp;
## ❓Frequently Answered Questions   
❔ **What are App IDs?**  
An App ID is something that defines what app package you are targetting, and it is unique to every app.  
For example, ```winget install firefox``` can produce multiple app results, since there are two Firefox release variants: Global and Chinese Taiwan. This is the primary reason App ID exists.
In case of something like Firefox, we need to specify which Firefox app to install, which is done using the App ID.   
Even though an app moniker (firefox) is easier to write than writing app ID (Mozilla.Firefox), it might cause issues as shown in this example.

💭 **Where to get these App IDs?**    
The best way to get these package IDs is by simply running the ```winget search <app>``` command in PowerShell.
For example, if I want to get app ID for Visual Studio Code, I can do ```winget search vscode``` or ```winget search code```. Winget will take these 'monikers' and look them up its [package manifest repository](https://github.com/microsoft/winget-pkgs). It will then return to you the list of apps related to the provided moniker. This list will be categorized by parameters like Names, IDs, versions and matches (i.e the app names which best match with the moniker you provided).  
You'll be specifically looking for the 'ID' section here.  
&nbsp;
## 🗣 Posting feedback
**Recommended:** Please head over to the [Issues](https://github.com/pratyakshm/CleanWin/issues) section and post your feedback.   
**Text me:** You can text me on [Telegram](https://t.me/yopratyaksh). Please note that I'm less active there.   
🐤 You can also tweet me: [@yopratyaksh](https://twitter.com/yopratyaksh).     
📩 You can also mail me [here](mailto:pratyakshm@protonmail.com).