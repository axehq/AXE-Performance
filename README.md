<p align="center">
  <img src="assets/axe-256.png" width="128" height="128" alt="AXE Performance logo">
</p>

<h1 align="center">AXE Performance</h1>

A lightweight performance monitor and diagnostics tool for Windows 10 and 11 (64-bit).
Dark, minimal and read-only by default: AXE never changes your system on its own.

[**Download the latest release →**](../../releases/latest)

| File | Description |
| --- | --- |
| `AxePerformance.exe` | Portable build. Nothing to install. |
| `AxePerformance-net8.exe` | Smaller build. Requires the [.NET 8 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/8.0). |

## Features

**Monitoring**
- Real-time CPU, GPU, RAM, disk and network usage, plus temperatures per sensor.
- Network latency, jitter and packet loss.
- Processes that use too many resources, with filters.
- History charts with a shared cursor and an "incident" marker to capture what happened around a stutter.

**Diagnostics**
- **Check my PC**: one click lists the most important things to look at, ordered by priority.
- Outdated or missing drivers (with a link to the official vendor page), devices with errors, disk health and wear.
- Hardware errors (WHEA), blue screens, unexpected shutdowns and GPU driver resets from the last 30 days.
- Bottleneck analysis and recommendations based on your hardware.
- Exportable diagnostic reports.

**Game sessions**
- Average FPS, 1% low, 0.1% low and stutters for a game, with a frame-time chart and a comparison with your previous session.
- Passive capture through Windows' own frame events (DirectX 9–12). Nothing is injected into the game and there is no overlay.

**Optimization tools**
- Startup apps, disk cleanup, power plan and game-mode helpers.
- Every change requires your confirmation, is logged and can be undone where possible. Windows services are never touched.

Available in English, Spanish and German.

## Privacy and safety

- No telemetry and no accounts. Data stays on your PC.
- Network traffic is limited to the latency probes you configure and an optional daily update check against this page.
- Updates are signed (ECDSA P-256). AXE asks before installing one, verifies its signature and refuses any file that does not match.
- AXE does not download or install drivers.

## Requirements

- Windows 10 or 11, 64-bit.
- Administrator rights are only needed for optional features such as game sessions and advanced sensors.

## Notes

The executable is not signed with a code-signing certificate, so Windows SmartScreen may show a warning the first time you run it. Choose **More info → Run anyway**.
