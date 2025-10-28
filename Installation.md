To install the app, download the first zip from [Releases](https://github.com/DerekYang2/FluentDL/releases).

If you are **updating** FluentDL, simply double click the installer `FluentDL_{VERSION}_x64_MSIX.msix`. You may delete all the files after installation.

<img width="1283" height="456" alt="image" src="https://github.com/user-attachments/assets/d3974ede-4354-4cd6-9e04-800978fa18be" />

If this is your **first** installation, you must follow one of the options below.


# First Time Installation
**IMPORTANT:** Before starting, open the Windows Settings app and enable developer mode: `Settings > For developers > Developer Mode`. This is required for both options.

In either option, opening FluentDL may prompt you to install the .NET Runtime. After downloading and runner the installer from the Microsoft page, simply open FluentDL again and it should work.

### Option 1
This method works if running scripts is enabled: `Settings > For developers > PowerShell`. 

In the root folder inside of the zip, you should see an `Install.ps1` file and other files such as `FluentDL_{VERSION}_x64_MSIX.msix`. 

Right click on `Install.ps1` (in File Explorer) and press `Run with PowerShell`.

See this video below for option 1. If the console is not moving/display anything, keep pressing space/enter.

https://github.com/user-attachments/assets/3c43cb37-2d8f-4abf-bbab-e98eb137d456

### Option 2

This method works regardless if scripts is enabled. 

If you open PowerShell into the directory containing `Install.ps1`, run the command:

```powershell.exe -executionpolicy unrestricted .\Install.ps1```

Alternatively, run the command replacing `PATH` with the full path to the install script:

```powershell.exe -executionpolicy unrestricted PATH```

The application is now installed, and you should be able to find "FluentDL" with Search or in your Apps list.

If the console is not moving/display anything, keep pressing space/enter. A pop-up may appear where you have to enter `y` for yes. 

https://github.com/user-attachments/assets/e461352c-6bc3-4840-ac60-bbe8b51df490

**Extra notes:**

The popup explains the certificate trusting process and how to remove it after installation if you are concerned about security. 

If you remove the certificate after installation, you will need to run the scripts again. MSIX installation only works if the certificate is in your machine.


### What does the PowerShell script do?
    
Ideally, you would only need to run `FluentDL_{VERSION}_x64_MSIX.msix`, which opens the official Microsoft Store installer interface. However, the certificate is self-signed because ones from certificate authorities can cost hundreds of dollars per year. The PowerShell script trusts the self-signed certificate on your machine and then runs the MSIX. The <a href="https://superuser.com/questions/463081/adding-self-signed-certificate-to-trusted-root-certificate-store-using-command-l">manual way</a> of trusting a certificate is more work. This is also why if you have already run the script through option 1 or 2 (trusted the certificate), you can directly run the MSIX in the future. 