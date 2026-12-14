# Local prerelease for PowerShell 7.7 (.NET 11) on macOS

This fork builds `PSWSMan 3.1.0-net11preview1`. That version makes `Enable-PSWSMan`
work on PowerShell 7.7 until upstream ships .NET 11 support
([jborean93/PSWSMan#72](https://github.com/jborean93/PSWSMan/issues/72)). Upstream waits
for a stable `MonoMod.RuntimeDetour` 25.4.x, and this build uses `25.4.0-prerelease.4`.
Local builds and tests target macOS on Apple silicon. CI only runs on macOS:
PowerShell 7.6 on Apple silicon and Intel, and PowerShell 7.7 on Apple silicon.

## Prerequisites

```sh
brew install powershell dotnet   # pwsh 7.7, .NET SDK 11
```

`global.json` asks for SDK 10.0 or newer (`rollForward: latestMajor`), so the
Homebrew .NET 11 SDK is enough. You don't need .NET 8.

## Build and test

Follow README.md → Contributing. Run these from the repository root in a
**fresh** shell, where PSWSMan isn't imported yet:

```sh
pwsh -NoProfile -File ./build.ps1 -Task Build -Configuration Release

# The test task needs three things on this machine:
#  - DOTNET_ROLL_FORWARD=Major: the net8.0 unit test hosts run on the .NET 11 runtime
#  - LC_ALL=en_US.UTF-8: the ANSI encoding test fails under en-CH (ANSICodePage 0),
#    which is unrelated to this change
#  - the dotnet global tools directory (reportgenerator) on PATH
export PATH="$PATH:${DOTNET_CLI_HOME:-$HOME}/.dotnet/tools"
LC_ALL=en_US.UTF-8 DOTNET_ROLL_FORWARD=Major pwsh -NoProfile -File ./build.ps1 -Task Test -Configuration Release
```

The build produces `output/PSWSMan.3.1.0-net11preview1.nupkg`.

## Install

Register `output/` as a local PSResourceGet repository and install from it:

```powershell
Register-PSResourceRepository -Name PSWSManFork -Uri (Resolve-Path ./output).Path -Trusted -Force
Install-PSResource -Name PSWSMan -Repository PSWSManFork -Version '3.1.0-net11preview1' -Prerelease -Scope CurrentUser -Reinstall
Get-PSResource -Name PSWSMan   # shows 3.1.0 net11preview1 next to the gallery 3.0.0
```

You can keep the `PSWSManFork` registration for later reinstalls, or remove it
with `Unregister-PSResourceRepository -Name PSWSManFork`.

The module installs into `~/.local/share/powershell/Modules/PSWSMan/3.1.0/`.
`Import-Module PSWSMan` loads the highest version, so it picks the prerelease over 3.0.0.

To use it without installing, import the build output directly:

```powershell
Import-Module ./output/PSWSMan/3.1.0/PSWSMan.psd1
```

## Use

Start a new `pwsh` and run:

```powershell
# Installed prerelease
Import-Module PSWSMan -RequiredVersion 3.1.0
# Or, without installing, from the repository
# Import-Module ./output/PSWSMan/3.1.0/PSWSMan.psd1

Enable-PSWSMan -Force
(Get-Module PSWSMan).PrivateData.PSData.Prerelease   # net11preview1
New-PSSession -ComputerName server.domain.test -Authentication Kerberos
```

## Update or remove

After rebuilding, run `Install-PSResource ... -Reinstall` again in a new shell.
You can't unload a binary module from a running shell.

```powershell
Uninstall-PSResource -Name PSWSMan -Version '3.1.0-net11preview1' -Prerelease
Unregister-PSResourceRepository -Name PSWSManFork
```

Switch back to the gallery build once upstream releases a version that supports
PowerShell 7.7. The stable 3.1.0 and this prerelease install into the same
`PSWSMan/3.1.0` folder, so uninstall the prerelease first, then run
`Install-PSResource PSWSMan -Repository PSGallery` in a new shell.
