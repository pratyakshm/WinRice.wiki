### CleanWin lets you install your own set of apps that you use, using a text file.
⚠ Winstall depends on '[WinGet](https://github.com/microsoft/winget-cli)' dependency. 
### Methods to install WinGet (skip this step if you already have WinGet installed)
- **Install WinGet** button in CleanWin GUI.
- Join [App Installer Preview](http://aka.ms/winget-InsiderProgram).
- Join [Windows Insider Program](https://insider.windows.com/).
- Get the MSIXBUNDLE installer file on [GitHub Releases](https://github.com/microsoft/winget-cli/releases/latest) and install it.

### Creating the file Winstall.txt

In the same folder as CleanWin PS1/EXE, create a file named Winstall.txt.  
**Note:** Winstall.txt shall be created in the current directory of your PowerShell window.  
 Use `Get-Location` command to find out your current directory in PowerShell.
&nbsp;

- This syntax installs Firefox, Visual Studio Code, Windows Terminal and 7zip.
```
Firefox
Visual Studio Code
Windows Terminal
7zip
```

You can use a similar syntax to create your own list.  
For example, if you want to install Anydesk, Telegram, Signal, etc., you may use the following:
```
Anydesk
Telegram
Signal
```
&nbsp;   


## 🗣 Posting feedback
**Recommended:** Please head over to the [Issues](https://github.com/pratyakshm/CleanWin/issues) section and post your feedback.   
**Text me:** You can text me on [Telegram](https://t.me/yopratyaksh). Please note that I'm less active there.   
🐤 You can also tweet me: [@yopratyaksh](https://twitter.com/yopratyaksh).     
📩 You can also mail me [here](mailto:pratyakshm@protonmail.com).