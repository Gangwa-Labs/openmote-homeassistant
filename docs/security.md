# Security

What protects your OpenMote, in plain terms, and how to change it.

## Encryption between the remote and Home Assistant

This config is ready for encryption, and each remote gets its own key the first time you add it to Home Assistant: Home Assistant makes a random key, stores it, and gives it to the remote. You never see or type the key. From then on the connection between the two is encrypted, and other devices on your network cannot read or control the remote through it. They can still install new firmware with the update password, so [changing that password](#the-update-password) is part of securing the remote.

This needs Home Assistant 2025.8 or newer. We recommend 2026.8 or newer, which also encrypts the handover of the key itself. Versions 2025.8 to 2026.7 hand the key over unencrypted, once, on your local network. The 2026.8 handover protects the key from someone listening in on your network, though not from someone actively interfering with it. ESPHome has announced that the unencrypted handover used by Home Assistant 2025.8 to 2026.7 goes away in ESPHome 2027.2, so if you rebuild the firmware yourself with a much newer ESPHome, check ESPHome's release notes.

Until it has a key, the remote is not encrypted: anything on your network can read and control it, and the first Home Assistant (or other program) to send it a key sets that key, however long that takes. Just connecting does not set one. Whoever sets the key can also install firmware on the remote without the update password. So add it to your Home Assistant right after you set up its WiFi. If you delete the remote from Home Assistant, Home Assistant wipes the key it set, and the remote is back in this state until it is added again.

ESPHome can close this setup window automatically after a set time (its `provisioning:` option). This config leaves the window open until a key is set, because once it closes, the remote takes setup again only after a restart, which on OpenMote means opening the battery cover. You can add the option after Take Control.

### Using your own fixed key instead

The safest fixed key is the one Home Assistant already set. Open the remote's device page in Home Assistant, choose Show encryption key from its menu (Home Assistant 2025.12 or newer), and put that key in your config after Take Control:

```yaml
api:
  encryption:
    key: "your-44-character-base64-key"
```

If Device Builder already wrote a `key:` line under `encryption:` for you, it is that same key; leave it. Install the update. Home Assistant keeps working without asking for anything.

For a remote Home Assistant has already added, use that key rather than a fresh one: ESPHome's documentation on wireless updates (OTA) says a fresh key locks Home Assistant out.

### Turning encryption off

Delete the `encryption:` line, and the `key:` line under it if there is one, then install the update. Home Assistant shows the remote with a Reconfigure button under Settings > Devices & services and asks you to confirm that it no longer uses encryption. From then on anyone on your network can read and control the remote, the same as any ESPHome device without encryption.

### Moving to a new Home Assistant

Home Assistant keeps the remote's key in its own storage, so a normal Home Assistant backup covers it, and Show encryption key on the device page (Home Assistant 2025.12 or newer) lets you save a copy. If you move to a new Home Assistant, delete the remote from the old one first: that wipes the key on the remote, and the new Home Assistant can add it like a new remote. If the old Home Assistant is gone and you have neither a backup nor a saved copy of the key, take control, put a new fixed key in your config (a fresh key is fine here, since no Home Assistant holds the old one), install it wirelessly with the update password, then give Home Assistant that key when it asks.

## The update password

Every OpenMote uses the same wireless update password, `CHANGE-ME-OTA`, and it is published here, so it guards against accidents, not against someone on your network who has read this page.

Once Home Assistant has given the remote its key, ESPHome also accepts updates that prove they have that key. The password then only guards updates sent without encryption. Those still work: anyone on your network who knows the password can install new firmware on the remote, and new firmware can do anything the hardware can. That is why you should change it.

To change the password, you have to update the remote once while it still knows the old one. This is ESPHome's documented way. After Take Control, add one line to the `on_boot:` block that is already in your config, and leave `password: "CHANGE-ME-OTA"` as it is:

```yaml
  on_boot:
    priority: 600
    then:
      - output.turn_off: haptic_out
      - lambda: id(ota_esphome).set_auth_password("your-new-password");
```

Install that. Then remove the `lambda` line, put your new password in `password:`, and install again.

With ESPHome 2026.9 or newer you can go further and require encrypted updates, which removes the password entirely. That setting (`encryption:` under `ota:`) needs the key written into your config; ESPHome rejects it with the key Home Assistant hands over during setup. So first put the key Home Assistant set into your config, as in [Using your own fixed key instead](#using-your-own-fixed-key-instead), then follow "Enabling Encryption on an Existing Device" on ESPHome's OTA page, in the order it gives.

## The setup hotspot

When the remote has no WiFi saved, or has been unable to reach your network for 90 seconds, it starts a hotspot with no password, named after itself (`openmote-` plus its six characters). Joining it opens a setup page where you pick your WiFi.

While the hotspot is up, anyone within WiFi range can join it. From there they can use the setup page, which can install firmware, and on a remote Home Assistant has not added yet, set its encryption key. With no WiFi saved the hotspot stays up until WiFi is set. It shuts down as soon as the remote reconnects to your network.

## Setup over Bluetooth and USB

Firmware built from `openmote.factory.yaml` can also take your WiFi details over Bluetooth (Home Assistant shows it as Improv via BLE) or over the USB-C cable. Bluetooth setup is offered when the remote starts with no WiFi saved and after it has been without WiFi for 90 seconds. It needs no button press, so like the hotspot it is open to anyone nearby during that time, and it switches off once WiFi connects. Both come from the factory config: after Take Control, your config sets up over the hotspot alone, with Bluetooth off.

## The microphone

The microphone is on the board, and this config leaves it off. Any firmware installed on the remote can use it, which is why the ways firmware gets installed are what this page protects: the USB-C port, the setup hotspot while it is up, and wireless updates.

To turn it on:

1. Set a fixed encryption key first, as in [Using your own fixed key instead](#using-your-own-fixed-key-instead), and install it.
2. After Take Control, add this to your config. It uses the microphone pins from [pinout.md](pinout.md): clock on GPIO12, data on GPIO11.

   ```yaml
   i2s_audio:
     - id: i2s_in
       # PDM microphone clock, GPIO12. A PDM microphone uses only this line.
       i2s_lrclk_pin: GPIO12

   microphone:
     - platform: i2s_audio
       id: mic_in
       i2s_audio_id: i2s_in
       adc_type: external
       pdm: true
       # PDM microphone data, GPIO11.
       i2s_din_pin: GPIO11
       # The board straps the microphone to the left channel.
       channel: left
   ```

3. Install. The microphone is then `mic_in`, for any ESPHome component that takes a microphone. If you also use the speaker package, keep both: it has its own `i2s_audio` entry (`i2s_out`), and ESPHome combines the two.
