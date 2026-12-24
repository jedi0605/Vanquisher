# Vanquisher

Vanquisher is a 2014 Windows desktop tool that helps set up Hyper-V hosts and create a failover cluster. A .NET WinForms application drives PowerShell, WMI, and a set of bundled configuration scripts so an administrator can prepare Windows Server 2012 / 2012 R2 machines without walking through each management console by hand.

This repository is a historical snapshot of that project. The last source commits are from November 2014. It is not maintained for current Windows Server releases.

Project page: [https://github.com/jedi0605/Vanquisher](https://github.com/jedi0605/Vanquisher)

## Overview

Standing up a Hyper-V host and a cluster on Windows Server 2012 involved many separate steps: enable Remote Desktop and WinRM, install Hyper-V and Failover Clustering, join a domain, attach iSCSI storage, create a virtual switch, and run `New-Cluster`. Vanquisher collects those steps in one local UI.

The application:

- Checks whether a host already has the expected services, roles, network, domain membership, iSCSI disks, virtual switch, and cluster membership.
- Opens the matching configuration UI or runs the matching PowerShell command when a check fails.
- Creates an external Hyper-V virtual switch on a selected NIC.
- Prepares connected iSCSI disks (initialize, online/offline, partition, and format).
- Creates a failover cluster from domain computer accounts, a cluster name, a static IP, and optional networks to ignore.
- Launches helper tools that ship with the project: Corefig, Explorer++, 5nine Manager for Hyper-V, Task Manager, PowerShell, Command Prompt, the iSCSI Initiator, and an event viewer.

Vanquisher runs on the machine being configured. It is a local administration console, not a remote multi-host orchestrator.

## Architecture and components

The Visual Studio 2010 solution `Vanquisher.sln` contains three .NET Framework 4.0 projects, plus PowerShell and installer files at the repository root.

| Component | Path | Role |
| --- | --- | --- |
| Vanquisher UI | `HyperVLayout/` | WinForms executable (`Vanquisher.exe`). Main window, host initialization checklist, cluster form, virtual-switch form, iSCSI disk form, and About dialog. |
| VanquisherAPI | `VanquisherAPI/` | Class library used by the UI. Runs PowerShell through `System.Management.Automation`, queries WMI (`Win32_ServerFeature`, `Win32_ComputerSystem`), and reads Active Directory computer objects. |
| Tests | `Vanquisher_Test/` | Visual Studio unit tests for parts of VanquisherAPI. |
| Corefig | `HyperVLayout/Corefig/` | PowerShell GUI for Server Core / Hyper-V host settings: rename, domain join, roles and features, IP, Remote Desktop, WinRM, firewall, and Windows Update. Derived from Corefig / Core Config. |
| PSHVM30 | `HyperVLayout/pshvm30/` and `pshvm30/` | Bundled PowerShell Hyper-V Manager scripts and related utilities (event viewer, Disk2VHD notes, welcome/report scripts). |
| Third-party install media | `HyperVLayout/5nineInstall/`, `HyperVLayout/explorer++/` | 5nine Manager for Hyper-V, Explorer++, and related host utilities copied into the build output. |
| NSIS installer | `vanquisherPackage.nsi` | Builds `VanquisherInstaller.exe`, installs to `C:\Vanquisher\`, requires .NET Framework 4.0, and can register Vanquisher to start at logon. |

At startup the UI reads `app.config` for paths to Corefig, Explorer++, 5nine Manager, and PSHVM30. It also sets the PowerShell execution policy to Unrestricted and creates `C:\VMs` if that folder is missing. Logging goes through NLog to a `logs` folder next to the executable.

The host initialization form (`Tools` → `Initialize Hyper-V host`) tracks these checks:

1. Remote Desktop enabled
2. WinRM enabled
3. Each NIC gateway responds to ping
4. Hyper-V feature installed
5. Failover Clustering feature installed
6. Remote Desktop Services / RDS Virtualization (“GPU”) features installed
7. iSCSI disks connected, persistent, and online
8. Host joined to a domain
9. Remote control allowed (private network profile, PowerShell remoting, remoting firewall rule)
10. Virtual switch present (the checker looks for a switch whose name contains `vaccess`)
11. Host is already a cluster node
12. Create VM (opens or installs 5nine Manager)

Double-clicking a row starts the corresponding setup action. Several of those actions open Corefig scripts rather than applying the change silently. Installing Hyper-V, clustering, or the RDS features requires a reboot.

Cluster creation lists computer accounts from Active Directory, requires at least two selected nodes, a cluster name, and a valid cluster IP, then runs `New-Cluster`. An optional ignore-network value is passed through when it is filled in.

## System requirements and prerequisites

These requirements come from `readme.txt`, the project files, and the runtime checks in the code.

**Operating system**

- Windows Server 2012
- Windows Server 2012 R2
- Hyper-V Server 2012

The UI and API target the Windows Server 2012 generation of Hyper-V, Failover Clustering, iSCSI, and PowerShell cmdlets (`Get-VMSwitch`, `New-VMSwitch`, `New-Cluster`, `Get-IscsiConnection`, `Install-WindowsFeature`, and related commands). Later Windows Server versions are outside the scope of this snapshot.

**Architecture**

- x64, as stated in `readme.txt`. The Debug build of the UI project sets `PlatformTarget` to x64. The About dialog labels the product as 64-bit.

**Hardware (minimums listed in `readme.txt`)**

- Pentium 1 GHz, 1 core
- 1 GB RAM
- 40 GB hard disk

**Software**

- Microsoft .NET Framework 4.0 (the NSIS installer aborts if this is missing)
- Windows PowerShell with the Hyper-V, Failover Clustering, iSCSI, and storage modules available on the host
- Administrator rights (`app.manifest` requests `requireAdministrator`)
- Windows Installer 3.1 (listed in `readme.txt` and in the project bootstrapper packages)
- Windows OpenSSL (listed in `readme.txt`; the PSHVM30 folder also includes OpenSSL libraries `libeay32.dll` and `ssleay32.dll`)

**Environment expected by the cluster and domain steps**

- Hosts joined to an Active Directory domain before cluster creation
- Failover Clustering and Hyper-V roles installed
- Network adapters with reachable gateways
- iSCSI storage already connected through the Windows iSCSI Initiator when using the disk-preparation form

`readme.txt` is the original installer readme. After the requirements above it still contains leftover text from another product (`gConnect`). The NSIS welcome page has a similar leftover reference to `gConnect.ini`. Those lines are not part of Vanquisher’s own setup flow.

## Usage and setup

### Build

1. Open `Vanquisher.sln` in Visual Studio 2010 or a later version that can load .NET Framework 4.0 WinForms projects.
2. Restore or keep the NuGet packages under `packages/` (Newtonsoft.Json, NLog, IPAddressControl, System.Management.Automation).
3. Build the solution. The NSIS script copies `HyperVLayout\bin\Debug\*`, so a Debug build is what the packaged installer expects.

The Debug configuration of the UI project builds as x64 even though the configuration name is `x86`. The Release configuration of that project is set to x86.

### Run

1. Start `Vanquisher.exe` as Administrator on the Hyper-V host.
2. Use **Tools → Initialize Hyper-V host**, then **Check Config**, to refresh the checklist.
3. Double-click any incomplete item to open its setup path.
4. Use **Tools → Create Cluster** after the hosts are domain-joined and the clustering feature is installed.
5. Use the main-window buttons for Corefig (**Control Panel**), Explorer++, 5nine Manager (**HyperV Management**), Task Manager, PowerShell, Command Prompt, the iSCSI Initiator, and Event Viewer.

`app.config` (copied next to the executable as `Vanquisher.exe.config`) sets:

- `CorefigPath` — Corefig script folder
- `ExploerPlusPath` — Explorer++ folder
- `FiveNineInstallPath` — 5nine Manager installer folder
- `pshvm30` — PSHVM30 / event viewer folder
- `Website` — URL opened from the About dialog

### Installer

`vanquisherPackage.nsi` is an NSIS 2 Modern UI script. Compile it with NSIS after a Debug build. The installer:

- Requires .NET Framework 4.0
- Installs to `C:\Vanquisher\` by default
- Copies the Debug output
- Starts `Vanquisher.exe`
- Adds a `Run` registry value so Vanquisher starts at logon

## Repository layout

```
Vanquisher.sln              Visual Studio solution
HyperVLayout/               WinForms UI and bundled host tools
VanquisherAPI/              PowerShell / WMI helper library
Vanquisher_Test/            Unit tests
packages/                   NuGet packages used by the 2014 build
pshvm30/                    Additional PSHVM30 scripts and utilities
vanquisherPackage.nsi       NSIS installer script
readme.txt                  Original installer readme
License.txt                 License notice
```

## License

See [License.txt](License.txt). The About dialog also states that the program is freeware.

## Historical note

Vanquisher was written in 2014 for Windows Server 2012-era Hyper-V administration. The source, bundled third-party tools, and installer scripts are preserved as they were used then. Expect .NET Framework 4.0, Visual Studio 2010 project files, NSIS, and Windows Server 2012 management APIs. Treat this repository as a historical automation project, not as a current Hyper-V deployment product.
