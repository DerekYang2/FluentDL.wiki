To install the app, download the first zip from [Releases](https://github.com/DerekYang2/FluentDL/releases).

If you are updating FluentDL, directly run `FluentDL_{VERSION}_x64_MSIX.msix` (recommended) **or** follow one of the options below.

If this is your **first** installation, you **must** follow one of the options below.

Before starting, open the Windows Settings app and enable developer mode: `Settings > For developers > Developer Mode`.

In either option, opening FluentDL may prompt you to install the .NET Runtime. After downloading and installing it from the Microsoft page, simply open FluentDL again and it should work.

### Option 1
This method works if running scripts is enabled: `Settings > For developers > PowerShell`. 

In the root folder inside of the zip, you should see an `Install.ps1` file and other files such as `FluentDL_{VERSION}_x64_MSIX.msix`. 

Right click on `Install.ps1` (in File Explorer) and press `Run with PowerShell`.

See this video below for option 1. If the console is not moving/display anything, you may have to press enter.

https://github.com/user-attachments/assets/3c43cb37-2d8f-4abf-bbab-e98eb137d456

### Option 2

This method works regardless if scripts is enabled. 

If you open PowerShell into the directory containing `Install.ps1`, run the command:

```powershell.exe -executionpolicy unrestricted .\Install.ps1```

Alternatively, run the command replacing `PATH` with the full path to the install script:

```powershell.exe -executionpolicy unrestricted PATH```

The application is now installed, and you should be able to find "FluentDL" with Search or in your Apps list.
