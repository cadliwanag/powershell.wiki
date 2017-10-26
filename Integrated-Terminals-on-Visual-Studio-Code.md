Quick and simple way of toggling different terminals when using the Visual Studio Code (Windows 10):

Pre-requisites: (Installed on your machine)
* Git Bash
* Command Prompt
* Windows Powershell
* Bash on Ubuntu for Windows (10)

1. Open your Visual Studio Code by running it as an Administrator.
2. Select File > Preferences > Settings and it will open your personal User Settings.
3. Override the default settings by adding the following lines:

//64-bit cmd if available, otherwise 32-bit
"terminal.integrated.shell.windows": "C:\\Windows\\sysnative\\cmd.exe",
//64-bit PowerShell if available, otherwise 32-bit
"terminal.integrated.shell.windows2": "C:\\Windows\\sysnative\\WindowsPowerShell\\v1.0\\powershell.exe",
//Git Bash
"terminal.integrated.shell.windows3": "C:\\Program Files\\Git\\bin\\bash.exe",
//Bash on Ubuntu
"terminal.integrated.shell.windows4": "C:\\Windows\\sysnative\\bash.exe"

4. Save the changes and restart Visual Studio.
5. To validate if it works, press CTRL + ` and type the different commands on your terminal 
* cmd : Command Prompt
* powershell : Windows Powershell
* git : Git Bash
* bash : Bash on Ubuntu
