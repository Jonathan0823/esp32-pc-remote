# Getting started

This guide takes you from parts on a desk to waking your PC by voice, then covers the optional extras.

## Wake your PC by voice

### 1. Prepare the hardware and PC

You need:

- **ESP32-S3-DevKitC-1 N16R8** (16 MB flash, 8 MB PSRAM), a USB data cable, and reliable power
- An I2S microphone compatible with the firmware's 16 kHz, 32-bit, left-channel input
- WiFi access on the PC's LAN
- A PC with Wake-on-LAN enabled in its BIOS, OS, and network adapter
- [PlatformIO Core](https://docs.platformio.org/en/latest/core/installation/index.html) on the computer used to flash the board

Connect the microphone with power disconnected:

| Microphone connection | ESP32-S3 connection |
| --- | --- |
| BCLK / SCK | GPIO5 |
| WS / LRCLK | GPIO6 |
| DATA / SD (microphone output) | GPIO4 |
| GND | GND |

Use your microphone's datasheet for its supply voltage and left-channel selection wiring; the repository does not specify an exact microphone module. Do not connect a 5 V signal to an ESP32 GPIO.

**Test Wake-on-LAN with another tool first.** Follow the [PC Wake-on-LAN setup guide](wake-on-lan.md); if the PC cannot wake from another device on the LAN, fix that before configuring the ESP32.

### 2. Download and configure

```bash
git clone https://github.com/Jonathan0823/esp32-pc-remote.git
cd esp32-pc-remote
cp config.example.h config.h
```

On Windows, use `Copy-Item config.example.h config.h` in PowerShell instead of `cp`.

Edit `config.h`:

| Setting | Value |
| --- | --- |
| `WIFI_SSID`, `WIFI_PASS` | Your home WiFi credentials |
| `PC_MAC` | MAC address of the PC's WoL-enabled network adapter |
| `WOL_BCAST` | Your LAN broadcast address, for example `192.168.1.255` for a `192.168.1.0/24` network |
| `PC_NAME` | Optional display name for the PC |
| `PC_IP`, `PC_TCP_PORT` | For status checks: a reserved PC IP and a TCP port that is actually open while the PC is running |

Leave `BOT_TOKEN`, MQTT, `PC_MEDIA_HOST`, OTA, and Grafana settings blank for this first test. Keep `WOL_PORT` at its default of `9` unless your setup needs another port. `config.h` is ignored by Git; never share it or a firmware image containing your credentials.

### 3. Build and flash over USB

Run these commands from the repository root:

```bash
pio run
pio run -t upload --upload-port /dev/ttyACM0
pio device monitor --port /dev/ttyACM0 --baud 115200
```

Replace `/dev/ttyACM0` with your board's serial port, such as `COM3` on Windows. Use `pio device list` to find it. PlatformIO downloads the pinned platform and declared libraries during the build.

The normal USB upload includes the Jarvis speech models. App-only [LAN OTA](ota.md) is available after provisioning, but does not update those models.

### 4. Try your first wake

1. Check Serial Monitor for `[voice] listening for Jarvis`.
2. With the PC in a WoL-supported sleep/off state, say **“Jarvis.”** The LED turns blue; no command is sent yet.
3. Say **“wake”** within about six seconds. A green flash means the ESP32 submitted the WoL packet.
4. Verify that the PC actually wakes. Packet submission alone does not prove the PC is online.

Each listening window accepts one command. If it times out, say “Jarvis” again. See the [Jarvis guide](jarvis-wake-word.md) for model and recognition details.

## Optional setup

Changes to `config.h` require rebuilding and uploading the firmware.

### Telegram: remote wake and status

Create a bot with [@BotFather](https://t.me/BotFather), set `BOT_TOKEN` in `config.h`, then rebuild and upload. Open your bot and send `/help`, then `/wake`; confirm the request to send the packet.

[Telegram setup guide →](telegram.md)

### MQTT and private web dashboard

Configure `MQTT_BROKER`, `MQTT_PORT`, `MQTT_USER`, `MQTT_PASS`, and `MQTT_BASE_TOPIC` in `config.h`, then rebuild and upload. The dashboard connects to the same broker using MQTT over secure WebSocket; its base topic must match the firmware's.

The dashboard provides wake confirmation, PC status, ESP32 diagnostics, events, replies, and logs. It does not control Windows media or run configured apps/scripts. Those actions are voice-triggered through the paired Windows companion. You can run the dashboard locally or deploy it to Cloudflare Pages with Cloudflare Access. Telegram and MQTT can both remain enabled.

[MQTT setup and command reference →](mqtt.md) · [Dashboard setup and deployment →](../dashboard/README.md)

### Windows companion: voice-triggered media and custom actions

The optional Windows 11 x64 tray app in [`daemon/`](../daemon/) handles media commands and locally configured application, Batch, and PowerShell actions **when invoked by voice through the ESP32**. Telegram, MQTT, and the dashboard cannot trigger these actions. Its listener starts paused and bound to localhost; LAN pairing is an explicit setup step.

Follow the guide to install a CI build or build locally, choose a reserved private LAN IP, export the public CA certificate, and copy the pairing token into `config.h`. Rebuild/upload the ESP firmware and allow only the necessary private-LAN firewall access. Never forward the companion's port to the internet or disable TLS verification.

For custom phrases: configure an action, assign its phrase, select **Save phrases**, then **Apply to ESP**, and say **“Jarvis,” then “update.”** Later phrase changes do not require reflashing. Up to 12 custom phrases are supported; see the guide for phrase rules.

[Windows installation and setup →](windows-media-daemon.md) · [LAN pairing steps →](windows-media-daemon.md#pair-an-esp32-over-the-lan)

### Grafana Cloud logging

Optionally send boot, WiFi, and watchdog events to Grafana Cloud Loki. Set `GRAFANA_LOGS_URL`, `GRAFANA_LOGS_USER`, and `GRAFANA_LOGS_TOKEN` in `config.h`; leave them blank to disable logging.

[Grafana setup guide →](grafana.md)
