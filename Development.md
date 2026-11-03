## Requirements

- Visual Studio with the **Windows application development** workload. See [Microsoft's announcement](https://devblogs.microsoft.com/visualstudio/dive-into-native-windows-development-with-new-winui-workload-and-template-improvements/) for what it includes.
- The .NET 10 SDK. Visual Studio offers to install it when you open the solution.
- [Git LFS](https://git-lfs.com/). The bundled FFmpeg builds are stored with it.

## Get the code

```powershell
git lfs install
git clone https://github.com/DerekYang2/FluentDL.git
```

If you cloned before installing Git LFS, run `git lfs pull` in the repository. Without it, `ffmpeg.exe` is a small text pointer and conversions fail.

FluentDL bundles an audio-only FFmpeg for each processor, in `FluentDL/Assets/ffmpeg/win-x64` and `FluentDL/Assets/ffmpeg/win-arm64`. Each folder's `BUILD.txt` lists the FFmpeg version, its libraries and its build options. The build scripts are in [ffmpeg-audio](https://github.com/DerekYang2/ffmpeg-audio).

## Build and run

1. Open `FluentDL/FluentDL.sln` in Visual Studio. Open the solution file itself, not the folder.
2. Press the **FluentDL (Package)** run button.

### MarqueeText package

FluentDL uses an experimental Community Toolkit package that isn't on nuget.org. `FluentDL/nuget.config` adds its feed, so restore normally works. If it doesn't, add the feed yourself:

1. In Visual Studio, open **Tools > Options > NuGet Package Manager > Package Sources**.
2. Add `https://pkgs.dev.azure.com/dotnet/CommunityToolkit/_packaging/CommunityToolkit-Labs/nuget/v3/index.json`.
3. Install `CommunityToolkit.Labs.WinUI.MarqueeText` version `0.1.250103-build.1988`, with **Include prerelease** checked. Or run `Install-Package CommunityToolkit.Labs.WinUI.MarqueeText -Version 0.1.250103-build.1988` in the Package Manager Console.

See the [package page](https://dev.azure.com/dotnet/CommunityToolkit/_artifacts/feed/CommunityToolkit-Labs/NuGet/CommunityToolkit.Labs.WinUI.MarqueeText/overview/0.1.250103-build.1988) for more.

## Release packages

See [Packaging](https://github.com/DerekYang2/FluentDL/wiki/Packaging) for building Store and sideload packages.
