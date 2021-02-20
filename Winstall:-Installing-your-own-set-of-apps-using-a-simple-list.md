### CleanWin lets you install your desired apps using a simple text file.   
⚠ You **will** need to install Windows Package Manager (WinGet) on your PC to use this feature. You can do this using CleanWin itself.   
&nbsp;

How to create the file:
- On the same directory as CleanWin, create a new text document (.txt) file called Winstall.txt. Filename is case sensitive.
- Open the file in your desired text editor and write your list of apps using the following syntax:
```
7zip             
vscode
```
In this text file, we wrote **7zip** and **vscode**. This simply means that the installer will install 7-Zip and Visual Studio Code. 
You will need to make sure that the name of each app is separated with a new line.   
#### ✅ Correct syntax:
```
7zip
vscode
microsoft.windows.terminal
```
#### ❌ Incorrect syntax:
```
7zip vscode Microsoft.WindowsTerminal
```