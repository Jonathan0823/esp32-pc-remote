<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/banner-dark.svg">
    <img alt="ESP32 PC Remote: wake your PC by voice, Telegram or MQTT" src="docs/assets/banner-light.svg" width="100%">
  </picture>
</p>

<p align="center">
  <b>An ESP32-S3 that wakes your PC when you say “Jarvis.”</b><br>
  Add Telegram, MQTT, a private dashboard, and an optional Windows companion for voice-triggered media and custom actions.
</p>

<p align="center">
  <a href="https://github.com/Jonathan0823/esp32-pc-remote/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/Jonathan0823/esp32-pc-remote?label=release"></a>
  <a href="https://github.com/Jonathan0823/esp32-pc-remote/actions/workflows/ci-firmware.yml"><img alt="Firmware CI" src="https://img.shields.io/github/actions/workflow/status/Jonathan0823/esp32-pc-remote/ci-firmware.yml?branch=main&label=firmware%20CI"></a>
  <img alt="Board: ESP32-S3" src="https://img.shields.io/badge/board-ESP32--S3-555">
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-blue"></a>
</p>

<p align="center">
  <a href="#quickstart">Quickstart</a> •
  <a href="docs/getting-started.md">Full setup guide</a> •
  <a href="https://github.com/Jonathan0823/esp32-pc-remote/releases">Releases</a> •
  <a href="#documentation">Docs</a>
</p>

<p align="center">
  <img src="docs/assets/web-dashboard.gif" width="240" alt="Web dashboard showing PC wake controls and status">
  <img src="docs/assets/windows-companion-actions.png" width="500" alt="Windows companion Actions tab with PowerShell actions and their voice phrases">
</p>

## Why ESP32 PC Remote

A gaming PC, Moonlight/Sunshine streaming host or home-lab desktop doesn't need to run all day if something on the network can switch it on. An ESP32-S3 stays powered on your LAN, listens for “Jarvis,” and sends the Wake-on-LAN packet.

- **Voice runs locally.** Speech recognition happens on the ESP32, with no cloud speech service.
- **No port forwarding.** Telegram and MQTT reach the ESP32 from outside; nothing listens on the internet.
- **Start small.** Voice wake works alone. Telegram, MQTT, the dashboard, the Windows companion, and Grafana are all optional.
- **Light on Windows.** The companion used about 2.7 MB RAM and 0% CPU at idle in testing on a laptop and a desktop. These are observed results, not guarantees.

## Features

- 🎙 **Wake by voice.** Say “Jarvis,” then “wake.” The LED turns blue while it listens and flashes green when the packet is sent.
- 💬 **Telegram.** Send `/wake`, `/status` or `/ping` to your own bot, with a confirmation step before waking.
- 📡 **MQTT and a private dashboard.** Wake the PC and see its status, ESP32 health, replies, events and logs from a browser over secure WebSocket.
- 🖥 **Windows companion.** A Windows 11 x64 tray app that handles play/pause, next/back, mute and your own app, Batch or PowerShell actions, **by voice only**. Phrases sync to the ESP32 without reflashing.
- 🩺 **Health monitoring.** Reset reason, heap, WiFi and uptime through Serial, Telegram or MQTT, with optional Grafana Cloud logging.

<p align="center">
  <img src="docs/assets/windows-companion-add-action.png" width="380" alt="Windows companion adding an application action with an optional voice phrase">
  <img src="docs/assets/windows-companion-connection.png" width="380" alt="Windows companion Connection and security tab with listener address and client pairing">
</p>

> **Coming soon:** a short voice demo video.

## How it works

```mermaid
flowchart LR
    Voice["Local voice: Jarvis + command"] --> ESP32[ESP32-S3 on your LAN]
    Telegram[Telegram] --> ESP32
    Dashboard[Private web dashboard] <-->|MQTT over WebSocket| Broker[MQTT broker]
    Broker <--> ESP32
    ESP32 -->|Wake-on-LAN packet| PC[Your PC]
    ESP32 -->|Local HTTPS: media and custom actions| Companion[Optional Windows companion]
    Companion -->|On the running PC| PC
```

The ESP32 needs power and WiFi while the PC is off. The Windows companion is not needed for Wake-on-LAN, and it can only run actions while the PC is on.

## ESP32 PC Remote and ESP32 WoL Remote

