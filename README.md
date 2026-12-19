# AXE Performance

Performance monitor and safe optimizer for Windows 10/11 (64-bit) · Monitor de rendimiento y optimizador seguro para Windows 10/11 (64 bits).

**Download / Descarga:** [Releases](../../releases/latest)

- `AxePerformance.exe` — portable, nothing to install / portátil, no hace falta instalar nada.
- `AxePerformance-net8.exe` — smaller, needs the [.NET 8 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/8.0) / más pequeño, necesita .NET 8.

## What it does / Qué hace

- Live CPU, GPU, RAM, disk, network and temperatures; ping, jitter and packet loss.
- History charts, bottleneck analysis and hardware-specific tips.
- **Check my PC**: one button that lists the most important things to improve.
- Optimization tools (startup apps, game mode, disk cleanup, power plan…) that only act when you ask and confirm; changes are logged and, where possible, can be undone. Services are never touched.
- English, Español, Deutsch.

## Safety / Seguridad

- Read-only by default. No telemetry. No drivers installed.
- Updates: AXE checks this page at most once a day and **asks before installing**. Every release is signed (ECDSA P-256) and AXE refuses any file whose signature does not match.
- The exe is not code-signed with a certificate, so Windows SmartScreen may warn the first time: *More info → Run anyway*.
