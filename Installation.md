You can install FluentDL from the Microsoft Store, which is recommended, or sideload it from GitHub.

**Contents**
- [1. Microsoft Store](#1-microsoft-store)
- [2. Sideload from GitHub](#2-sideload-from-github)
- [3. Updating](#3-updating)

# 1. Microsoft Store

<a href="https://apps.microsoft.com/detail/9mx44km97x7x?referrer=appbadge&cid=Github&mode=full" target="_blank" rel="noopener noreferrer">
	<img src="https://get.microsoft.com/images/en-us%20dark.svg" width="200"/>
</a>

Install FluentDL from the [Microsoft Store](https://apps.microsoft.com/detail/9mx44km97x7x?referrer=appbadge&cid=Github&mode=full), or with one of these commands:

| Tool | Command |
| --- | --- |
| Store CLI (Windows 11) | `store install fluentdl` |
| winget (Windows 10 and 11) | `winget install --id 9MX44KM97X7X --source msstore --accept-package-agreements --accept-source-agreements` |

# 2. Sideload from GitHub

1. Download the zip for your PC from [Releases](https://github.com/DerekYang2/FluentDL/releases):
   - `FluentDL_<version>_x64.zip` for most PCs.
   - `FluentDL_<version>_arm64.zip` for Arm PCs, such as Snapdragon laptops.

   To check which you have, open Windows **Settings > System > About** and look at **System type**.
2. Extract the zip.
3. Double-click `install_fluentdl.cmd` and accept the administrator prompt.

The script installs the MSIX with `Add-AppxPackage -Path <msix> -AllowUnsigned` and opens FluentDL. Windows only installs unsigned packages from an administrator prompt. If the script fails, run that command yourself in an administrator PowerShell.

The package includes everything FluentDL needs, including .NET and the Windows App SDK.

> [!NOTE]
> Releases before 3.3.0.0 were signed with a certificate that you had to trust first. Use a newer release instead.

# 3. Updating

### From inside FluentDL

Open **Settings > About > App updates** and press **Check for updates**.

<img src="https://raw.githubusercontent.com/wiki/DerekYang2/FluentDL/images/settings-app-updates.png" alt="Settings > About with App updates" width="785" />

- Store installs update from the Microsoft Store.
- Sideloaded installs update from GitHub Releases. Installing needs administrator permission.

FluentDL waits for downloads, conversions, playlist uploads and file writes to finish before it installs. Turn on **Update Notifications** in the same section to hear about new versions.

### From the Microsoft Store

Open the Microsoft Store app and go to **Downloads** in the left navigation bar.

<p float="left">
  <img src="https://github.com/user-attachments/assets/7df878dc-ef1f-4de9-aa4f-258593a42faa" />
  <img src="https://github.com/user-attachments/assets/af182f3c-5685-4b22-b17a-4015e9eee55e" width="1000"/>
</p>

### From the command line

| Tool | Command |
| --- | --- |
| Store CLI (Windows 11) | `store update fluentdl` |
| winget (Windows 10 and 11) | `winget upgrade --id 9MX44KM97X7X --source msstore --exact --include-unknown --accept-package-agreements --accept-source-agreements` |

Your installed version is shown in **Settings > About** and on the startup screen.
