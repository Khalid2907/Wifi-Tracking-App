<img src="Assets/AppIcon.iconset/icon_128x128.png" width="80" height="80" alt="WiFi Monitor app icon">

# WiFi Monitor

Track how much data your computer has used **since your last subscription renewal**. Start a period on any day, enter your plan allowance, and see downloads, uploads, and remaining gigabytes alongside your calendar history. Usage history stays on your device.

[![Platform checks](https://github.com/Khalid2907/Wifi-Tracking-App/actions/workflows/checks.yml/badge.svg?branch=main)](https://github.com/Khalid2907/Wifi-Tracking-App/actions/workflows/checks.yml)

## Track a renewal

1. Open the dashboard and select **Start new period…** when you renew. The previous period stays in your history, even if you renew twice in one month.
2. Enter **Plan allowance (GB)** to see the percentage used, remaining data, or overage.
3. After 24 hours, check your average daily usage. With a positive usage rate and remaining allowance, the dashboard estimates how many days the plan will last.

The estimate reflects traffic observed on this computer. Other devices sharing the plan can use part of the same allowance. [Subscription period guide](docs/SUBSCRIPTION_PERIODS.md)

## Choose your platform

| | macOS | Windows |
|---|---|---|
| Desktop app | SwiftUI dashboard and menu bar | WinUI 3 dashboard and system tray |
| Subscription scope | Wi-Fi, all interfaces, or one selected interface | Hardware Wi-Fi adapters |
| Network history | Daily and lifetime usage grouped by observed Wi-Fi name | Per-interface history with the connected Wi-Fi name shown live |
| Availability | Local build for macOS 13 or later | Development build targeting Windows 11. Desktop and hardware validation are pending. |

## Build from source

[Download the source ZIP](https://github.com/Khalid2907/Wifi-Tracking-App/archive/refs/heads/main.zip) and extract it, or clone the repository. Both editions currently ship as source.

### macOS

With Swift 6 installed, run these commands from the repository root. Open the dashboard from the menu bar.

```sh
./BuildApp.sh
open "build/WiFi Monitor.app"
```

Run `swift run WiFiMonitorChecks` for the calculation and persistence checks. [macOS development guide](docs/macos/README.md)

### Windows

Open `Windows/NetworkMonitor.sln` in Visual Studio with the .NET 10 SDK, WinUI and MSIX tooling installed. Select **NetworkMonitor.App** as the startup project and choose **x64** or **ARM64** to match the target device. [Windows build instructions](Windows/README.md)

## Measurement and privacy

The apps read cumulative interface counters and store aggregates in local SQLite databases. They use no packet capture or telemetry. Totals can include local traffic, and an all-interface total can count traffic at multiple layers when a VPN or bridge is active.

## Engineering notes

- [macOS architecture](docs/macos/PHASE1-RESEARCH.md) · [Benchmark observations](docs/macos/BENCHMARK.md) · [Distribution checklist](docs/macos/PUBLISHING_CHECKLIST.md)
- [Windows architecture and compatibility](docs/windows/PHASE1-RESEARCH.md)
- [Automated macOS checks and Windows core tests](https://github.com/Khalid2907/Wifi-Tracking-App/actions/workflows/checks.yml)
