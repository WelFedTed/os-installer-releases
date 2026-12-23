# <img src="docs/icon.png" width="40" align="top" alt=""> OS Installer

A small Windows tool that installs Windows onto a drive the way deployment technicians do it by hand: partition, apply the image, make it bootable, add drivers.

1. **Prepare the drive.** Pick a disk and how the PC will boot: UEFI (GPT) or BIOS / Legacy (MBR). OS Installer erases the disk and creates Microsoft's recommended partitions, with temporary drive letters.
2. **Apply Windows.** Choose a Windows **ISO** (or its `install.wim` / `install.esd`) and an edition; OS Installer applies it to `W:\` with DISM. You can drop the ISO on the window. (WinNTSetup or your own DISM command work too.)
3. **Make it bootable.** OS Installer copies the new Windows' boot files to the system partition with `bcdboot`, and sets up the recovery partition. The drive is meant for another PC, so it never adds a boot entry to the firmware of the PC it runs on.
4. **Apply unattended answer file** (optional). OS Installer copies your `unattend.xml` into the new Windows, where Windows Setup reads it when the PC first starts, and applies its offlineServicing settings with DISM. It tells you if the file is for another architecture than the Windows.
5. **Inject drivers** (optional). OS Installer adds every driver (`.inf`) in a folder and its subfolders to the new Windows with DISM, so it has them from its first boot, including the drivers inside downloads such as HP SoftPaqs (`sp101370.exe`), Lenovo's installers, `.msi` packages and `.zip`, `.7z`, `.cab` or `.rar` files. You can drop the folder, or a download, on the window.
6. **Eject drives.** OS Installer detaches the Windows ISO it mounted and removes the drive letters of the drive it prepared, so it can be unplugged and put in its PC. The drive stays readable, so you can still inject drivers into it without replugging.

The steps sit in one column with an *Include* checkbox beside each: **Apply all** runs the included ones one after another (prepare, apply, make bootable, …) with one click. It first points out anything missing, then shows what each step will do and what will be erased, and warns if the steps don't all use the same drive.

Steps 3 to 5 also work on a drive that already has Windows on it, such as one from another PC, even when its Windows partition has no drive letter: the app gives it a temporary one while it works. Steps that need administrator rights say so in red, with a link that restarts the app as administrator.

It is one small exe with a window and a command line, and it runs in full Windows and in **WinPE**, including a plain WinPE with no optional components added.

![screenshot](docs/screenshot.png)

> **It erases disks.** All the steps work, in Windows and WinPE, and drives it prepared and made bootable start with UEFI and with BIOS in testing. Preparing a drive deletes everything on it, so try it on a spare drive or in a virtual machine first, and please report how it goes on real PCs.

Before anything is erased, OS Installer shows what is on the drive and what it will get, and asks:

![confirming before a drive is erased](docs/prepare.png)

It will not prepare the drive Windows is running from, the drive OS Installer itself is on, write-protected drives, Storage Spaces drives or, in WinPE, the drive with WinPE or Windows Setup on it (usually the USB stick you started from). Preparing needs administrator rights.

![the steps, each with its Include checkbox, and Apply all](docs/drivers.png)

Apply all says what it will do, and what it will erase, before it starts:

![Apply all's summary](docs/apply-all.png)

## USB drives

USB drives are listed and prepared like internal ones, and the list updates by itself when you plug a drive in or take it out. USB SSDs and hard drives behave like internal disks. Some USB flash drives (the ones that report removable media) may refuse the GPT partition table that UEFI needs; if so, OS Installer says so. USB support is new and hasn't been tested on many devices yet, so please report what works and what doesn't.

## Applying Windows from an ISO

Step 2 takes a Windows ISO as it is (reading its editions doesn't need administrator rights): OS Installer mounts it (read-only, only while the app is open), finds `sources\install.wim` or `install.esd` inside, and lists the editions to choose from. It only offers empty partitions to apply to, so it never mixes Windows into a drive with files on it. You can also browse to the image, type its path, or drop the ISO, image or a copied ISO folder onto the window.

![applying Windows from an ISO](docs/apply.png)

Media with more than one architecture, such as a Media Creation Tool ISO or USB stick for both x86 and x64, get an **x86 / x64 / ARM64** choice: the PC's own architecture is chosen to start with, and the ones the image doesn't have are greyed out. `apply-image --arch` does the same on the command line.

## Injecting drivers

After applying Windows, step 5 (or `inject-drivers` on the command line) adds the drivers in a folder, such as the storage and network drivers for a new PC, to that Windows. It uses DISM, which WinPE and Windows include. Choose the Windows it found on the other drives, type, browse to or drop the folder (subfolders are included), and optionally allow unsigned drivers. Beside that option it shows how many drivers the folder holds and how many will be added: unsigned ones (no catalog next to the .inf that has a valid signature and lists the .inf; Windows' own drivers count as signed) only when you allow them.

Driver downloads don't need unpacking first. OS Installer looks inside programs and archives in the folder (an HP SoftPaq is a program with a CAB archive inside; many other makers' downloads carry a ZIP or 7z; Lenovo's and others' are Inno Setup installers; some are Windows Installer `.msi` packages) and reads them itself, **without running them**. It unpacks the ones with drivers onto the new Windows' drive, adds the drivers, and deletes the unpacked files. A few installers can't be read but have an option, documented by their maker, that only unpacks them (WiX bundles, Dell Update Packages, Intel Chipset and RST): OS Installer can run them with it, **after asking you each time**. WinPE can only run installers built for its own architecture (many are 32-bit), so unpack those in full Windows. Downloads of other kinds (InstallShield ones, for example), or password-protected ones, can't be read: unpack those with their own tool first. `list-drivers --drivers <folder>` on the command line shows what would be added.

## Watching it work

While a step runs, a window shows each stage as it happens, a progress bar (with DISM's percentage while Windows is applied) and how long it has taken. **Show details** shows everything diskpart, DISM, bcdboot and reagentc print, as they print it, and **Copy** puts it on the clipboard, handy for a bug report. Applying Windows, adding an answer file and injecting drivers can be stopped with **Cancel**, which first says what stopping leaves behind; erasing a drive and making it bootable take seconds and finish first. Opening a big ISO or driver folder shows the same window, with Cancel.

![the progress window, with details](docs/progress-details.png)

## Download

Get **os-installer.exe** from the [releases page](https://github.com/WelFedTed/os-installer-releases/releases). It is a single file for 64-bit Windows 10, Windows 11 and WinPE, with nothing to install.

- In Windows, double-click it.
- In WinPE, copy it to your WinPE USB stick (or into the image) and run it from the command prompt, for example `D:\os-installer.exe`. The window fills the screen.

## Partition layouts

Following Microsoft's guidance for [UEFI/GPT](https://learn.microsoft.com/windows-hardware/manufacture/desktop/configure-uefigpt-based-hard-drive-partitions) and [BIOS/MBR](https://learn.microsoft.com/windows-hardware/manufacture/desktop/configure-biosmbr-based-hard-drive-partitions) drives:

| UEFI · GPT | Size | Format |
|---|---|---|
| System (EFI) `S:` | 300 MB | FAT32 |
| Microsoft Reserved (MSR) | 16 MB | |
| Windows `W:` | rest of the drive | NTFS |
| Recovery `R:` | 1 GB | NTFS (hidden) |

| BIOS · MBR | Size | Format |
|---|---|---|
| System `S:` (active) | 300 MB | NTFS |
| Windows `W:` | rest of the drive, up to 2 TB | NTFS |
| Recovery `R:` | 1 GB | NTFS (hidden) |

The drive letters are only for the imaging step; Windows assigns its own on first boot. If S:, W: or R: is already taken, OS Installer uses the next free letters from Z: down, and shows which.

## Command line

The same exe works from a command prompt, which suits scripts and WinPE:

```bat
os-installer list-disks
os-installer prepare --disk 1 --firmware uefi
os-installer prepare --disk 1 --firmware uefi --yes
os-installer list-windows
os-installer list-editions --image D:\Win11.iso
os-installer apply-image --image D:\Win11.iso --index 6 --windows W:\
os-installer make-bootable --windows W:\
os-installer inject-drivers --windows W:\ --drivers D:\Drivers
os-installer env
os-installer --help
```

- `list-disks` lists the drives with their partitions, letters and labels, and says which can't be prepared and why. Add `--json` for JSON.
- `prepare` shows what is on the drive and the layout it will get, and changes nothing (exit code 3; 2 means the command line was mistyped). Only with `--yes` does it erase the drive and create the partitions; that needs an administrator command prompt (WinPE's always is). The disk numbers are the same as diskpart's.
- `list-editions` shows the editions in an ISO, `install.wim` or `install.esd`; `apply-image` applies one (by its index) to an empty partition and shows the percentage. Needs an administrator command prompt.
- `make-bootable` copies that Windows' boot files to its drive's system partition with `bcdboot` (UEFI for a GPT drive, BIOS for an MBR one) and sets up the recovery partition with its `Winre.wim` and `reagentc`. It leaves the boot menu of the PC it runs on alone. It works after a restart too, when the partitions have lost their letters. Needs an administrator command prompt.
- `list-windows` lists the Windows installations on other drives; `inject-drivers` adds every `.inf` in the folder and its subfolders to one of them (`--force-unsigned` adds unsigned drivers too). Needs an administrator command prompt.
- `check-update` says whether a newer version is out; `update` downloads it and replaces the exe.
- `apply-answer-file --windows W:\ --file unattend.xml` puts an answer file into the new Windows.
- `eject --disk N` removes a drive's letters so it can be unplugged.
- Add `--verbose` to any command to also see what diskpart, DISM, bcdboot and reagentc print.
- `env` says whether it is running in Windows or WinPE, whether it is running as administrator, and how the PC booted (UEFI or BIOS).
- `plan --firmware uefi --size-gb 476` shows the partitions for a drive of that size, without touching anything.

## Run as administrator

Partitioning a drive needs administrator rights. When the app is not running as administrator, the shield button at the top right restarts it through the Windows UAC prompt; answering No leaves it running as it was. The button is hidden once it is elevated, and in WinPE, which always runs as administrator.

## Light and dark

By default the window follows Windows' light or dark app mode, and switches when you change it. To keep it light or dark, open **Settings** with the cog button at the top right (or press F9) and choose a theme. The choice is remembered.

![dark mode screenshot](docs/screenshot-dark.png)

![Settings](docs/settings.png)

The screenshots are from WinPE, in a virtual machine with two virtual disks.

## Updates

When the app starts, it asks GitHub whether a newer version is out. If one is, a banner says so, with **Update now**: the app downloads the new `os-installer.exe` from this page's releases, checks it (size, SHA-256 and version), puts it in place of the old one and restarts. **Settings > Updates** has **Check for updates** and a switch for the check at startup. In WinPE without a network, the check at startup stays quiet.

## Privacy

Everything happens on your PC. There is no telemetry and no account. The app sends only two things: the update check, a request to GitHub for the latest release of this repository (turn it off in Settings), and crash reports, **only if you turn them on** in Settings > Privacy.

A crash report has the app's version, how long it had been running and which steps it had started; the version of Windows or WinPE, the processor type, and the graphics card and its driver's version; and the error and where it happened: places in OS Installer's code, and the file names (without folders) of the Windows components and other libraries involved. It never has names, your files, your drives, addresses, or an ID of you or your PC. After a crash the report is kept on your PC, ten at most, and sent to the app's own crash server the next time the app starts (in WinPE it is lost if the PC restarts first). Like any website, the server sees your IP address while it receives a report; it is not in the report. Turning the setting off deletes reports that haven't been sent, and while it is off nothing is saved or sent.

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/WelFedTed/os-installer-releases/issues).

---

<a href="https://slint.dev"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/MadeWithSlint-logo-light.png">
  <source media="(prefers-color-scheme: light)" srcset="docs/MadeWithSlint-logo-dark.png">
  <img alt="#MadeWithSlint" src="docs/MadeWithSlint-logo-whitebg.png" width="160">
</picture></a>

OS Installer is not open source; the source code is not published. It is built with [Slint](https://slint.dev), and carries the Cascadia Mono font (SIL Open Font License). © 2026 Bashful Buck. All rights reserved.
