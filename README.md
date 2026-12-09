# WhoCrashed 7.10 Download for Windows (x64)

![version](https://img.shields.io/badge/version-7.10-00C853) ![platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D4) ![installer](https://img.shields.io/badge/installer-10.9_MB_EXE_installer-informational) ![SHA-256](https://img.shields.io/badge/SHA--256-published-00a86b)

## Overview

**WhoCrashed** reads the crash dumps Windows leaves behind and names the driver that was running when the machine stopped, so a reboot without a blue screen turns into a name, a version and a file path.

<p align="center">
  <a href="https://www.resplendence.com/download/whocrashedSetup.exe" rel="nofollow">
    <img src="https://img.shields.io/badge/DOWNLOAD-WhoCrashed_7.10_%C2%B7_10.9_MB_EXE_installer-00C853?style=for-the-badge&logo=windows&logoColor=white" alt="Download WhoCrashed">
  </a>
</p>

| | |
|---|---|
| **Version** | 7.10 (Home Edition) |
| **OS** | Windows 11, Windows 10, Windows 8.1, Windows 7 (64-bit) |
| **License** | Free for personal use; Professional licence for business |
| **Size** | 10.9 MB (EXE installer) |
| **SHA-256** | published in the release assets |

## Description

Windows writes a small dump to `C:\Windows\Minidump` every time the kernel stops, and a full memory image to `C:\Windows\MEMORY.DMP` when it is configured to. Those files are unreadable without a debugger. WhoCrashed opens them, runs the analysis and prints a verdict in plain language: the bug check code, its meaning, the four parameters, and the driver the debugger points at.

The output has three parts. The summary names the probable cause and the module, for example `nvlddmkm.sys` with a version and a date. The detail block decodes the bug check and explains what the parameters describe. The driver list shows everything that was loaded at the moment of the crash, with the suspect highlighted, so a machine with two hundred modules collapses to the one that matters.

Analysis runs locally, but the first pass may download symbols so the debugger can resolve function names. Without symbols the verdict still appears, only with fewer function names. On a machine with no internet access the tool works, it just says less.

Dumps from another computer can be opened directly: copy `MEMORY.DMP` or a `.dmp` file from the failing machine, point the tool at it, and the same report appears. This is the usual route on a server that must not be touched, or on a disk pulled from a machine that no longer boots.

The Home Edition covers personal use. In a company, on a shared support bench or on a client's machine, the Professional licence applies; the program states this at first launch and the licence text repeats it.

## Works with

| | |
|---|---|
| OS | Windows 11, Windows 10, Windows 8.1, Windows 7 |
| Architecture | x64; 32-bit dumps are read on the 64-bit build |
| RAM | 256 MB free; large kernel dumps need more |
| Disk | ~60 MB installed, plus space for symbols |
| Dump types | minidump, kernel dump, complete memory dump |
| Rights | Administrator for `C:\Windows\Minidump` and `MEMORY.DMP` |

## Install

1. Run `whocrashedSetup.exe`. The installer is a standard Windows setup with a licence page and a destination folder.
2. Keep the default path, or pick a folder that is not synchronised to a cloud drive.
3. Finish the wizard. A reboot is not required.
4. Start **WhoCrashed** from the Start menu and press **Analyze**. The tool scans the dump folder and lists every crash it finds.
5. Select a crash to read the report; the driver name in the summary is what you search for.

## Silent install

The installer is built with Inno Setup, so the standard switches apply:

```cmd
whocrashedSetup.exe /VERYSILENT /SUPPRESSMSGBOXES /NORESTART /SP-
```

`/VERYSILENT` hides the wizard, `/SUPPRESSMSGBOXES` accepts the defaults, `/NORESTART` keeps the machine up and `/SP-` skips the "ready to install" page. For a support bench, pair it with a scheduled task that runs the analysis after a crash and writes the report to a share.

## Verify the download

```powershell
Get-FileHash .\whocrashedSetup.exe -Algorithm SHA256
```

The digest must match the line in `SHA256SUMS.txt` from the release assets. `certutil -hashfile whocrashedSetup.exe SHA256` prints the same value. If it differs, delete the file: repacked installers for crash tools are a known carrier for unwanted extras.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| No crashes listed | Windows is set to write no dump, or the folder is empty | System Properties → Advanced → Startup and Recovery → set "Small memory dump" |
| Analysis ends with "unknown" | Symbols unavailable or the dump is truncated | Check the symbol path, re-run with internet access |
| Report names a driver that is not installed any more | The dump predates a driver update | Compare the driver date in the report with the current one |
| Access denied on `MEMORY.DMP` | The file is locked by the system | Copy it first, then open the copy |
| Setup exits silently with code 5 | Not elevated | Run the installer as administrator |

## FAQ

**Is it free at work?** The Home Edition is free for personal use. Business use requires the Professional licence, which is stated at first launch and in the licence file.

**Does it fix the crash?** No. It identifies the driver and the bug check; the fix is a driver update, a rollback or a hardware check.

**Does it need the internet?** Only for symbols. Without a connection the analysis still runs, with less detail in function names.

**Can it read a dump from another PC?** Yes. Copy the `.dmp` or `MEMORY.DMP` file and open it through the file menu.

Run the installer, press Analyze, and the first report names the driver to update or roll back.
