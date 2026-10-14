# Entities

Everything OpenMote shows in Home Assistant, as built by `esphome/openmote.yaml`.

Each OpenMote adds six characters to its name: the last six of its MAC address, the hardware address unique to every board. So the device is called `OpenMote 1a2b3c`, its entity ids start with `openmote_1a2b3c_`, and two or more remotes in one home never clash. Your six characters are on the remote's device page in Home Assistant, and the tables on this page write them as `<id>`.

If the remote already had an area (the room you assign it to) when an entity was first created, Home Assistant puts the area name first, for example `event.living_room_openmote_1a2b3c_button_a`. A normal first setup has no area yet, so the ids on this page hold; entities added later, such as an optional package's, can get the prefix. Copy the ids from your remote's device page.

Home Assistant sets an entity id the first time it sees the entity and keeps it. Renaming the device afterwards leaves its entity ids as they are, unless you also use Recreate entity IDs on the device page.

"Off by default" means the entity is there but disabled, ready to switch on. To do that, open the device page, click +10 disabled entities at the bottom of the Diagnostic card, open the one you want, and switch on Enabled in its settings. Home Assistant adds it after a short delay and tells you how long.

## Buttons

Each of the 12 buttons has two entities.

**Event entities** send an event every time a button is used. Trigger your automations on these. All 12 have Home Assistant's `button` device class, the label that marks them as buttons, and all 12 send the same four event types.

| Entity id | Name |
|---|---|
| `event.openmote_<id>_button_a` | Button A |
| `event.openmote_<id>_button_b` | Button B |
| `event.openmote_<id>_button_1` | Button 1 |
| `event.openmote_<id>_button_2` | Button 2 |
| `event.openmote_<id>_button_plus` | Button Plus |
| `event.openmote_<id>_button_minus` | Button Minus |
| `event.openmote_<id>_button_home` | Button Home |
| `event.openmote_<id>_button_power` | Button Power |
| `event.openmote_<id>_d_pad_up` | D-pad Up |
| `event.openmote_<id>_d_pad_down` | D-pad Down |
| `event.openmote_<id>_d_pad_left` | D-pad Left |
| `event.openmote_<id>_d_pad_right` | D-pad Right |

These are Home Assistant's standard button event types, and Home Assistant 2026.8 or newer shows them with readable names (Press start, Press end, Long press start, Long press end).

- `press_start`: press. Sent on every press, 20 ms after the button goes down.
- `press_end`: release, after a press shorter than 0.8 seconds. Sent 20 to 25 ms after you let go (25 ms on the membrane pads: A, 1, 2 and the D-pad).
- `long_press_start`: long-press start. Sent once the button has been held for 0.8 seconds, about 0.82 seconds after you press, while you are still holding it.
- `long_press_end`: long-press end, the release after a `long_press_start`. Sent 20 to 25 ms after you let go.

So a short press sends `press_start` then `press_end`, and a hold sends `press_start`, `long_press_start` and `long_press_end`. Use `press_end` for a normal press on a button that also has a long-press job, and `press_start` when you want the action the instant the button goes down.

Short presses arrive the instant you let go. Double press is yours to add, one button at a time: telling a single press from a double means waiting after every release for a second press, so it only slows the buttons you add it to. The comment above `binary_sensor:` in `esphome/openmote.yaml` shows how, with Home Assistant's standard `multi_press_ongoing` and `multi_press_end`; that button's `press_end` then arrives about 0.33 seconds after you let go.

An event entity's state is the time of its last event, and the event type is in its `event_type` attribute. When the remote disconnects, its event entities go unavailable, and when it comes back their state changes again. Guard your triggers with `not_from: [unavailable]` and `not_to: [unavailable]`, as every example in `examples/automations/` does, so a reconnect is never mistaken for a press.

**Held sensors** are on/off sensors (binary sensors in Home Assistant): on while a button is down, off when it is up. Use them for hold-to-repeat, or to make one button a shift key for the others.

| Entity id | Name |
|---|---|
| `binary_sensor.openmote_<id>_button_a_held` | Button A held |
| `binary_sensor.openmote_<id>_button_b_held` | Button B held |
| `binary_sensor.openmote_<id>_button_1_held` | Button 1 held |
| `binary_sensor.openmote_<id>_button_2_held` | Button 2 held |
| `binary_sensor.openmote_<id>_button_plus_held` | Button Plus held |
| `binary_sensor.openmote_<id>_button_minus_held` | Button Minus held |
| `binary_sensor.openmote_<id>_button_home_held` | Button Home held |
| `binary_sensor.openmote_<id>_button_power_held` | Button Power held |
| `binary_sensor.openmote_<id>_d_pad_up_held` | D-pad Up held |
| `binary_sensor.openmote_<id>_d_pad_down_held` | D-pad Down held |
| `binary_sensor.openmote_<id>_d_pad_left_held` | D-pad Left held |
| `binary_sensor.openmote_<id>_d_pad_right_held` | D-pad Right held |

They read On and Off in Home Assistant. Two things to know when you use them:

- Hold-to-repeat starts on the press, so a tap gives one step: in `02-hold-d-pad-to-dim.yaml`, a tap on the D-pad changes the brightness once. For very short taps (around a tenth of a second), use the event entities, which catch every press; ESPHome groups state updates (100 ms by default), so a held sensor can skip one that short.
- The shift key lives in your automations. A button you hold as a shift key still sends its own events, so keep its own presses free of other jobs. With `03-hold-b-for-a-second-layer.yaml`, let go of the other button before B: its press counts about 25 ms after you release it, and B has to be held at that moment.

