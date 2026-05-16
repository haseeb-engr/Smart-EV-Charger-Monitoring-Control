# AmbiCharger MQTT Tools

Windows desktop tools for testing and monitoring the **AmbiCharger** EV charging system over **MQTT**. Use them together with an MQTT broker and the AmbiCharger hardware (or firmware) to verify that the charger publishes and consumes the expected topics and payloads.

| Application | Role |
|-------------|------|
| **AmbiBroadcaster** | MQTT **publisher** — simulates meter, load, EV charger, and inverter telemetry (manual or automated burst publishing). |
| **AmbiMonitor** (`ambiCharge`) | MQTT **subscriber** — connects to the same broker, subscribes to device topics, and displays live values in a dashboard UI. |

Developed for **eFI TH-OWL** / AmbiCharger integration work.

## Architecture

```mermaid
flowchart LR
  subgraph tools [Windows tools]
    B[AmbiBroadcaster]
    M[AmbiMonitor]
  end
  BRK[(MQTT broker)]
  CHG[AmbiCharger device]

  B -->|publish test data| BRK
  M -->|subscribe + UI| BRK
  CHG <-->|handshake / telemetry| BRK
```

1. Run an MQTT broker (e.g. Mosquitto on the charger PC or a test host).
2. Point **AmbiBroadcaster** at the broker IP/port and publish topics (or use preset simulators: EM, EL, EVc, Inverter).
3. Point **AmbiMonitor** at the same broker; open Electric Meter, Electric Load, EV Charger, or Inverter views to confirm messages arrive and the UI updates.
4. With the real **AmbiCharger** connected, verify that live device traffic matches what the monitor displays.

Topic naming follows `user/<device>/{id}/info|monitor|status/...`. See [docs/MQTT_TOPICS.md](docs/MQTT_TOPICS.md) for the full list.

## Screenshots

_Add screenshots of AmbiBroadcaster and AmbiMonitor here after uploading to GitHub (drag images into the README editor or place them under `docs/images/`)._

## Requirements

- **Windows** 10 or later
- **Visual Studio 2019+** (or Build Tools) with **.NET Framework 4.8** workload
- **NuGet** (restore packages before build)
- An **MQTT broker** reachable on TCP (default port often `1883`)

## Repository layout

```
AmbiCharger_VS/
├── AmbiBroadcaster/          # Publisher app (Windows Forms)
│   ├── AmbiBroadcaster.sln
│   └── WindowsFormsApp2/     # Main project source
├── AmbiMonitor/              # Monitor app (Windows Forms)
│   ├── AmbiMonitor.sln
│   └── WindowsFormsApp1/     # Main project (output: ambiCharge.exe)
├── AmbiCharger.sln           # Combined solution (both apps)
├── docs/
│   ├── MQTT_TOPICS.md
│   └── UPLOAD_TO_GITHUB.md
├── LICENSE
└── README.md
```

## Build from source

1. Clone the repository.
2. Open **`AmbiCharger.sln`** in Visual Studio (or open either app’s `.sln` separately).
3. **Restore NuGet packages** (Solution Explorer → right-click solution → Restore NuGet Packages).
4. Set configuration to **Release** and build:
   - AmbiBroadcaster → `AmbiBroadcaster\WindowsFormsApp2\bin\Release\WindowsFormsApp2.exe`
   - AmbiMonitor → `AmbiMonitor\WindowsFormsApp1\bin\Release\ambiCharge.exe`

Command line (if `nuget` and MSBuild are on PATH):

```powershell
nuget restore AmbiCharger.sln
msbuild AmbiCharger.sln /p:Configuration=Release
```

## Quick start (runtime)

### AmbiBroadcaster

1. Enter broker **IP** and **port**, click **Connect**.
2. Either:
   - Choose **Main topic** / **Sub topic**, enter a **payload**, click **Publish**, or
   - Click **EM**, **EL**, **EVc**, or **Invrt** to stream simulated data (adjust interval with the vertical slider; **Stop** ends streaming).

### AmbiMonitor

1. Enter broker **IP** and **port**, click **Connect**.
2. Use the sidebar: **Electric Meter**, **Electric Load**, **EV Charger**, **Inverter**.
3. When messages arrive on subscribed topics, labels and gauges update automatically.

Use the same broker address in both applications when testing locally.

## Pre-built executables

Release binaries are not checked into Git. Build from source as above, or download artifacts from **GitHub Releases** if you attach your `.exe` files there (see [docs/UPLOAD_TO_GITHUB.md](docs/UPLOAD_TO_GITHUB.md)).

## Technology

- C# / **.NET Framework 4.8**
- **Windows Forms**
- [**MQTTnet**](https://github.com/dotnet/MQTTnet) 4.3.7

## Contributing

Issues and pull requests are welcome. Please keep changes focused and match existing code style.

## License

[MIT](LICENSE) — Copyright (c) 2024 Haseeb / eFI TH-OWL.

## Author

**Haseeb** — eFI TH-OWL (AmbiCharger 11 kW monitoring suite)
