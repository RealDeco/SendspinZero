# USB Audio Adapter Compatibility

| # | Device | VID:PID | Chip | UAC | Mic ch | Capture | Playback | Fix |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | One jack on cable A/C | `0666:0880` | Spacetouch SPV30xx/50xx | 1 | 2 | 1 ch, 16-bit, 44.1/48 | 16/24-bit, 44.1/48/88.2/96 | #2 |
| 2 | One jack on cable A | `001f:0b23` | Bluetrum AB17x | 1 | 2 | 1 ch, 16-bit, 44.1/48 | 16/24-bit, 44.1/48 | – |
| 3 | White dongle | `001f:0b21` | Bluetrum AB13x | 1 | 1 | 1 ch, 48 | 48 ³ | ⁴ |
| 4 | Two jacks | `1b3f:2008` | Generalplus GPD810x | 1 | 1 | 1 ch, 16-bit, 44.1/48 | 16-bit, 44.1/48 | – |
| 5 | Creative Play! 3 | `041e:324d` | Creative | 1 | 2 | 2 ch, 16/24-bit, 44.1/48 | 16/24-bit, 44.1/48/88.2/96 | ⁵ |
| 6 | Fat white dongle | `3302:20c1` | KT Micro KT02H20 | 1/2 ² | 1 | 1 ch, 16/24-bit, 44.1/48 | 16/24/32-bit, 44.1/48/88.2/96 ⁹ | ⁵ |
| 7 | AXAGON ADA-HA ¹ | `31b2:2037` | KT Micro | 1/2 ² | 1 | 1 ch, 16-bit, 48 | 16/24/32-bit, 44.1/48/88.2/96 ⁷ ⁹ | ⁵ |
| 8 | Fun Generation UA-202 | `08bb:29c2` | TI PCM2902C | 1 | 2 (1 OK) | 2 ch, 16-bit, ≤48 | 16-bit, 32/44.1/48 | #1 ⁸ |
| 9 | Cubilux HLMS-C4 | `0bda:4dc7` | Realtek | 1 | 2 | 2 ch, 16-bit, 44.1/48 ¹⁰ | 16/24-bit, 44.1/48/96 | ¹¹ |
| 10 | Cubilux CB5 | `0bda:4f26` | Realtek | 2 | ? | 3 inputs ¹² | 16/24/32-bit, 44.1/48/88.2/96 ¹² | Not on S3 ¹² |

