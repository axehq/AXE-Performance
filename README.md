<p align="center">
  <img src="assets/axe-256.png" width="120" height="120" alt="AXE Performance logo">
</p>

<h1 align="center">AXE Performance</h1>

<p align="center">
  A lightweight performance monitor and PC diagnostics tool for Windows 10 and 11.<br>
  Dark, minimal and <b>read-only by default</b>: AXE never changes your system on its own.
</p>

<p align="center">
  <a href="../../releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/axehq/AXE-Performance?label=Latest&color=338CED&style=for-the-badge"></a>
  <a href="../../releases/latest"><img alt="Downloads" src="https://img.shields.io/github/downloads/axehq/AXE-Performance/total?label=Downloads&color=4C7DFF&style=for-the-badge"></a>
  <img alt="Windows 10/11 x64" src="https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-0078D4?style=for-the-badge&logo=windows&logoColor=white">
</p>

<p align="center">
  <img src="docs/images/01-dashboard.png" alt="AXE Performance dashboard" width="860">
</p>

## Download

1. Open the [latest release](../../releases/latest) and download **`AxePerformance-Setup.exe`**.
2. Run it and choose **Yes**. AXE is installed for your user (no administrator rights), shows up in the Start menu and Windows search, and can be uninstalled from Windows. Your settings and history are kept.
3. Prefer not to install? Download `AxePerformance.exe` and just run it.

| File | Description |
| --- | --- |
| `AxePerformance-Setup.exe` | Installer. Recommended. |
| `AxePerformance.exe` | Portable build. Nothing to install. |
| `AxePerformance-net8.exe` | Smaller build. Requires the [.NET 8 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/8.0). |

The executable is not signed with a code-signing certificate, so Windows SmartScreen may say "Windows protected your PC". Choose **More info › Run anyway**. To check your download, run this in PowerShell and compare it with the file on the release page:

```powershell
Get-FileHash .\AxePerformance.exe
```

## Is it safe?

* **Read-only by default.** AXE only looks. Anything that changes your PC (game tweaks, startup apps, power plan, disk cleanup) asks for your consent, needs a confirmation, is logged and can be undone where possible. Windows services are never touched.
* **No telemetry, no accounts.** Your data stays on your PC.
* **Very little network.** Only the latency probes you configure and an optional daily update check against this page.
* **Signed updates.** Updates use an ECDSA P-256 signature. AXE asks before installing one, verifies the signature and refuses any file that does not match.
* **Nothing injected into games.** Frame statistics come from Windows' own frame events. There is no overlay and no hooking.
* **AXE does not download or install drivers.** It only links to the vendor's official page.

## Features

<table>
<tr>
<td width="50%" valign="top">

### Monitoring
Real-time CPU, GPU, RAM, disk and network usage, temperatures per sensor, and the processes that use too many resources.

### Network
Latency, jitter and packet loss to your router and to the targets you choose.

### History
Charts with a shared cursor and an *incident* marker that captures what happened around a stutter.

</td>
<td width="50%" valign="top">

### Check my PC
One click lists the most important things to look at, ordered by priority: drivers, devices with errors, disk health and wear, hardware errors (WHEA), blue screens, unexpected shutdowns and GPU driver resets from the last 30 days.

### Analysis
Bottleneck detection and recommendations based on your hardware, each with how to apply it manually.

### Game sessions
Average FPS, 1 % low, 0.1 % low and stutters, with a frame-time chart and a comparison with your previous session. A live view shows FPS, CPU, GPU and RAM with alerts while you play.

### Game tweaks and mouse test
Reversible switches for Game Bar recording, mouse acceleration, animations, transparency and hibernation, plus a test for your mouse's report rate and ghost double clicks.

</td>
</tr>
</table>

<p align="center">
  <img src="docs/images/02-network.png" alt="Network latency, jitter and packet loss" width="49%">
  <img src="docs/images/04-analysis.png" alt="Analysis: bottlenecks and recommendations" width="49%">
</p>

**Also included:** startup apps, disk cleanup, power plan and game-mode helpers (always with confirmation and undo) · exportable diagnostic reports with optional anonymization · notification-area icon and mini mode · alerts for high temperatures and ping · signed in-app updates · **English, Spanish and German**.

### Game sessions: what to expect

AXE reads Windows' DirectX 9–12 frame events, so it needs to run as administrator for this feature only. It cannot measure Vulkan or OpenGL games, or games whose anti-cheat blocks the trace (for example EA anti-cheat or Roblox). When something cannot be measured, AXE says so instead of showing a made-up number.

<p align="center">
  <img src="docs/images/08-game-tweaks.png" alt="Reversible game tweaks" width="49%">
  <img src="docs/images/09-mouse-test.png" alt="Mouse test: report rate and double clicks" width="49%">
</p>

<p align="center">
  <img src="docs/images/10-live-view.png" alt="Live view during a game session" width="70%">
</p>

<p align="center">
  <img src="docs/images/07-settings.png" alt="Settings" width="70%">
</p>

## Requirements

* Windows 10 or 11, 64-bit.
* Administrator rights are only needed for optional features: game sessions and advanced sensors.

## Updating

AXE can check for updates once a day (you can turn it off in Settings). It always asks before installing, and you can also download the new version from [Releases](../../releases/latest).

Version 1.4.0 and older cannot find new versions by themselves: close AXE from its notification-area icon and run `AxePerformance-Setup.exe` from Releases once.

---

<p align="center"><sub>AXE Performance · made by <a href="https://github.com/axehq">axehq</a></sub></p>
