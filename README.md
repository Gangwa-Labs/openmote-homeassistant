# OpenMote — Home Assistant / ESPHome

ESPHome firmware that turns the **OpenMote Gen 3.3** into a native Home Assistant
device. Every button, LED, the IR blaster, the speaker, the mic and the IMU
become HA entities — no custom integration, no cloud.

| File | Purpose |
|------|---------|
| `esphome/openmote-dist.yaml` | The firmware your board ships with. Fully self-contained — no `secrets.yaml`, no credentials compiled in. |
| `docs/PINOUT.md` | Every GPIO on the board, plus the hardware gotchas. |

---

## Setup

Your board ships flashed. You don't need this repo to get going.

1. **Power it on.** With no WiFi credentials stored, it brings up its own
   hotspot after about 20 seconds: **`OpenMote Setup`**.
2. **Join it.** Password: **`betatest`**
3. **A captive portal opens.** Pick your WiFi and enter its password. The board
   reboots and joins your network.
4. **Home Assistant finds it.** It should appear on its own under
   **Settings → Devices & Services** as a discovered ESPHome node. Click
   Confirm — there's nothing to type. If discovery doesn't fire (mDNS is often
   blocked when HA runs in Docker), **Add Integration → ESPHome** and enter
   `openmote.local` or its IP.

That's the whole thing. `betatest` is the only credential you need.

### What you get

12 button `binary_sensor` entities, 4 LED `light` entities, an **Amplifier
Enable** switch, a **Haptic Pulse** button (see below), and accel X/Y/Z + pitch
+ roll from the IMU under Diagnostic. The speaker and mic are configured and
available — enough to run the board as a voice satellite if you add a
`voice_assistant:` block.

Not exposed: **battery level** (its pin is on ADC2, which the WiFi radio owns —
moving to ADC1 next revision) and **yaw/compass heading** (the magnetometer is
cut from the design, and a 6-axis IMU can't get drift-free yaw without a
magnetic reference).

---

## A note on encryption

We shipped these with **API encryption turned off** on purpose. It means Home
Assistant just discovers the board and adoption is a single Confirm click — no
key to copy, nothing to paste, no chance of a typo standing between you and a
working remote. For getting a beta unit onto your network in under a minute,
it's the difference between fun and a chore.

The tradeoff is that anyone already on your LAN can operate this board — mic and
speaker included. On a home network we think that's a fine trade for a beta, but
it's your network, so **please turn it back on if you'd rather**. Add a key to
`api:` in `openmote-dist.yaml` and reflash:

```yaml
api:
  encryption:
    key: "your-44-character-base64-key"
```

Generate one with `openssl rand -base64 32`. Home Assistant will ask for it the
next time you adopt the device.

---

## The haptic motor is disabled

**On purpose, in firmware.** The **Haptic Pulse** button still appears in Home
Assistant, it just doesn't do anything.

There's a known issue with the motor on this hardware revision that's already
fixed on the next one. We'd rather ship it switched off than have you chasing a
fault that isn't yours.

**One thing you will notice:** the motor buzzes while you're flashing the board
over USB, and there's nothing the firmware can do about it — it happens before
any code is running. It's harmless and we know about it. If the buzz carries on
after a flash finishes, tap **Sync** — the reset button, under the battery cover
on the back, bottom right.

To turn the motor back on, restore the script body in `openmote-dist.yaml`:

```yaml
- id: haptic_pulse
  mode: restart
  then:
    - output.set_level: {id: rumble_out, level: 80%}
    - delay: 150ms
    - output.turn_off: rumble_out
```

---

## Reflashing

### Over the air — the easy path

You can update your own board on your own network, without us involved.

1. Install the **ESPHome Device Builder** add-on in Home Assistant.
2. Create a device named **`openmote`** (the name must match).
3. Paste in `openmote-dist.yaml`.
4. **Install → Wirelessly.** OTA password: **`betatest`**

**Your WiFi survives this.** `openmote-dist.yaml` carries no SSID or password on
purpose — ESPHome only keeps user-entered credentials when none are compiled in.
Add an SSID to that file and your network silently reverts on the next flash.

### Over USB

Needed to recover a board, or if you'd rather start clean.

1. **Install → Manual download**, pick **Factory format**, save the
   `.factory.bin`.
2. Open <https://web.esphome.io> in Chrome or Edge.
3. Plug in over USB-C, **Connect**, pick the port, **Install** the
   `.factory.bin`.

**A serial flash erases stored WiFi credentials** (OTA doesn't), so you'll go
through the `OpenMote Setup` hotspot again afterwards.

`improv_serial` is also enabled, so a browser that supports it can provision
WiFi over the USB cable instead of the hotspot.

> The board logs over **native USB (USB-Serial/JTAG)**, not UART0 — GPIO43/44
> are wired to D-Pad Up/Down, so a UART0 console would take garbage every time
> you press Up.

### Download mode

If flashing won't connect, force the bootloader. Two buttons are involved and
they're on opposite sides of the board:

- **Power** — on the top edge of the controller, labelled `Power`.
- **Sync** — this is the reset button. **Slide off the battery cover on the
  back**; it's in the **bottom right**, labelled `Sync`.

Then:

1. **Hold** Power.
2. **Tap** Sync while still holding Power.
3. **Release** Power, then retry the flash.

Same trick recovers a board that won't boot.

---

## Troubleshooting

**Boot-loops as WiFi starts.** Check power before suspecting PSRAM. Running from
USB with the battery disconnected browns out on the WiFi TX current spike, and
it looks identical to a PSRAM misconfiguration. (PSRAM must be `octal` — `quad`
or omitted gives a real boot loop.)

**No hotspot appears.** Give it the full 20 seconds. If the board already has
credentials stored it won't fall back — flash over USB to clear them, or move it
out of range of the known network.

**Never shows up in HA.** Confirm it joined your WiFi via your router's client
list, then add it by IP rather than `openmote.local`. mDNS frequently doesn't
cross into containerised HA installs.

**I²C finds nothing.** Expect `Found i2c device at address 0x6A` at boot — the
IMU, and the only device on the bus now the magnetometer is cut.

More hardware gotchas — strapping pins, the amp's analog SD pin, the reserved
GPIOs — are in [`docs/PINOUT.md`](docs/PINOUT.md).

---

## Hardware

**Board:** ESP32-S3-WROOM-1-N16R8 — 16 MB flash, 8 MB Octal PSRAM, native
USB-CDC. Full pin map: [`docs/PINOUT.md`](docs/PINOUT.md).

Arduino, PlatformIO and ESP-IDF material lives in the
[beta kit repo](https://github.com/Gangwa-Labs/openmote-beta-kit) instead.

---

Problems, or something you'd change? Open an issue — we'd genuinely rather hear
it than not.

**Licence:** not settled yet — we're still deciding which open-source licence to
go with, so nothing here carries one for now. Ask us if you want to reuse any of
it in the meantime and we'll sort it out.