## LEDs

| Entity id | Name | Type | What it does |
|---|---|---|---|
| `light.openmote_<id>_led_1` | LED 1 | Light (on/off) | Turns LED 1 on or off |
| `light.openmote_<id>_led_2` | LED 2 | Light (on/off) | Turns LED 2 on or off |
| `light.openmote_<id>_led_3` | LED 3 | Light (on/off) | Turns LED 3 on or off |
| `light.openmote_<id>_led_4` | LED 4 | Light (on/off) | Turns LED 4 on or off |

They light only when Home Assistant tells them to, so all four are free for your own signals, and they stay dark during setup until you use them.

## Vibration

| Entity id | Name | Type | Category | What it does |
|---|---|---|---|---|
| `button.openmote_<id>_vibrate` | Vibrate | Button | | One 150 ms pulse at the current strength |
| `number.openmote_<id>_vibration_strength` | Vibration strength | Slider, 30 to 55 %, steps of 5, starts at 55 | Configuration | Motor strength for every pulse. Kept across restarts |
| `switch.openmote_<id>_vibrate_on_press` | Vibrate on press | Switch, starts off | Configuration | When on, every button press gives a 60 ms tap, made by the remote itself the moment the press counts |

The firmware keeps the motor between 30 and 55 percent, whatever you ask for: about 30 is where it starts reliably, and 55 is the most the board takes. Every pulse ends with the motor off.

There is also an action you can call from scripts and automations:

| Action | Data | What it does |
|---|---|---|
| `esphome.openmote_<id>_vibrate` | `duration_ms`: whole number of milliseconds, 50 to 500 (values outside move to the nearest end) | One pulse at the current strength |

The action is named after the remote's ESPHome name, `openmote-<id>`. Unlike the entity ids, it changes if you rename the remote after Take Control.

## Motion

Raw readings from the 6-axis motion sensor (accelerometer and gyro), for your own experiments. All five sit under Diagnostic, are off by default, and update at most once a second.

| Entity id | Name | Unit |
|---|---|---|
| `sensor.openmote_<id>_acceleration_x` | Acceleration X | g |
| `sensor.openmote_<id>_acceleration_y` | Acceleration Y | g |
| `sensor.openmote_<id>_acceleration_z` | Acceleration Z | g |
| `sensor.openmote_<id>_pitch` | Pitch | ° |
| `sensor.openmote_<id>_roll` | Roll | ° |

Pitch and roll are worked out from gravity, so they read true while the remote is held fairly still. All five follow the sensor chip's own axes, so check which way each one moves before you build on it.

## Diagnostics

All of these sit under Diagnostic on the device page.

| Entity id | Name | Default | What it does |
|---|---|---|---|
| `binary_sensor.openmote_<id>_status` | Status | On | Whether Home Assistant is connected to the remote: Connected or Disconnected. While it reads Disconnected, the other entities show unavailable |
| `sensor.openmote_<id>_wifi_signal` | WiFi signal | On | WiFi signal strength in dBm (closer to 0 is stronger), every 60 seconds |
| `sensor.openmote_<id>_wifi_signal_percent` | WiFi signal percent | Off | The same reading as a percentage |
| `sensor.openmote_<id>_uptime` | Uptime | Off | Seconds since the remote last started |
| `sensor.openmote_<id>_esphome_version` | ESPHome version | Off | The ESPHome version the firmware was built with |
| `button.openmote_<id>_restart` | Restart | Off | A button that restarts the remote |
| `button.openmote_<id>_safe_mode` | Safe mode | Off | A button that restarts into safe mode, which only connects to WiFi and accepts a firmware update, for recovery |

The device page also shows the manufacturer (`Hat & Hammer`), the model (`OpenMote`) and the firmware version (`26.10.1`, followed by the ESPHome version it was built with).

If you take control and run the ESPHome Device Builder app, Home Assistant also adds a Firmware update entity of its own.

## Optional packages

These appear when you add a package to your config after Take Control: uncomment `packages:` and that package's line near the top of `openmote.yaml` by deleting the `#` in front of each, then install. If the remote has an area by then, which is usual, Home Assistant puts the area name in front of these ids, for example `media_player.living_room_openmote_<id>_speaker`, so copy them from the device page.

| Entity id | Name | Type | Package | What it does |
|---|---|---|---|---|
| `media_player.openmote_<id>_speaker` | Speaker | Media player | `packages/speaker.yaml` | Plays sounds and text-to-speech announcements on the remote's speaker. The amplifier is on only while something plays |
| `infrared.openmote_<id>_ir_transmitter` | IR Transmitter | Infrared | `packages/infrared.yaml` | An infrared emitter that Home Assistant's infrared-controlled device integrations can send commands through |
| `infrared.openmote_<id>_ir_receiver` | IR Receiver | Infrared | `packages/infrared.yaml` | An infrared receiver. Its state is the time it last picked up a signal from a handheld remote |

Sending needs Home Assistant 2026.4 or newer, and receiving 2026.6 or newer. Both go through ESPHome's IR/RF proxy, the part of ESPHome that hands infrared signals to Home Assistant.
