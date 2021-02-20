### CleanWin lets you install your desired apps using a simple text file.   
⚠ You **will** need to install Windows Package Manager (WinGet) on your PC to use this feature. You can do this using CleanWin itself.   
&nbsp;

How to create the file:
- On the same directory as CleanWin, create a new text document (.txt) file called Winstall.txt. Filename is case sensitive.
- Open the file in your desired text editor and write your list of app IDs using the following syntax:
```
7zip.7zip             
Mozilla.Firefox
```
In this text file, we wrote **7zip.7zip** and **Microsoft.VisualStudioCode-User-x64**. This simply means that the installer will install 7-Zip and Visual Studio Code (user). 
You will need to make sure that the name of each app is separated with a new line.
&nbsp;   
## Syntaxes
#### ❌ Incorrect syntax:
```
7zip.7zip Mozilla.Firefox Microsoft.WindowsTerminal
```
#### ⛔ Works but not recommended syntax:
```
7zip  
vscode
terminal 
````
#### ✅ Correct syntax:
```
7zip.7zip  
Mozilla.Firefox
Microsoft.WindowsTerminal
```
&nbsp;
## ❔Frequently Answered Questions   
💭 **Where to get these App IDs (like Microsoft.VisualStudioCode-User-x64)?**    
The best way to get these package IDs is by simply running the ```winget search <app>``` command in PowerShell.
For example, if I want to get app ID for Visual Studio Code, I can do ```winget search vscode``` or ```winget search code```. Winget will take these 'monikers' and look them up its [package manifest repository](https://github.com/microsoft/winget-pkgs). It will then provide you a detailed list of app names, IDs, versions and matches (i.e the app names which best match with the moniker you provided).  

🤔 **If WinGet can find the apps using these monikers (such as, vscode and 7zip), why shall I provide the app ID?**  
This is because the app moniker only vaguely defines the app you want to install. WinGet then fetches a list of matches related to your provided moniker and proceeds to install the best match.  

Real scenario: if you run ```winget install firefox```, it will **NOT** install Firefox. This is because there are two Firefox release variants. One is **Firefox** (Global), and the other is **Firefox Chinese Taiwan**. To install the Global variant (which 99% people do), you will **NEED** to run ```winget install Mozilla.Firefox```, here ```Mozilla.Firefox``` being the app ID which is unique to every app.
  
This is the primary reason that providing app ID over app monikers is strongly recommended, and this is also the reason that in the above 'Syntaxes' section, I did not use 'Firefox' in the 'Works but not recommended' space.
