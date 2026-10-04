There are two ways to install FluentDL.

# 1. Microsoft Store (Recommended)

<a href="https://apps.microsoft.com/detail/9mx44km97x7x?referrer=appbadge&cid=Github&mode=full" target="_blank"  rel="noopener noreferrer">
	<img src="https://get.microsoft.com/images/en-us%20dark.svg" width="200"/>
</a>

You can download directly from the [Microsoft Store](https://apps.microsoft.com/detail/9mx44km97x7x?referrer=appbadge&cid=Github&mode=full) for easier updates.

## 1.1 Updating using GUI

You can update FluentDL through the Microsoft Store app in the `Downloads` section. This is located on the left navigation bar.
<p float="left">
  <img src="https://github.com/user-attachments/assets/7df878dc-ef1f-4de9-aa4f-258593a42faa" />
  <img src="https://github.com/user-attachments/assets/af182f3c-5685-4b22-b17a-4015e9eee55e" width="1000"/>
</p>

## 1.2 CLI 

You can skip using GUI entirely and use the commands below if you prefer.

#### Store CLI (Windows 11 built-in)

Installation: 
```
store install fluentdl
```

Update: 
```
store update fluentdl
```

#### winget (Windows 10)
Installation: 
```
winget install --id 9MX44KM97X7X --source msstore --accept-package-agreements --accept-source-agreements
```

Update: 
```
winget upgrade --id 9MX44KM97X7X --source msstore --exact --include-unknown --accept-package-agreements --accept-source-agreements
```

In the FluentDL settings page, you can check your version in the `About` section at the very bottom or the startup loading screen.

# 2. New Sideloading Method
To install the app, download the zip for your PC from [Releases](https://github.com/DerekYang2/FluentDL/releases). Each release has one zip per architecture: `FluentDL_<version>_x64.zip` for most PCs, and `FluentDL_<version>_arm64.zip` for Arm PCs such as Snapdragon laptops. To check yours, open **Settings > System > About** in Windows and look at **System type**.

From version `3.3.0.0` onward, FluentDL can be installed from just double clicking the `install_fluentdl.cmd` batch script in the zip.
The script asks for administrator access, runs `Add-AppxPackage -Path PATH_TO_MSIX -AllowUnsigned`, and opens FluentDL. If the script fails, alternatively try running this command manually with administrator powershell/cmd.

# 3. Old Sideloading Method

If you are **updating** FluentDL, simply double click the `.msix` file in the zip, such as `FluentDL_<version>_x64.msix`. You may delete all the zip files after installation.

<img alt="image" src="https://github.com/user-attachments/assets/d3974ede-4354-4cd6-9e04-800978fa18be" />

If this is your **first** installation, you must follow one of the options below (whichever you find easiest). The first time installation process needs to be done only once.


## First Time Installation

The first installation requires trusting the certificate, which can be done through user interface or running scripts. If you are not familiar with powershell, using GUI is an easier alternative.

After installaing, FluentDL may prompt you to install the .NET Runtime. After downloading and runner the installer from the Microsoft page, simply open FluentDL again and it should work.

### Using GUI

In the zip folder, there will be a `.cer` security certificate file. 

1. Double click to open the certificate file and press `Install Certificate...`. 
2. For Store Location, choose `Local Machine`.
3. For Certificate Store, choose `Place all certificates in the following store`, then press `Browse...`.
4. In the popup, select `Trusted Root Certification Authorities`.
5. Click `Next` and wait for an import success popup.

https://github.com/user-attachments/assets/58c5f367-fd9b-4800-bffc-55707c1ffb1b

The certificate is now trusted, and you may run `FluentDL_{VERSION}_x64_MSIX.msix` directly, even for future releases.

### Using Scripts

**IMPORTANT:** Before starting, open the Windows Settings app and enable developer mode: `Settings > For developers > Developer Mode`. This is required for both options.

#### Option 1
This method works if running scripts is enabled: `Settings > For developers > PowerShell`. 

In the root folder inside of the zip, you should see an `Install.ps1` file and other files such as `FluentDL_{VERSION}_x64_MSIX.msix`. 

Right click on `Install.ps1` (in File Explorer) and press `Run with PowerShell`.

See this video below for option 1. If the console is not moving/display anything, keep pressing space/enter.

https://github.com/user-attachments/assets/3c43cb37-2d8f-4abf-bbab-e98eb137d456

#### Option 2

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

If you remove the certificate after installation, you will need to run the scripts again for updates. MSIX installation only works if the certificate is in your machine.