This project grew out of [ESP32 WoL Remote](https://github.com/Jonathan0823/esp32-wake-on-lan-remote), which runs on any ESP32 but has no voice control.

| | [ESP32 WoL Remote](https://github.com/Jonathan0823/esp32-wake-on-lan-remote) | ESP32 PC Remote |
|---|:---:|:---:|
| Wake-on-LAN from Telegram and MQTT | ✓ | ✓ |
| Private web dashboard | ✓ | ✓ |
| Grafana Cloud logging | ✓ | ✓ |
| Offline “Jarvis” voice commands | | ✓ |
| Windows companion for media and custom actions | | ✓ |
| LAN OTA firmware updates | | ✓ |
| Board | any ESP32 | ESP32-S3 N16R8 + I2S microphone |
| Build tool | Arduino CLI | PlatformIO |

If you only have a plain ESP32 and don't want voice, use ESP32 WoL Remote.

## Quickstart

You need an ESP32-S3-DevKitC-1 N16R8, an I2S microphone, a PC that already wakes from another Wake-on-LAN tool ([setup guide](docs/wake-on-lan.md)), and [PlatformIO Core](https://docs.platformio.org/en/latest/core/installation/index.html).

```bash
git clone https://github.com/Jonathan0823/esp32-pc-remote.git
cd esp32-pc-remote
cp config.example.h config.h   # set WIFI_SSID, WIFI_PASS, PC_MAC and WOL_BCAST
pio run -t upload --upload-port /dev/ttyACM0
pio device monitor --port /dev/ttyACM0 --baud 115200
```

When Serial shows `[voice] listening for Jarvis`, say **“Jarvis,”** then **“wake.”**

Microphone wiring, every setting, and the optional Telegram, MQTT, dashboard, Windows and Grafana setup are in the [full setup guide](docs/getting-started.md).

## Limitations and security

- **Hardware support:** the firmware targets the ESP32-S3-DevKitC-1 N16R8, not every ESP32 board. Recognition quality depends on the microphone, placement, and noise.
- **PC status is a TCP probe:** use a DHCP reservation and an open service port. A failed probe does not necessarily mean the PC is powered off.
- **Keep credentials private:** do not commit `config.h`, dashboard `.env`, pairing tokens, or TLS private keys. Firmware and dashboard bundles can contain credentials.
- **Protect the dashboard:** `VITE_*` values are visible in the browser bundle. Use access control such as Cloudflare Access and a separate MQTT user with restricted topic ACLs.
- **Know the current TLS limitation:** the firmware's Telegram and MQTT clients use TLS but disable server-certificate verification. Do not assume they authenticate the remote server. The Windows media connection uses a paired CA and verifies the server.
- **Trust configured actions:** Windows applications/scripts run as the logged-in user, not in a sandbox. An uncertain media/action request is not automatically retried or queued for later execution.

## Documentation

| Guide | Use it for |
| --- | --- |
| [Getting started](docs/getting-started.md) | Hardware, wiring, configuration, first wake, and optional setup |
| [Commands and LED feedback](docs/commands.md) | Voice and Telegram commands, and what each LED colour means |
| [Troubleshooting](docs/troubleshooting.md) | What to check first when something doesn't work |
| [Wake-on-LAN setup](docs/wake-on-lan.md) | BIOS, Windows/Linux, network adapter, and TCP probe setup |
| [Jarvis wake word](docs/jarvis-wake-word.md) | Speech model installation and recognition checks |
| [Telegram](docs/telegram.md) | Bot creation and setup |
| [MQTT](docs/mqtt.md) | Broker configuration, topics, and command payloads |
| [Dashboard](dashboard/README.md) | Local setup, deployment, access control, and MQTT ACLs |
| [Windows companion](docs/windows-media-daemon.md) | Installation, LAN pairing, actions, and phrase sync |
| [LAN OTA](docs/ota.md) | App-firmware updates and USB recovery |
| [Grafana](docs/grafana.md) | Optional cloud logging |

## Contributing

Issues and pull requests are welcome. Build/test instructions are in [CONTRIBUTING.md](CONTRIBUTING.md). For development and acceptance testing, see the [hardware validation checklist](docs/hardware-validation.md), [HTTPS contract and non-actioning test fixture](docs/media-control-https.md), and [speech model provenance](models/README.md).

## License

[MIT](LICENSE). If this project helps you, consider [starring the repository](https://github.com/Jonathan0823/esp32-pc-remote). ⭐
