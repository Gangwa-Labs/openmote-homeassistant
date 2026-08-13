# OpenMote — Home Assistant / ESPHome

ESPHome firmware that turns the **OpenMote Gen 3.3** into a native Home Assistant
device. Every button, LED, the IR blaster, the speaker, the mic and the IMU
become HA entities — no custom integration, no cloud.

| File | Purpose |
|------|---------|
| `esphome/openmote-dist.yaml` | **The build your board ships with.** Fully self-contained — no `secrets.yaml`, no credentials compiled in. |
| `esphome/openmote.yaml` | Bench build. Same hardware, but your WiFi is compiled in from `secrets.yaml`. For your own unit, not one you hand to someone. |
| `esphome/openmote-minimal.yaml` | Stage-1 bring-up. Useful for diagnosing a board that won't come up. |
| `esphome/lovelace-card.yaml` | Optional HA dashboard card that lays the entities out in a sane order. |
| `esphome/secrets.yaml.example` | Template for the **bench** build only. |
| `docs/PINOUT.md` | Every GPIO, plus the gotchas. |

---

## Setup — board already flashed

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

> **No API encryption key on shipped units** — that's deliberate, so adoption is
> a single click. The `api_encryption_key` in `secrets.yaml.example` is for the
> bench build only. The tradeoff: anyone already on your LAN can operate this
> board, mic and speaker included. Fine for a beta on a home network; turn
> encryption on in `api:` if that bothers you.

### What you get

12 button `binary_sensor` entities, 4 LED `light` entities, an **Amplifier
Enable** switch, a **Haptic Pulse** button (see below), and accel X/Y/Z + pitch
+ roll from the IMU under Diagnostic. The speaker and mic are configured and
available — enough to run the board as a voice satellite if you add a
`voice_assistant:` block.

Not exposed: **battery level** (GPIO14 is on ADC2, which the WiFi radio owns —
no firmware workaround; moving to ADC1 in Gen 3.4) and **yaw/compass heading**
(the MMC5603NJ magnetometer is cut from the design, and a 6-axis IMU can't get
drift-free yaw without a magnetic reference).

---

## ⚠️ The haptic motor is disabled

**On purpose, in firmware.** `haptic_pulse` is a no-op — it only parks the motor
pin off, so the motor never fires. The **Haptic Pulse** button still appears in
Home Assistant; it just does nothing. It's kept rather than deleted so the entity
doesn't vanish when the motor comes back on Gen 3.4.

### Why: it buzzes while you flash over USB

The motor gate is GPIO39, which is also **MTCK**. The ESP32-S3 force-pulls MTCK
high in download mode regardless of eFuse settings. Against the 10 kΩ gate
pulldown (R20), that leaves ~0.6 V on the SI2302 gate — past its ~0.45 V
threshold — so **the motor buzzes for the entire wired flash.**

No firmware is running at that point. This is silicon, not code, and nothing you
flash can prevent it. **Gen 3.4 drops R20 to 1 kΩ, which fixes it.** Rather than
ship a board that buzzes with no explanation, we switched the pulse off.

If the buzz continues after a flash finishes, tap **Reset**.

To re-enable it, restore the script body in `openmote-dist.yaml`:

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

Needed for a first flash, or to recover a board.

1. **Install → Manual download**, pick **Factory format**, save the
   `.factory.bin`.
2. Open <https://web.esphome.io> in Chrome or Edge.
3. Plug in over USB-C, **Connect**, pick the port, **Install** the
   `.factory.bin`.

**A serial flash erases stored WiFi credentials** (OTA doesn't), so you'll go
through the `OpenMote Setup` hotspot again afterwards. Expect the rumble buzz
described above for the duration.

`improv_serial` is also enabled, so a browser that supports it can provision
WiFi over the USB cable instead of the hotspot.

> The board logs over **native USB (USB-Serial/JTAG)**, not UART0 — GPIO43/44
> are wired to D-Pad Up/Down, so a UART0 console would take garbage every time
> you press Up.

### Download mode

If flashing won't connect:

1. **Hold** the Power button (GPIO0, the boot strap).
2. **Tap** Reset while still holding Power.
3. **Release** Power, then retry.

Same trick recovers a board that won't boot.

---

## Bench build

`openmote.yaml` is the same hardware with your WiFi compiled in — right for a
unit on your desk, wrong for one you hand to someone else.

```bash
cp esphome/secrets.yaml.example esphome/secrets.yaml
openssl rand -base64 32   # api_encryption_key
openssl rand -hex 16      # ota_password
```

`secrets.yaml` is git-ignored. Keep it that way — the compiled firmware embeds
whatever you put in it.

---

## Dashboard card

Home Assistant's auto-generated device page sorts entities into Controls, then
Sensors, then Diagnostic, and ignores your YAML order — so the LEDs always land
above the buttons. `esphome/lovelace-card.yaml` is a manual card that puts them
in a sensible order. Setup instructions are in the file's header.

---

## Troubleshooting

**Boot-loops as WiFi starts.** Check power before suspecting PSRAM. Running from
USB with the battery disconnected browns out on the WiFi TX current spike, and
it looks identical to a PSRAM misconfiguration. (PSRAM must be `octal` — `quad`
or omitted gives a real boot loop.)

**No hotspot appears.** Give it the full 20 seconds. If the board already has
credentials stored, it won't fall back — hold Power + tap Reset, flash over USB
to clear them, or just move it out of range of the known network.

**Never shows up in HA.** Confirm it joined your WiFi via your router's client
list, then add it by IP rather than `openmote.local`. mDNS frequently doesn't
cross into containerised HA installs.

**I²C finds nothing.** Expect `Found i2c device at address 0x6A` at boot — the
IMU, and the only device on the bus now the magnetometer is cut. If it's absent,
check SDA/SCL order against the silkscreen.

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

MIT licensed.
