# USB Audio Adapter Compatibility

| # | Device | USB VID:PID | DAC / ADC | Mic channels needed | USB identification | USB capture | USB playback | ESP-IDF override fix |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | One jack on cable USB-A/C (several) | `0666:0880` | Spacetouch SPV30xx / SPV50xx | 2 (1 not OK) | SPACETOUCH | Mono mic, 1 ch, 16-bit, 44.1 / 48 kHz | 2 ch, 16/24-bit, 44.1 / 48 kHz | Fix #2 needed |
| 2 | One jack on cable USB-A | `001f:0b23` | Bluetrum AB17x | 2 (1 not OK) | AB17X (generic) | Mono mic, 1 ch, 16-bit, 44.1 / 48 kHz | 2 ch, 16/24-bit, 44.1 / 48 kHz | No fix needed |
| 3 | White/Transparent dongle | `001f:0b21` | Bluetrum AB13x (AB136D/T) | 1 (2 not OK) | Bluetrum AB13X (generic) | Mono mic, 1 ch, 48 kHz | 2 ch, 48 kHz (reported on one variant) | Without Fix #2 on S3 (*noise) |
| 4 | Black/Black & White, two jacks | `1b3f:2008` | Generalplus GPD8102B / GPD8106B | 1 (2 not OK) | GeneralPlus | Mono mic, 1 ch, 16-bit, 44.1 / 48 kHz | 2 ch, 16-bit, 44.1 / 48 kHz | No fix needed |
| 5 | Creative Play! 3 | `041e:324d` | Creative integrated USB codec | 2 (1 not OK) | Sound Blaster Play! 3 | Mono mic, 1 ch, 16/24-bit, 44.1 / 48 kHz | 2 ch, 16/24-bit, 44.1 / 48 / 96 kHz (playback tested on S3) | No fix needed |
| 6 | Fat white dongle | `3302:20c1` | KT Micro KT02H20 | 1 (2 not OK) | TTGK Technology | Mono mic, 1 ch, 16/24-bit, 44.1 / 48 kHz | 2 ch, 16/24/32-bit, 44.1 / 48 / 96 kHz | No fix needed |
| 7 | AXAGON ADA-HA | `31b2:2037` | KT Micro ? | 1 (2 not OK) | RYDZ Technology | Mono mic, 1 ch, 16/24-bit, 44.1 / 48 kHz | 2 ch, 16/24/32-bit, 44.1 / 48 / 96 kHz | No fix needed |
| 8 | Fun Generation UA-202 | `08bb:29c2` | TI PCM2902C | 2 (1 OK) | TI PCM2902C | Stereo line/phono in, 2 ch, 16-bit, up to 48 kHz | 2 ch, 16-bit, 32 / 44.1 / 48 kHz | Fix #1 needed |




## ESP-IDF overrides

Add the relevant setting under `esp32.framework.sdkconfig_options`.

| Fix | Setting |
| --- | --- |
| #1 | `CONFIG_USB_HOST_CONTROL_TRANSFER_MAX_SIZE: "4096"` |
| #2 | `CONFIG_USB_HOST_HW_BUFFER_BIAS_PERIODIC_OUT: y` |

  ### Fix #2 and the ESP32-S3: speaker or mic, not both
  
  Some cards (like Dongle 3) declare a much larger USB packet for playback than they actually use (600 bytes,
  while 48 kHz / 16-bit stereo needs about 196). ESP-IDF reserves USB buffer memory (FIFO) for the declared
  size, so these cards need fix #2 to play at all.
  
  The ESP32-S3 has too little USB FIFO to hold that 600-byte playback buffer and a 2-channel mic stream at
  the same time. With fix #2 and the mic at 2 channels, ESPHome stops the build with *"The requested USB
  packets don't fit the FIFO split..."*. So on the S3, a card that needs fix #2 is **speaker only**: set the
  mic to 1 channel (`usb_mic_channels: "1"`) or remove the mic. The build then passes and the speaker works,
  but the mic won't, because these cards only send 2 channels.
  
  The ESP32-P4 and S31 have enough FIFO for both. On the S3, pick a card that doesn't need fix #2 if you want
  the mic too. Fix #1 is fine (the UA-202 does both on the S3).

<img width="300" alt="908d6ae3-a540-4cf0-aedf-f89cf8c2b23a" src="https://github.com/user-attachments/assets/69c8bd21-1c16-420d-9796-cbce4fe3dee0" />

<img width="300" alt="a6516aa7-73f1-455d-9326-e70cd08cfae0" src="https://github.com/user-attachments/assets/e8495697-72f7-4679-82cf-70d3e42c60f6" />

<img width="300" alt="905b2de4-2ebf-4feb-83b4-ae7975a55f62" src="https://github.com/user-attachments/assets/6e6c9a1c-76bf-4e5c-95da-65030a86e4bb" />

<img width="300" alt="b40f62c1-ad2a-46d0-bf74-c9b30598d6ef" src="https://github.com/user-attachments/assets/1a1885d7-8d6e-4e0d-a7f0-0a40f8e91129" />

<img width="300" alt="0e999505-ccaf-4d93-9b46-7ea6f3d08dba" src="https://github.com/user-attachments/assets/64e15d7f-8e0c-4ba7-bd15-b9f6b4542a6b" />

<img width="300" alt="9dd2ef27-4cc2-4849-bb5d-c89844ab5d0d" src="https://github.com/user-attachments/assets/d96c30a5-c96c-46f4-b423-e179a68a9feb" />

<img width="300" alt="ded459be-e571-46db-b65c-ea58d703156a" src="https://github.com/user-attachments/assets/52e66566-8f43-42d6-b4ba-4ebfb35b1f14" />

<img width="300" alt="f6ecbb18-b2a6-4bdb-9260-e83e32ec90fe" src="https://github.com/user-attachments/assets/0226ea84-872c-4963-924d-2a53c0ac5d6c" />

Other cables might needed: USB-A female to USB-C male, USB-C female to USB-A male, mic & speaker splitter for dongles with just one jack.

<img width="600" alt="727b5f9d-1de0-4677-9af2-f6555e644dc5" src="https://github.com/user-attachments/assets/a13357e7-2c14-4cdd-8ba7-5624f24eccb2" />

