FluentDL releases come in two forms:

- **Store**: one unsigned MSIX per architecture, uploaded to Partner Center by hand. It depends on the Windows App SDK runtime, which the Store installs along with FluentDL.
- **Sideload**: one ZIP per architecture for GitHub Releases. It holds an MSIX that includes the Windows App SDK, plus an installer script.

Both forms include .NET, so users never install it separately.

The packaging scripts live in [FluentDL/PackageSelect](https://github.com/DerekYang2/FluentDL/tree/master/FluentDL/PackageSelect).

## Requirements

- Python 3.10 or later.
- Visual Studio with the Windows application development workload, which provides the Windows SDK and the MSIX build tools. The script uses the newest Visual Studio it finds, including Preview and Insiders builds.

## Build every package

Run this from the `FluentDL` project folder, the one that contains `FluentDL.csproj`:

```powershell
python .\PackageSelect\build_packages.py --version 3.8.0.0
```

That builds all four packages:

```text
artifacts\3.8.0.0\
    Store\x64\FluentDL_3.8.0.0_x64.msix
    Store\arm64\FluentDL_3.8.0.0_arm64.msix
    Sideload\FluentDL_3.8.0.0_x64.zip
    Sideload\FluentDL_3.8.0.0_arm64.zip
    logs\
```

Store versions must end in `.0`, because the Store reserves the last number. Each sideload ZIP holds a `FluentDL_<version>_<architecture>` folder with the MSIX, `install_fluentdl.cmd` and `install_fluentdl.ps1`.

The script won't replace files from an earlier run unless you pass `--overwrite`. It only replaces the files it builds and leaves anything else in the folder alone.

To build one package, choose a channel and an architecture:

```powershell
python .\PackageSelect\build_packages.py --version 3.8.0.0 --channel Sideload --architecture x64
```

Run `python .\PackageSelect\build_packages.py --help` for every option.

## Options

Each option can also come from an environment variable. A command-line option wins over its variable, and a blank variable counts as unset.

| Option | Environment variable | When unset |
| --- | --- | --- |
| `--output` | `FLUENTDL_PACKAGE_OUTPUT` | `artifacts` in the project folder |
| `--sandbox-share` | `FLUENTDL_SANDBOX_SHARE` | No sandbox copy |
| `--msbuild` | `FLUENTDL_MSBUILD` | MSBuild from the newest Visual Studio |

`--no-sandbox` skips the sandbox copy even when `FLUENTDL_SANDBOX_SHARE` is set. If you set a path, it has to exist. The script stops with an error instead of falling back to the default.

To keep a variable for your Windows account rather than one terminal:

```powershell
[Environment]::SetEnvironmentVariable('FLUENTDL_SANDBOX_SHARE', 'C:\path\to\SandboxShare', 'User')
```

Restart terminals and Visual Studio afterwards so they pick it up.

## Test a sideload package in Windows Sandbox

1. Set `FLUENTDL_SANDBOX_SHARE` to a folder that your Windows Sandbox configuration maps into the sandbox.
2. Build a sideload package. The script copies its unzipped folder into the share. Store packages and ZIPs aren't copied.
3. In the sandbox, open that folder and run `install_fluentdl.cmd`.

The installer asks for administrator rights, because Windows only installs unsigned packages from an elevated prompt. Accept the prompt with the same Windows account. The installer then installs the MSIX and opens FluentDL.

Building ARM64 packages on an x64 PC doesn't test whether they run. Test them on ARM hardware.

## What the script does

- It writes temporary copies of `store.appxmanifest.txt` or `sideload.appxmanifest.txt`, and of `app.manifest`, with the requested version. The two manifest templates hold different package identities. The sideload publisher ends in the OID that Windows requires before it installs an unsigned package.
- It builds `FluentDL.csproj` in Release mode, passing the packaging settings to MSBuild. Build files go to `obj\Packaging` and `bin\Packaging`. It doesn't change `FluentDL.csproj` or `Package.appxmanifest`.
- It checks each MSIX for the expected identity, version and architecture, and that it's unsigned. Only Store packages may depend on the Windows App SDK runtime.
- If any build fails, it copies nothing to the output folder, and existing release files stay as they were. Build logs are in `artifacts\<version>\logs`. They contain local paths, so read them before sharing.
- Don't run two builds of the same package at once.

Release builds include portable PDB files, which aren't in the ZIP. Keep the PDBs for each released version and architecture before rebuilding. See [Logging and diagnostics](https://github.com/DerekYang2/FluentDL/wiki/Logging-and-diagnostics) for how to use them.

## Older switching scripts

`select.py` and `select.ps1` predate `build_packages.py`. They overwrite `FluentDL.csproj`, `Package.appxmanifest` and `app.manifest` with the Store or sideload templates and save `.bak` backups. The `Restore` mode puts the originals back. Commit your work before running them. `build_packages.py` doesn't need them.

## Tests

```powershell
python -m unittest discover -s .\PackageSelect -p "test_*.py"
```
