<p align="center"><img src="docs/media/project-banner.svg" width="100%" alt="Lantern — Host and manage Minecraft Java servers from your Mac."></p>

<h1 align="center">Lantern</h1>
<p align="center">Host and manage Minecraft Java servers from your Mac.</p>
<p align="center"><kbd>macOS 14+</kbd> &nbsp; <kbd>Apple Silicon</kbd> &nbsp; <kbd>SwiftUI</kbd> &nbsp; <kbd>Minecraft Java</kbd></p>

Lantern is a native macOS app for hosting Minecraft Java Edition servers. Its dashboard brings server profiles, worlds, backups, compatible mod installation, and live performance into one place.

## What you can manage

| Area | Purpose |
| --- | --- |
| Server profiles | Keep multiple server setups organized and switch between them |
| Worlds and backups | Find server files and manage world data and backups |
| Loaders and mods | Configure supported server loaders and compatible mods |
| Performance | Inspect live server performance through the dashboard |
| Runtime | Download the Java runtime when starting a server |

## How the pieces fit

```mermaid
flowchart TD
    Dashboard["Native Mac dashboard"] --> Profiles["Server profiles"]
    Profiles --> Server["Minecraft Java server"]
    Profiles --> Files["Worlds, configuration, and backups"]
    Server --> Metrics["Java telemetry helper"]
    Metrics --> Dashboard
    Helpers["Bundled Python helpers"] --> Files
```

## Install on Mac

Lantern runs on **Apple Silicon with macOS 14 or later**.

1. Download `Lantern.zip` from [the latest release](https://github.com/sathwikcherott/lantern/releases/latest).
2. Unzip it, move `Lantern.app` to Applications, and open it.
3. If macOS blocks the first launch, use **System Settings → Privacy & Security → Open Anyway**. The release uses an ad hoc signature. See [Apple’s first-launch instructions](https://support.apple.com/en-us/102445).

Lantern can download Java when you start a server. For world management and sleep features, install Apple's Command Line Tools using `xcode-select --install` if `/usr/bin/python3` is unavailable.

## Build on macOS

Use an Apple Silicon Mac with macOS 14+, Xcode Command Line Tools, and a JDK with `javac` and `jar` supporting Java 17 as a compilation target.

```sh
git clone https://github.com/sathwikcherott/lantern.git
cd lantern
./build.sh
```

Unzip `build/Lantern.zip` and open `Lantern.app`. The build script compiles the native app, builds its Java telemetry helper, bundles Python resources, and applies an ad hoc signature.

## Where server data lives

Local server data is stored under:

```text
~/Library/Application Support/Lantern Minecraft/
```

In the app, select a server and choose **World → Open server folder** to locate its files.

## Source map

| Path | Responsibility |
| --- | --- |
| `Sources/` | Native app, server management, performance, loaders, files, and onboarding |
| `Resources/*.py` | World, player data, mod checks, and sleep helpers |
| `Resources/vendor/` | Bundled Python dependencies and their licenses |
| `Telemetry/LanternMetrics.java` | Java server telemetry helper |
| `build.sh` | Build, bundle, sign, and ZIP packaging |

Lantern manages **Java Edition** servers. Bedrock connectivity depends on additional compatible server-side software and is not implied by the app.
