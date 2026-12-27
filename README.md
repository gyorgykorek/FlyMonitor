# FlyMonitor
FlyMonitor is a native macOS system monitor for Apple silicon. Track CPU, memory, network activity and local AI agent processes from your menu bar, desktop widgets and dashboard.

<div align="center">

<img width="256" height="256" alt="icon" src="https://github.com/user-attachments/assets/ff30bc09-a03a-4e8c-9e38-06b5595a3658" />


# FlyMonitor

**Your Mac, in clear view.**

A native macOS system monitor for the menu bar, desktop and dashboard.

**0.3.1 Preview** · macOS 26+ · Apple silicon · English

[[Download DMG](https://github.com/gyorgykorek/FlyMonitor/releases/download/macos/FlyMonitor-0.3.1-arm64.dmg)] · [[Download PKG](https://github.com/gyorgykorek/FlyMonitor/releases/download/macos/FlyMonitor-0.3.1-arm64.pkg)] · [[SHA-256](https://github.com/gyorgykorek/FlyMonitor/releases/download/macos/SHA256SUMS.txt)] 
</div>

> [!IMPORTANT]
> This developer preview has an ad hoc app signature. macOS may block a downloaded copy. 
<img width="1440" height="900" alt="image" src="https://github.com/user-attachments/assets/06faf3e7-0d3a-4489-8607-f72b1f0b89ee" />


## Why I built it

When I started working with several AI agents at once, I wanted to know what they were doing to my Mac. How much memory did each helper use? Was a build still keeping the CPU busy?

I wanted to check without leaving my editor. FlyMonitor started with a small desktop widget and a popover in the menu bar. Now I can follow a spike into the dashboard and see which local processes are doing the work.

— György Korek, developer of FlyMonitor

## What you can see

| Menu bar popover | Live desktop panel |
| :---: | :---: |
| <img width="760" height="1050" alt="menu" src="https://github.com/user-attachments/assets/edbc3d72-1c7e-4fcf-9ded-c5c60f1afbd9" />
| <img width="2280" height="1492" alt="overview" src="https://github.com/user-attachments/assets/5154eda2-d16c-4e1a-b776-1534c3098904" />

Check the busiest CPU and memory users. | Pin a compact set of readings beside your work. |

- **Dashboard** · Reorder, resize or hide cards. Open a card for details and local history.
- **CPU and memory** · Inspect individual cores, CPU load, wired memory, compression and swap.
- **Storage, network and power** · Follow disk activity, select a network interface or check your battery.
- **Processes** · Search local processes and sort by CPU or memory to find agent helpers, apps and build tools.
- **Desktop widgets** · Choose from six WidgetKit views. macOS schedules their snapshots. The live desktop panel refreshes while FlyMonitor is running.
- **Appearance** · Follow the system theme or choose light or dark mode.

FlyMonitor measures activity on your Mac. Remote inference, cloud usage and API charges are outside its scope. Screenshots show readings from a real Mac during development.

## Install

You need a Mac with an Apple silicon chip and macOS 26 or later. No Xcode installation or separate runtime is needed. Intel Macs are unsupported.

Choose **one** installer. Both include the same app and WidgetKit extension. On GitHub, select **Download raw file** if a link opens the file preview.

### Option 1 · Disk image

1. [[Download DMG](https://github.com/gyorgykorek/FlyMonitor/releases/download/macos/FlyMonitor-0.3.1-arm64.dmg)] 
2. Open the image and drag **FlyMonitor** to **Applications**.
3. Eject the image and launch **FlyMonitor** from Applications.

### Option 2 · Guided installer

1. [[Download PKG](https://github.com/gyorgykorek/FlyMonitor/releases/download/macos/FlyMonitor-0.3.1-arm64.pkg)] 
2. Open it and follow macOS Installer. It installs the app in `/Applications/FlyMonitor.app` and may request administrator approval.
3. Open FlyMonitor from Applications. No restart is required.

### Verify your download

Compare the SHA-256 hash of your download with [[SHA-256](https://github.com/gyorgykorek/FlyMonitor/releases/download/macos/SHA256SUMS.txt)] . With both files and the checksum list in the same folder, run this command there.

```sh
shasum -a 256 -c SHA256SUMS.txt
```

For just one installer, run `shasum -a 256 FlyMonitor-0.3.1-arm64.dmg` or use the PKG filename. A matching checksum confirms the file matches the published copy. It does not authenticate the publisher.

## First launch

Allow two samples for the first CPU and network rates. Click the wing in the menu bar to open the popover. Closing the dashboard leaves monitoring active.

| Shortcut | Action |
| --- | --- |
| ⌘1 | Show the dashboard |
| ⌘2 | Show or hide the live desktop panel |
| ⌘, | Open Settings |
| ⌘Q | Quit FlyMonitor |

To add a WidgetKit widget, open **Edit Widgets** on your Mac desktop and search for **FlyMonitor**. In this preview the extension samples independently. It does not share the main app’s saved history or custom panel preferences. Availability depends on macOS accepting the local extension.

## Privacy and support

Monitoring works offline without an account or telemetry. Recent history stays on your Mac for up to one hour. Change retention in **Settings → Monitoring**. The history database excludes process names, account names and network addresses.

**About & Support** includes the project story and optional personal contributions to György Korek. Contributions go to him personally, not to FlyIT Kft. They grant no goods, services, licenses, extra features or rights to future work. The complete terms are available in the app before you acknowledge them. FlyMonitor does not process payments.

## Update or uninstall

Quit FlyMonitor with **⌘Q** before replacing it. Use one of the installers above to update. To uninstall, remove any desktop widgets and move FlyMonitor from Applications to the Trash. This leaves your preferences and local history in place. The history database is in `~/Library/Application Support/FlyMonitor/`.

## About this repository

This repository distributes the macOS preview, screenshots and documentation. Application source code is maintained separately. If you report a problem, include your macOS version, chip family, FlyMonitor version and steps to reproduce it. Remove personal data from screenshots before sharing them.

Developed in Hungary by György Korek at [FlyIT Kft.](https://flyit.hu/).
