# Pinout

Every GPIO (the chip's general-purpose pins) on the OpenMote board, and what is wired to it.

**Module:** ESP32-S3-WROOM-1, 16 MB flash storage, 8 MB octal PSRAM (extra memory). PSRAM must be set to `octal` in any firmware you build. The USB-C port connects straight to the chip's own USB.

The ESP32-S3's GPIO numbers skip 22 to 25, and GPIO 26 to 37 belong to the module's flash and PSRAM, so the table lists all the rest. The ADC column marks pins that can read analog voltages.

## By GPIO

| GPIO | Function | Active | ADC | Notes |
|---:|---|---|---|---|
| 0 | Button Power | low | | Boot pin, see [Boot pins and download mode](#boot-pins-and-download-mode) |
| 1 | IR receiver output, 38 kHz | low | ADC1 | |
| 2 | D-pad Right | low | ADC1 | |
| 3 | LED 4 | high | ADC1 | Boot pin. Also on breakout pad J4 |
| 4 | Button Plus | low | ADC1 | |
| 5 | Speaker amplifier, I2S word select (LRCLK) | | ADC1 | |
| 6 | Speaker amplifier, I2S bit clock (BCLK) | | ADC1 | |
| 7 | Speaker amplifier, I2S data (DIN) | | ADC1 | |
| 8 | Button 2 | low | ADC1 | |
| 9 | LED 2 | high | ADC1 | Also on breakout pad J2 |
| 10 | LED 1 | high | ADC1 | Also on breakout pad J1 |
| 11 | PDM microphone data | | ADC2 | See [Audio](#audio) |
| 12 | PDM microphone clock | | ADC2 | See [Audio](#audio) |
| 13 | Button Minus | low | ADC2 | |
| 14 | Battery voltage tap | analog | ADC2 | |
| 15 | I2C clock (SCL) | | ADC2 | 10k pull-up on the board. Shared with the motion sensor and the Qwiic port |
| 16 | I2C data (SDA) | | ADC2 | 10k pull-up on the board. Shared with the motion sensor and the Qwiic port |
| 17 | Button Home | low | ADC2 | |
| 18 | Button 1 | low | ADC2 | |
| 19 | USB D- | | | Keep for USB |
| 20 | USB D+ | | | Keep for USB |
| 21 | Speaker amplifier on/off | high = on | | Through a 680k resistor, see [Audio](#audio) |
| 38 | Button A | low | | |
| 39 | Vibration motor | high = on | | Drives the motor transistor, see [Vibration motor](#vibration-motor) |
| 40 | D-pad Left | low | | |
| 41 | IR LED, 940 nm | carrier only | | AC-coupled, see [Infrared](#infrared) |
| 42 | Button B (the trigger) | low | | |
| 43 | D-pad Up | low | | Default UART0 TX pin |
| 44 | D-pad Down | low | | Default UART0 RX pin |
| 45 | Expansion pad J12 | | | Boot pin: nothing may pull it at reset |
| 46 | LED 3 | high | | Boot pin. Also on breakout pad J3 |
| 47 | Motion sensor interrupt 2 | | | Spare for your own firmware: the ESPHome config reads the sensor once a second instead |
| 48 | Motion sensor interrupt 1 | | | Spare for your own firmware, like GPIO47 |

All 12 buttons switch straight to ground, so every button pin uses the chip's internal pull-up (a built-in resistor that holds the pin HIGH until the button is pressed) and reads LOW when pressed. The button names here are the entity names in Home Assistant.

## By function

### Buttons

| Button | GPIO | | Button | GPIO |
|---|---:|---|---|---:|
| D-pad Up | 43 | | Button A | 38 |
| D-pad Down | 44 | | Button B (the trigger) | 42 |
| D-pad Left | 40 | | Button 1 | 18 |
| D-pad Right | 2 | | Button 2 | 8 |
| Button Plus | 4 | | Button Home | 17 |
| Button Minus | 13 | | Button Power | 0 |

A, 1, 2 and the D-pad are membrane pads: the shell's rubber buttons press on contacts printed on the board. B, Plus, Minus, Home and Power are tact switches, small click switches soldered to the board. In the ESPHome firmware a press counts after 20 ms of contact on every button; a release counts after 25 ms on the membrane pads and 20 ms on the tact switches.

### LEDs

| LED | GPIO | Breakout pad |
|---|---:|---|
| 1 | 10 | J1 |
| 2 | 9 | J2 |
| 3 | 46 | J3 |
| 4 | 3 | J4 |

Active high (HIGH turns the LED on), each through a 1k resistor. The breakout pads share these pins, so each pad doubles as its LED's pin.

### I2C and the Qwiic port

| Signal | GPIO |
|---|---:|
| SDA | 16 |
| SCL | 15 |

I2C is the two-wire connection the board's sensor chips talk over. The motion sensor (6-axis, accelerometer and gyro, ESPHome `lsm6ds` driver) is the only device on it, at address `0x6A`.

The Qwiic / STEMMA QT connector (J15), the small 4-pin plug used by SparkFun and Adafruit boards, is on the same connection. Pin order is the standard one: 1 GND, 2 3.3 V, 3 SDA, 4 SCL.

### Audio

The speaker runs from a MAX98357A class-D amplifier on I2S, the chip's digital audio connection: word select GPIO5, bit clock GPIO6, data GPIO7.

GPIO21 turns the amplifier on and off. It reaches the amplifier's SD_MODE pin through a 680k resistor, and the amplifier's own pull-down sets the level, so HIGH means on and LOW means off. The solder jumper JP1 sets the amplifier's gain. Turn the amplifier on only while sound is playing: left on in silence, it hisses.

The PDM (digital) microphone is on GPIO11 (data) and GPIO12 (clock), set to the left channel by a strap on the board. The ESPHome config leaves it off; [security.md](security.md#the-microphone) shows how to turn it on.

### Infrared

| Signal | GPIO | Notes |
|---|---:|---|
| Receive | 1 | 38 kHz receiver, output active low |
| Transmit | 41 | 940 nm IR LED through a transistor |

The IR LED is driven through a capacitor (AC-coupled), which passes only a pulsing signal, the carrier, so drive it with a carrier at a duty (on-time) between 30 and 50 percent. The Arduino library and the ESPHome package use 33 percent.

### Vibration motor

GPIO39 drives the motor through a small transistor, with a pull-down on its gate. The motor runs from the 3.3 V regulator. The ESPHome firmware runs it with 220 Hz PWM (fast on-off pulses) up to 55 percent, the most the board takes: above that, the motor can pull the supply low enough to restart the board.

GPIO39 is also a JTAG (debugging) pin that the chip pulls up while it is in download mode, which can make the motor buzz while firmware is being installed over USB. That happens before any firmware runs. If it carries on after the install, tap Sync.

## Boot pins and download mode

GPIO0, GPIO3, GPIO45 and GPIO46 are strapping pins: the chip reads them at reset. Driving them while the firmware runs is fine. GPIO0 is the Power button, and holding it during a reset puts the chip in download mode for installing firmware over USB.

To force download mode:

1. Hold **Power**, at the top end of the remote's face.
2. Tap **Sync**, the reset button. It is under the battery cover on the back, bottom right.
3. Release **Power**, then start the install.

## Serial logs

On OpenMote, GPIO43 and GPIO44, the ESP32-S3's default serial port pins (UART0), are D-pad Up and Down, so logs go over the USB-C port's built-in USB serial (USB Serial/JTAG). In ESPHome that is `logger: hardware_uart: USB_SERIAL_JTAG`.
