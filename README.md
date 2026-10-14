# OpenMote for ESPHome

ESPHome firmware for OpenMote, an ESP32-S3 board with WiFi and Bluetooth that drops into a Wiimote shell, original or third-party. The board has 12 buttons, 4 LEDs, a vibration motor, a 6-axis motion sensor, a speaker, a microphone, an infrared emitter and receiver, USB-C and a rechargeable battery. ESPHome turns a plain text config into firmware, and Home Assistant has ESPHome support built in, so the remote needs no custom integration, no HACS (the Home Assistant Community Store) and no cloud.

![OpenMote assembled in a shell, above the bare board's front and back](docs/images/hero.jpg)

## Get started

Flashing it is one step: plug the remote into a computer, open `esphome/openmote.factory.yaml` in ESPHome, and install. If units ship with this config already installed, that step is already done.

1. Charge it over USB-C.
2. Give it your WiFi. Set it during the ESPHome install, or on your phone join the remote's setup hotspot, a WiFi network named openmote- plus six characters unique to your remote with no password, and on the setup page that opens (or at `http://192.168.4.1`) pick the WiFi network your Home Assistant is on and type its password.
3. Within a few minutes Home Assistant finds it. In Home Assistant, go to Settings > Devices & services, find OpenMote under Discovered, click Add, then Submit. Home Assistant 2025.8 or newer sets up the encryption as it adds the remote, so there is no key to type.

You can also send the WiFi details from a Home Assistant with Bluetooth, where the remote shows up as Improv via BLE, or over the USB-C cable at [web.esphome.io](https://web.esphome.io) in Chrome or Edge.

![An OpenMote board seated in a shell, beside the shell's other half](docs/images/board-in-shell.jpg)

## What you get in Home Assistant

The remote shows up as one device with 43 entities, Home Assistant's name for each control and reading, and anything your Home Assistant controls can go on its buttons. Button A's entity id, the name automations use for it, looks like `event.openmote_1a2b3c_button_a`: the six characters in the middle are your remote's own, the same ones in its name, so two remotes never clash. Copy your ids from the device page; every id and timing is in [docs/entities.md](docs/entities.md).

| Name | What it is | What it does |
|---|---|---|
| Button A, Button B, Button 1, Button 2, Button Plus, Button Minus, Button Home, Button Power, D-pad Up, D-pad Down, D-pad Left, D-pad Right | One event entity per button, for triggering automations | Sends `press_start` (press), `press_end` (release), `long_press_start` (long-press start, at 0.8 seconds) and `long_press_end` (long-press end) |
| The same 12 names followed by "held", for example Button A held | One on/off sensor per button | On while held, for hold-to-repeat or a shift key |
| LED 1, LED 2, LED 3, LED 4 | Light | On and off from Home Assistant, free for your own signals |
| Vibrate | Button | One 150 ms pulse |
| Vibration strength | Slider, 30 to 55 %, under Configuration | How hard every pulse runs, kept across restarts |
| Vibrate on press | Switch, under Configuration | When on, a 60 ms tap on every button press, made by the remote itself |
| Acceleration X, Acceleration Y, Acceleration Z, Pitch, Roll | Sensors, under Diagnostic, off by default | Raw tilt readings, at most once a second |
| Status, WiFi signal | Sensors, under Diagnostic | Whether Home Assistant is connected, and signal strength every 60 seconds |
| WiFi signal percent, Uptime, ESPHome version, Restart, Safe mode | Sensors and buttons, under Diagnostic, off by default | The signal as a percentage, time since start, the ESPHome version, a restart, and a restart into safe mode for recovery |

A tap sends `press_start` and then `press_end`; a hold sends `press_start`, `long_press_start` and, on release, `long_press_end`. So put tap jobs on `press_end` and hold jobs on `long_press_start`. Taps land the instant you let go, with no wait for a possible second press; double press is yours to add, one button at a time, and the comment above `binary_sensor:` in `esphome/openmote.yaml` shows how.

[examples/automations/](examples/automations/) has four automations to paste into Home Assistant (new automation, three-dot menu, Edit in YAML): A toggles a light, hold the D-pad to dim, hold B as a shift key, and hold Home for a scene. Each one is written so the remote reconnecting never counts as a press.

## Optional packages

Two packages, ready-made blocks of config you switch on yourself, cover the speaker and infrared. The speaker package adds a media player, so Home Assistant can play sounds and announcements on the remote. The infrared package lets Home Assistant's own infrared support send and receive signals like a TV remote's (2026.4 or newer to send, 2026.6 or newer to receive). To add one, take control in ESPHome Device Builder (the ESPHome app for Home Assistant), uncomment `packages:` and that package's line in `openmote.yaml` by deleting the `#` in front of each, and install.

## Changing the firmware

ESPHome Device Builder, the ESPHome app for Home Assistant, lists the remote under **Discovered** with a button labelled **Take Control**. Click it and Device Builder copies `esphome/openmote.yaml` from this repo into itself. That copy is now your config: edit it there, click **Install**, pick the wireless option, and the remote restarts on the new firmware with its WiFi intact. Updates are yours to run: nothing on the remote changes until you install. Device Builder needs ESPHome 2026.6.0 or newer; this release was built with 2026.9.1. `esphome/openmote.factory.yaml`, the file Get started installs over USB, is the same config plus WiFi setup over Bluetooth and USB. Which chip pin each part is wired to is in [docs/pinout.md](docs/pinout.md).

To reinstall over USB-C, choose Install and a USB option, or choose Manual download in the factory format and install that file at [web.esphome.io](https://web.esphome.io). If the computer cannot connect, hold **Power**, tap **Sync** (the reset button under the battery cover), release **Power**, and try again.

**Security.** Add the remote to Home Assistant right after setting up its WiFi, because that is when Home Assistant sets its encryption key. This config uses the same wireless update password on every remote, `CHANGE-ME-OTA`, so set your own once you take control. The microphone is on the board, and this config leaves it off. [docs/security.md](docs/security.md) shows how to turn it on, and how to change the password, use a fixed key or turn encryption off.

## Troubleshooting

- **It restarts over and over as WiFi starts.** Connect the battery and charge it. If you edited the config, keep `psram:` (the board's extra memory) set to `octal`.
- **It never shows up.** Home Assistant finds the remote by itself when both are on the same network (not a guest network), and a Home Assistant in Docker also needs host networking for that. If the remote is on that network, find its IP address in your router's device list and add it under Settings > Devices & services > Add integration > ESPHome.
- **It shows unavailable.** Its Status entity reads Disconnected, usually because the battery is flat or the remote is out of WiFi range: charge it or bring it closer. After 90 seconds away it opens its setup hotspot, which closes once it reconnects.
- **Home Assistant asks for an encryption key.** The remote already has one, from another Home Assistant or something else on your network. Copy it with Show encryption key on the remote's device page in that Home Assistant (2025.12 or newer), or erase the remote over USB and set it up again.
- **It restarts every 15 minutes.** Normal ESPHome behavior until Home Assistant connects. Add it to Home Assistant and the restarts stop.
- **Logs.** Plug it into a computer over USB-C and open the logs in Device Builder or at [web.esphome.io](https://web.esphome.io). To see the startup scan that finds the motion sensor (at address `0x6A`), take control and set `level: DEBUG` under `logger:`.

## Get one, get help

Hat & Hammer is the two of us, Samson Taxon and Ezra Bird, and we make OpenMote and sell it. We're funding the first production run on [Crowd Supply](https://www.crowdsupply.com/hat-and-hammer/openmote) until October 29, and you can back the bare board or the fully assembled remote there. Ask questions on our Discord at [openmote.io/discord](https://openmote.io/discord), and report bugs through the [issue form](https://github.com/openmote/openmote-homeassistant/issues/new/choose).

## License

The ESPHome config and our [Arduino library](https://github.com/openmote/OpenMote) are public now under MIT. The config may change before units ship, and the board design files will be published by then. The MIT license in [LICENSE](LICENSE) lets anyone use, change and share everything in this repo; the OpenMote name stays with Hat & Hammer. Firmware built from this config also contains ESPHome, which has its own licenses (MIT and GPLv3).
