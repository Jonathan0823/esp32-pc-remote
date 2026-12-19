# Troubleshooting

| Problem | Check first |
| --- | --- |
| PC does not wake | Test another WoL tool; check BIOS/OS/NIC settings, ErP power-saving settings, `PC_MAC`, and `WOL_BCAST` |
| “Jarvis” does not trigger listening | Check the Serial startup message, microphone wiring/channel selection, power, and background noise |
| ESP32 keeps rebooting | Check Serial or Telegram `/ping` for reset reason; `brownout` suggests weak power, `task_wdt` indicates a watchdog reset |
| PC appears offline but is running | Check its reserved IP, firewall, and whether `PC_TCP_PORT` accepts connections |
| Telegram does not reply | Check `BOT_TOKEN`, WiFi/internet connectivity, and allow a few seconds for polling after boot |
| MQTT/dashboard does not connect | Check broker credentials, TLS port (usually `8883` for firmware), dashboard secure WebSocket URL, matching base topic, and topic permissions |
| Windows media/action request fails | Check listener address, private-LAN firewall, CA, token, and clock; use the [pairing troubleshooting guidance](windows-media-daemon.md#pair-an-esp32-over-the-lan) rather than bypassing TLS |
