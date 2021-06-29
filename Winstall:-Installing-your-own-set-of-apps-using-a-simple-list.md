### CleanWin lets you install your desired apps using a simple text file.   
⚠ Winstall depends on 'WinGet' dependency. 
### Various methods to install WinGet (skip this step if you already have WinGet installed)
- **Install WinGet** button in CleanWin GUI
- Join [App Installer Preview](http://aka.ms/winget-InsiderProgram)
- Join [Windows Insider Program](https://insider.windows.com/)
- Manually get the .APPXBUNDLE file on [GitHub Releases](https://github.com/microsoft/winget-cli/releases/latest)

### Creating the list

In the same folder as CleanWin PS1/EXE, create a file named Winstall.txt.  
**Note:** Winstall.txt shall be created in the current directory of your PowerShell window.  
 Use `Get-Location` command to find out your current directory in PowerShell.
Since we wrote App IDs for 7zip and Mozilla Firefox, it will install those two apps.
&nbsp;

- This syntax installs Firefox, Visual Studio Code, Windows Terminal and 7zip.
```
Firefox
Visual Studio Code
Windows Terminal
7zip
```
&nbsp;   
## Syntaxes
#### ❌ Incorrect:
```
7zip firefox terminal
```
#### ✅ Correct:
```
7zip
Firefox
Windows Terminal
Visual Studio Code
PowerToys
```
&nbsp;

## 🗣 Posting feedback
**Recommended:** Please head over to the [Issues](https://github.com/pratyakshm/CleanWin/issues) section and post your feedback.   
**Text me:** You can text me on [Telegram](https://t.me/yopratyaksh). Please note that I'm less active there.   
🐤 You can also tweet me: [@yopratyaksh](https://twitter.com/yopratyaksh).     
📩 You can also mail me [here](mailto:pratyakshm@protonmail.com).