Rates in kHz; playback is always 2 ch. **UAC**: USB Audio Class 1 or 2. **Mic ch**: channels to configure
(`usb_mic_channels`); the other count does not work unless noted. **Fix**: see [ESP-IDF overrides](#esp-idf-overrides).

USB identification (product name shown by the card): 1 SPACETOUCH, 2 AB17X, 3 Bluetrum AB13X, 4 GeneralPlus,
5 Sound Blaster Play! 3, 6 TTGK Technology, 7 RYDZ Technology, 8 TI PCM2902C.

¹ The ADA-HA changes its USB layout with what is plugged into its jack. Speakers only: speaker on interface 1, no
mic. With a TRRS headset or a mic/speaker splitter: mic on interface 1, speaker on interface 2. Plugging or pulling
the jack makes the card reconnect on USB. Leave `uac2: speaker_interface` unset for it.

² Dual-mode: UAC2 on a High-Speed host port (ESP32-S31, ESP32-P4), UAC1 on a Full-Speed port (ESP32-S3). The card
picks the mode from the port speed. UAC2 needs the [uac2 component](#uac1-uac2-and-the-uac2-component).

³ Reported on one variant.

⁴ Without Fix #2 on the S3.

⁵ 16-bit: no fix needed. 24-bit (and 32-bit on the ADA-HA) on the S3: Fix #2. 32-bit on the Fat white dongle does not start on the S3 (see
[Fix #2 and the ESP32-S3](#fix-2-and-the-esp32-s3-count-the-bytes)). On the Play! 3 that makes it speaker
only, see [Fix #2 and the ESP32-S3](#fix-2-and-the-esp32-s3-count-the-bytes).

⁷ In UAC2 mode (S31): 44.1/48/96, no 88.2.

⁸ Set automatically by the uac2 component.

⁹ On the S3 (UAC1 mode) the card lists 88.2/96 kHz for every bit depth, but 24-bit is silent at 88.2/96 kHz. 16-bit
plays up to 96 kHz, 24-bit up to 48 kHz. Use 48 kHz / 24-bit. See [Known issues](#known-issues).

¹⁰ The mic and the line-in are separate recording interfaces: 1 (16-bit, 44.1/48 kHz) and 2 (16/24-bit, 48 kHz).
The uac2 component only opens the first one, so the line-in can't be used yet. Same on the S3 and S31: the card is
UAC1 / Full-Speed only.

¹¹ Each playback setting is sized for its own rate, so 48 kHz / 24-bit (372 bytes) needs no fix on the S3, and the
mic still fits. 96 kHz on the S3 needs Fix #2 and then plays 16-bit only (the 24-bit setting is 744 bytes). On the
S31, 96 kHz / 24-bit fits.

¹² UAC2 even on the S3's Full-Speed port, but with packet sizes made for High-Speed, so it plays nothing on the S3.
S31 not tested yet. Outputs: headphones (interface 4) and line out (interface 5), not usable at the same time.
Inputs: two mic jacks and a line-in, as three separate recording interfaces.

## UAC1, UAC2 and the uac2 component

ESPHome's own `usb_audio` (and Espressif's `usb_host_uac` driver under it) only plays UAC1 devices.
[chrisuthe/esphome-usb-audio-uac2](https://github.com/chrisuthe/esphome-usb-audio-uac2) replaces both and plays
UAC1 and UAC2 devices:

```yaml
external_components:
  - source: github://chrisuthe/esphome-usb-audio-uac2
    components: [uac2, usb_audio]
```

- **UAC (USB speed)** in the table: UAC1 = USB Audio Class 1.0, UAC2 = 2.0; FS = Full-Speed (12 Mbit/s),
  HS = High-Speed (480 Mbit/s). In the log, UAC1 sets the rate with `Set EP <n> frequency`, UAC2 with
  `Set clock <n> frequency`.
- **ESP32-S3:** its USB port is Full-Speed, so dual-mode cards run UAC1 there. A card with no UAC1 mode needs the
  component, and only works if its Full-Speed packets are big enough for the rate; the CB5 (10) is not.
- **ESP32-S31 / ESP32-P4:** High-Speed port. Dual-mode cards run UAC2 there and need the component.
- With the component, only the sample rate must match the card exactly. Bit depth and channel count are converted
  to the card's nearest setting, and a setting that doesn't fit the USB FIFO is dropped for the next one (e.g. the
  ADA-HA falls back from 24-bit to 16-bit on the S3 without Fix #2). The stock driver stays silent instead.
- The component sets `CONFIG_USB_HOST_CONTROL_TRANSFER_MAX_SIZE` to 4096 itself, so Fix #1 is not needed with it.

## Known issues

- **Dual-mode KT Micro cards (6, 7) on the ESP32-S3: silent at 88.2/96 kHz in 24-bit.** In UAC1 mode the card says
  it supports 24-bit at 44.1/48/88.2/96 kHz, with rate control and an endpoint big enough for 96 kHz (582 bytes).
  The ESP accepts the format and sends the audio without errors (`0 failed` packets), but there is no sound. The card even
  reports the rate it was set to (the uac2 component reads it back: 96000) and still plays nothing. 48/24 and 96/16
  play. Native UAC1 cards (1, 5) play 96/24 on the same setup, so this is a bug in the KT Micro firmware's UAC1
  mode. In that mode the Fat white dongle also has an async playback endpoint with no feedback
  endpoint, and its 24/32-bit rate list is out of order (44.1, 88.2, 48, 96).
- **UAC2 card with High-Speed packet sizes on the ESP32-S3: no sound.** The CB5 (10) stays UAC2 on a Full-Speed
  port, but its packets (124/186/248 bytes) only fit High-Speed: at Full-Speed that is about 31 stereo frames per
  ms, too little for 48 kHz. The uac2 component still picks a 96 kHz setting because the card's clock lists it.
- **Only the first recording interface can be used.** Cards with separate mic and line-in inputs (9, 10) record from
  the first one the device announces; the uac2 component has no option to choose another yet.
- **Card plugged in at boot not detected (ESP32-S3).** A card that is already plugged in when the ESP starts is not
  found until it is unplugged and plugged in again. Plugging in after boot works.

## ESP-IDF overrides

Add the relevant setting under `esp32.framework.sdkconfig_options`.

| Fix | Setting |
| --- | --- |
| #1 | `CONFIG_USB_HOST_CONTROL_TRANSFER_MAX_SIZE: "4096"` |
| #2 | `CONFIG_USB_HOST_HW_BUFFER_BIAS_PERIODIC_OUT: y` |

### Fix #2 and the ESP32-S3: count the bytes

A card's playback settings declare their USB packet size for the card's fastest rate, not the one you use. Some
cards also declare far more than they use (600 bytes, while 48 kHz / 16-bit stereo needs about
196). ESP-IDF reserves USB buffer memory (FIFO) for the declared size:

| Playback setting (declared for 96 kHz) | Packet | Without Fix #2 (448 bytes) |
| --- | --- | --- |
| 16-bit stereo | ~388 bytes | fits |
| 24-bit stereo | ~582 bytes | needs Fix #2 |
| 32-bit stereo | ~772 bytes | doesn't fit, not even with Fix #2 (the S3 gives playback at most 600) |

Fix #2 gives most of the S3's small FIFO to playback and leaves the mic (periodic IN) only 128 bytes:

| Mic at 48 kHz / 16-bit | Packet | With Fix #2 (128 bytes) |
| --- | --- | --- |
| 1 channel | 96 bytes | fits |
| 2 channels | 192 bytes | doesn't fit |

So on the S3:

- **Cards with a 1-channel mic** (3, 4, 6, 7) can use Fix #2 and keep the mic.
- **Cards that send a 2-channel mic** (1, 2, 5, 8, 9) choose:
  - Fix #2 on: 24-bit (or a card that over-declares), **speaker only**. With the mic at 2 channels, ESPHome stops
    the build with *"The requested USB packets don't fit the FIFO split..."*. With the mic set to 1 channel the
    build passes, but the mic fails at runtime, because the card only sends 2 channels.
  - Fix #2 off: `usb_bits_per_sample: "16"` plus the mic (`usb_mic_channels: "2"`). Tested with the Play! 3.
- Fix #1 is fine (the UA-202 does both on the S3).

The ESP32-P4 and S31 have enough FIFO for both.

<img width="300" alt="908d6ae3-a540-4cf0-aedf-f89cf8c2b23a" src="https://github.com/user-attachments/assets/69c8bd21-1c16-420d-9796-cbce4fe3dee0" />

<img width="300" alt="a6516aa7-73f1-455d-9326-e70cd08cfae0" src="https://github.com/user-attachments/assets/e8495697-72f7-4679-82cf-70d3e42c60f6" />

<img width="300" alt="905b2de4-2ebf-4feb-83b4-ae7975a55f62" src="https://github.com/user-attachments/assets/6e6c9a1c-76bf-4e5c-95da-65030a86e4bb" />

<img width="300" alt="b40f62c1-ad2a-46d0-bf74-c9b30598d6ef" src="https://github.com/user-attachments/assets/1a1885d7-8d6e-4e0d-a7f0-0a40f8e91129" />

<img width="300" alt="0e999505-ccaf-4d93-9b46-7ea6f3d08dba" src="https://github.com/user-attachments/assets/64e15d7f-8e0c-4ba7-bd15-b9f6b4542a6b" />

<img width="300" alt="9dd2ef27-4cc2-4849-bb5d-c89844ab5d0d" src="https://github.com/user-attachments/assets/d96c30a5-c96c-46f4-b423-e179a68a9feb" />

<img width="300" alt="ded459be-e571-46db-b65c-ea58d703156a" src="https://github.com/user-attachments/assets/52e66566-8f43-42d6-b4ba-4ebfb35b1f14" />

<img width="300" alt="f6ecbb18-b2a6-4bdb-9260-e83e32ec90fe" src="https://github.com/user-attachments/assets/0226ea84-872c-4963-924d-2a53c0ac5d6c" />

<img width="300" alt="bfc633fb-9b3e-4dff-b404-6643d1bdf9e4" src="https://github.com/user-attachments/assets/46462ddd-4af5-4512-9e93-d39ecdfd528d" />

<img width="300" alt="ef88577f-f748-4d37-bc70-c526f8463f09" src="https://github.com/user-attachments/assets/61162db1-e1f4-4532-a824-26f8a2c5ffc9" />

Other cables might needed: USB-A female to USB-C male, USB-C female to USB-A male, mic & speaker splitter for dongles with just one jack.

<img width="600" alt="727b5f9d-1de0-4677-9af2-f6555e644dc5" src="https://github.com/user-attachments/assets/a13357e7-2c14-4cdd-8ba7-5624f24eccb2" />
