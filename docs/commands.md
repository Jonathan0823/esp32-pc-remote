# Commands and LED feedback

Say **“Jarvis” first**, then one command:

| Voice command | Result |
| --- | --- |
| `wake` | Submit a local Wake-on-LAN packet; no Windows companion needed |
| `play` or `pause` | Toggle playback through the Windows companion; both currently send the same play/pause key |
| `next` / `back` | Send next-track / previous-track media keys |
| `mute` / `unmute` | Mute / unmute the Windows default audio endpoint |
| `update` | Fetch and activate published custom phrases from the paired Windows companion |
| Your configured phrase | Request the associated enabled Windows action |

Telegram commands, when configured:

| Command | Result |
| --- | --- |
| `/help` or `/start` | Show the menu |
| `/ping` | Show ESP32 diagnostics |
| `/status` | Show ESP32 health and PC status |
| `/wake` | Request wake confirmation |
| `/wake force` | Send a WoL packet immediately |
| `/reboot` | Reboot the ESP32 |

**LED feedback:** blue means listening. Green (voice), cyan (MQTT), or purple (Telegram) means a WoL packet was submitted. For media/custom actions, yellow means queued/accepted; white means Windows reported issuing the action, not that playback or the desired result occurred. Red means failure, rejection, or an unconfirmed outcome; it does not prove a Windows action did not occur.
