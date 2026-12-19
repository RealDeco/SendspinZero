
# Minimalistic Sendspin Media Player for Home Assistant

NOTE: This is a DIY project, those that prefer Off-the-shelf devicea you can buy and use right away, there is a project for that here:

https://github.com/RealDeco/sendspin-guition

Apollo Automations also have some ready made Sendspin players that comes with firmware preinstalled so it's plug & play, here:

CAST-1: https://apolloautomation.com/products/cast-1-audio-casting-device

CAST PRO-1: https://apolloautomation.com/products/cast-1-pro

---

<img width="1500" height="603" alt="Screenshot" src="https://github.com/user-attachments/assets/cf58463a-1112-4aff-8982-a297d2f72e1a" />

A tiny [Sendspin](https://www.sendspin-audio.com) media player with **cover art display** and a **weather clock**, built around the **ESP32-S3 Zero**.

This project turns a small, inexpensive ESP32 board into a compact **audio receiver** for your amplifier capable of doing multi-room audio in sync, with a screen for album art, **song**, **artist**, and a weather clock when not playing, OR a Button to control with, or with nothing so you can hide it behind the tv/stereo.

Each version can be built with one of these options:

* Display
* No display
* Big button

That gives a total of **9 variants**:

<img width="1348" height="653" alt="Variants" src="https://github.com/user-attachments/assets/e5c695af-840a-4180-949f-62e7d3e10bb6" />

---

<div align="center">

## Firmware Installers

<table>
  <tr>
    <th>Device / Configuration</th>
    <th>Installer</th>
  </tr>
  <tr>
    <td><strong>Sendspin Zero Button Analog</strong></td>
    <td><a href="https://realdeco.github.io/SendspinZero/Sendspin_Zero-Button-Analog/"><img src="https://img.shields.io/badge/FLASH-FIRMWARE-ff6b00?style=for-the-badge&labelColor=111827" alt="Open Installer"></a></td>
  </tr>
  <tr>
    <td><strong>Sendspin Zero Button Digital</strong></td>
    <td><a href="https://realdeco.github.io/SendspinZero/Sendspin_Zero-Button-Digital/"><img src="https://img.shields.io/badge/FLASH-FIRMWARE-ff6b00?style=for-the-badge&labelColor=111827" alt="Open Installer"></a></td>
  </tr>
  <tr>
    <td><strong>Sendspin Zero Display Analog</strong></td>
    <td><a href="https://realdeco.github.io/SendspinZero/Sendspin_Zero-Display-Analog/"><img src="https://img.shields.io/badge/FLASH-FIRMWARE-ff6b00?style=for-the-badge&labelColor=111827" alt="Open Installer"></a></td>
  </tr>
  <tr>
    <td><strong>Sendspin Zero Display Digital</strong></td>
    <td><a href="https://realdeco.github.io/SendspinZero/Sendspin_Zero-Display-Digital/"><img src="https://img.shields.io/badge/FLASH-FIRMWARE-ff6b00?style=for-the-badge&labelColor=111827" alt="Open Installer"></a></td>
  </tr>
  <tr>
    <td><strong>Sendspin Zero No Display Analog</strong></td>
    <td><a href="https://realdeco.github.io/SendspinZero/Sendspin_Zero-NO_Display-Analog/"><img src="https://img.shields.io/badge/FLASH-FIRMWARE-ff6b00?style=for-the-badge&labelColor=111827" alt="Open Installer"></a></td>
  </tr>
  <tr>
    <td><strong>Sendspin Zero No Display Digital</strong></td>
    <td><a href="https://realdeco.github.io/SendspinZero/Sendspin_Zero-NO_Display-Digital/"><img src="https://img.shields.io/badge/FLASH-FIRMWARE-ff6b00?style=for-the-badge&labelColor=111827" alt="Open Installer"></a></td>
  </tr>
</table>

<br>

<table>
  <tr>
    <td><strong>Sendspin Zero Control Analog</strong></td>
    <td><a href="https://realdeco.github.io/SendspinZero/Sendspin_Zero-Control-Analog/"><img src="https://img.shields.io/badge/FLASH-FIRMWARE-ff6b00?style=for-the-badge&labelColor=111827" alt="Open Installer"></a></td>
  </tr>
  <tr>
    <td><strong>Sendspin Zero Control Digital</strong></td>
    <td><a href="https://realdeco.github.io/SendspinZero/Sendspin_Zero-Control-Digital/"><img src="https://img.shields.io/badge/FLASH-FIRMWARE-ff6b00?style=for-the-badge&labelColor=111827" alt="Open Installer"></a></td>
  </tr>
  <tr>
    <td><strong>Sendspin Zero Display + Button Analog</strong></td>
    <td><a href="https://realdeco.github.io/SendspinZero/Sendspin_Zero-Display_Button-Analog/"><img src="https://img.shields.io/badge/FLASH-FIRMWARE-ff6b00?style=for-the-badge&labelColor=111827" alt="Open Installer"></a></td>
  </tr>
  <tr>
    <td><strong>Sendspin Zero Display + Button Digital</strong></td>
    <td><a href="https://realdeco.github.io/SendspinZero/Sendspin_Zero-Display_Button-Digital/"><img src="https://img.shields.io/badge/FLASH-FIRMWARE-ff6b00?style=for-the-badge&labelColor=111827" alt="Open Installer"></a></td>
  </tr>
</table>

<br>

<table>
  <tr>
    <td><strong>SendspinZero Speaker</strong></td>
    <td><a href="https://realdeco.github.io/SendspinZero/SendspinZero-Speaker/"><img src="https://img.shields.io/badge/FLASH-FIRMWARE-ff6b00?style=for-the-badge&labelColor=111827" alt="Open Installer"></a></td>
  </tr>
  <tr>
    <td><strong>Sendspin Supermini Headphones</strong></td>
    <td><a href="https://realdeco.github.io/SendspinZero/Sendspin_Supermini-Headphones/"><img src="https://img.shields.io/badge/FLASH-FIRMWARE-ff6b00?style=for-the-badge&labelColor=111827" alt="Open Installer"></a></td>
  </tr>
</table>

<br>

<table>
  <tr>
    <td><strong>SendspinZero Source</strong></td>
    <td><a href="https://realdeco.github.io/SendspinZero/Sendspin_Zero-Source/"><img src="https://img.shields.io/badge/FLASH-FIRMWARE-ff6b00?style=for-the-badge&labelColor=111827" alt="Open Installer"></a></td>
  </tr>
  <tr>
    <td><strong>SendspinZero Ear</strong></td>
    <td><a href="https://realdeco.github.io/SendspinZero/Sendspin_Zero-Ear/"><img src="https://img.shields.io/badge/FLASH-FIRMWARE-ff6b00?style=for-the-badge&labelColor=111827" alt="Open Installer"></a></td>
  </tr>
</table>

  <br>

<table>
  <tr>
    <td><strong>SendspinZero USB</strong></td>
    <td><a href="https://realdeco.github.io/SendspinZero/SendspinZero-USB/"><img src="https://img.shields.io/badge/FLASH-FIRMWARE-ff6b00?style=for-the-badge&labelColor=111827" alt="Open Installer"></a></td>
  </tr>
  <tr>
    <td><strong>SendspinZero USB VA</strong></td>
    <td><a href="https://realdeco.github.io/SendspinZero/SendspinZero-USB-VA/"><img src="https://img.shields.io/badge/FLASH-FIRMWARE-ff6b00?style=for-the-badge&labelColor=111827" alt="Open Installer"></a></td>
  </tr>  <tr>
    <td><strong>SendspinZero USB UAC2</strong></td>
    <td><a href="https://realdeco.github.io/SendspinZero/SendspinZero-USB-UAC2/"><img src="https://img.shields.io/badge/FLASH-FIRMWARE-ff6b00?style=for-the-badge&labelColor=111827" alt="Open Installer"></a></td>
  </tr>
</table>


</div>

---

## About the Project

This started as a fun experiment: I wanted to see if the **ESP32-S3 Zero** would work with Sendspin. Since it has **2 MB of PSRAM**, I figured it *might* be possible—and it turns out, it is.

Once that worked, I thought: instead of building yet another “Sendspin speaker”, why not make a **tiny receiver** for my amplifier?

So I:

* Replaced the **MAX98357** with a **PCM5102A DAC**
* Designed a custom case
* Added a display for **cover art** and a **weather clock**

…and this is the result 🙂

---

## Photos

<p align="center">
  <img src="https://github.com/user-attachments/assets/d5c4868f-853d-4685-beb3-79a2a368fe85" width="45%" />
  <img src="https://github.com/user-attachments/assets/234270a5-7343-45c7-a838-e55080f99edb" width="45%" />
</p>

---

## Cost

All parts were sourced from AliExpress and added up to **just over $10** (last checked).

---

## Parts List

* **1 × ESP32-S3 Zero**
  [https://www.aliexpress.com/item/1005009890203011.html](https://www.aliexpress.com/item/1005009890203011.html)

  (be sure you select esp32-s3, not esp32-c3 which the page defaults to.)

* **1 × PCM5102A DAC**
  [https://www.aliexpress.com/item/1005008130629022.html](https://www.aliexpress.com/item/1005008130629022.html)

* **1 × 1.54" LCD screen**
  [https://www.aliexpress.com/item/1005013054606844.html](https://www.aliexpress.com/item/1005013054606844.html)

---

## Diagram & Pins Used

<img width="100%" alt="Wiring diagram" src="https://github.com/user-attachments/assets/a2e1a7a3-8c68-4d39-9ab9-c8ddd73a0274" />

### ⚠️ Assembly Notes

* If you plan to mount everything inside the case, **do NOT solder header pins** to the DAC, ESP32, or display.
  → Solder wires directly to the boards instead, otherwise they won’t fit.

* If your display already has pins:
  → You may need to **bend two pins** slightly to make room for the audio jack.

<img src="https://github.com/user-attachments/assets/2a2601aa-c974-442e-9661-5e50fb09f139" />

---

## Pin Mapping

### ESP32-S3 → PCM5102A

| ESP32-S3 GPIO | PCM5102A Pin |
| ------------- | ------------ |
| GPIO4         | LRCK         |
| GPIO5         | BCK          |
| GPIO6         | DIN          |

### ESP32-S3 → Display

| ESP32-S3 GPIO | Display Pin |
| ------------- | ----------- |
| GPIO7         | SCL         |
| GPIO8         | SDA         |
| GPIO9         | RST         |
| GPIO10        | DC          |
| GPIO11        | BL          |

### Power (both modules)

* **GND**
* **3.3V**

# >>>> Important DAC Setup <<<< (or there will be no sound)

Make sure to:

* Solder the 4 control pads on the **back of the PCM5102A** (also shown below):
  * H1L -> L
  * H2L -> L
  * H3L -> H
  * H4L -> L
* Solder the bridge near **SCK on the front** (some boards come pre-soldered)

<img src="https://github.com/user-attachments/assets/17d6b71f-2928-4bff-ac34-9cff48638098" />

---

## Toslink (Optical Audio) Version

This version has **no display** and is the easiest build—**under $10** 🙂

(For display or button versions, pin usage is the same)

<img width="2544" height="1211" alt="Toslink version" src="https://github.com/user-attachments/assets/f600ec5b-6d98-4597-b9a6-dfba106eeef2" />

Your soundbar will love you for it 😉
3D files are in [`3D_Files`](3D_Files)

### Pin Mapping

### ESP32-S3 → Toslink Connector

| ESP32-S3 GPIO | TOSLINK    |
| ------------- | ---------- |
| GPIO4         | VIN (DATA) |
| 3.3V          | VCC        |
| GND           | GND        |

<img width="1741" height="774" alt="Pins" src="https://github.com/user-attachments/assets/708cf545-3853-44d9-be97-c54bd7d5a25a" />

### Parts

* Single: [https://www.aliexpress.com/item/1005011593001325.html](https://www.aliexpress.com/item/1005011593001325.html)
* 1–10 pcs: [https://www.aliexpress.com/item/1005008393864163.html](https://www.aliexpress.com/item/1005008393864163.html)
* Cables: [https://www.aliexpress.com/item/1005008202856228.html](https://www.aliexpress.com/item/1005008202856228.html)

- 1 × M2.6×10 self-tapping screw

⚠️ **Important:** Select **"Transmitting end" (A1)**

---

## Coax (Digital Audio) Version

Simplest version of all: **just two wires and a resistor**.

<img width="1000" height="459" alt="Coax version" src="https://github.com/user-attachments/assets/0daa8227-f093-4db7-932d-d1da08eeb516" />

3D files are in [`3D_Files`](3D_Files)

### Pin Mapping

### ESP32-S3 → RCA Connector

| ESP32-S3 GPIO | RCA        |
| ------------- | ---------- |
| GPIO4         | VIN (DATA) |
| GND           | GND        |

### Parts

* 1 pcs. 332-470ohm resistor [https://www.aliexpress.com/item/1005005252979796.html](https://www.aliexpress.com/item/1005005252979796.html)

* RCA female: [https://www.aliexpress.com/item/1005010424983352.html](https://www.aliexpress.com/item/1005010424983352.html)
* Cables: [https://www.aliexpress.com/item/1005008202856228.html](https://www.aliexpress.com/item/1005008202856228.html)

---

## Button Version

Instead of a display, you can use a **large illuminated button**.

### Controls

* **Single click** → Play / pause
* **Double click** → Next track
* **Triple click** → Previous track
* **Hold** → Toggle Sendspin / Home Assistant control mode

In HA mode, clicks are exposed for automations.

<img src="https://github.com/user-attachments/assets/58495e54-4e8d-465a-86ac-04d2dd644c3c" />

3D files are in [`3D_Files`](3D_Files)

### Pin Mapping

| ESP32-S3 GPIO | Button |
| ------------- | ------ |
| GPIO1         | 1      |
| GPIO2         | 3      |
| GPIO3         | 4      |
| GND           | 2 + 5  |

<img width="549" height="594" src="https://github.com/user-attachments/assets/43835fa0-46af-49d7-95a4-fb2c2d7c3063" />

### Part

**22mm Bicolor (RG) Black 3–6V**
[https://www.aliexpress.com/item/1005004920346156.html](https://www.aliexpress.com/item/1005004920346156.html)

---

## SendspinZero-Control (Knob + Button + Display)

This version uses a combo board with a **rotary encoder + button + display i found cheap on aliexpress**.

<img width="2395" height="722" src="https://github.com/user-attachments/assets/31692617-ce55-4ee5-8284-0439f045655c" />

3D files are in [`3D_Files`](3D_Files)

### Additional Pins

(Same as display version + these)

| ESP32-S3 GPIO | Combo Board |
| ------------- | ----------- |
| GPIO12        | TRA         |
| GPIO13        | TRB         |
| GPIO43 (TX)   | PSH         |
| GPIO44 (RX)   | KO          |

(TX = GPIO43, RX=GPIO44 on the zero board)

<img width="663" height="573" src="https://github.com/user-attachments/assets/e70dc743-2b43-4fc2-916d-d06a073357b1" />

### Part

ESP32-S3 Zero and PCM5102A as above +

[https://www.aliexpress.com/item/1005009900611104.html](https://www.aliexpress.com/item/1005009900611104.html)

---

## Display + Button Version

<img width="1727" height="716" src="https://github.com/user-attachments/assets/c1b9a7c7-e729-4363-bc9f-79d61cc3c463" />

3D files are in [`3D_Files`](3D_Files)

### Pin Mapping

Same as SendspinZero-Display + SendspinZero-Button

### Parts

same components as the other versions (esp32-s3 + PCM5102A DAC + Button) +

* 1.9" screen: [https://www.aliexpress.com/item/1005007098895718.html](https://www.aliexpress.com/item/1005007098895718.html)

---

## Speaker amplifier version

<img width="1536" height="1024" src="https://github.com/user-attachments/assets/7088001b-3a60-41a7-8856-7a2b5ccdfa96" />

<img width="2233" height="891" src="https://github.com/user-attachments/assets/13aa64f8-b2fb-4f75-b916-e04134e37608" />


NO 3D files made for this device.

This is the only device with amplifier onboard, it's mono so for stereo speakers you need a module for each speaker and have them playing as stereo in MA.

### Pin Mapping
(remove two pins from the spacer and solder the boards together)

| ESP32-S3 GPIO | MAX98357    |
| ------------- | ----------- |
| VCC (5V)      | Vin         |
| GND           | GND         |
| *not used*    | SD          |
| *not used*    | GAIN        |
| GPIO2         | DIN         |
| GPIO3         | BCLK        |
| GPIO4         | LRC         |

GAIN pin can be connected to GND for 12db gain. (or with 100k resistor to GND for 15db gain)

### Parts

same esp32-s3 zero as the other versions +

* MAX98357: https://www.aliexpress.com/item/1005007003802663.html

---

## Supermini Headphone amplifier version (make corded headphones wireless)

<img width="2076" height="890" src="https://github.com/user-attachments/assets/f7906c40-dcdf-41d5-98e9-ac189f48ce97" />

3D files are in [`3D_Files`](3D_Files)

This is the only device based on esp32-s2 Supermini due to it's battery connection.

### Pin Mapping

| ESP32-S3 GPIO | DAC         |
| ------------- | ----------- |
| VCC (3V)      | VCC         |
| GND           | GND         |
| GPIO6         | DIN         |
| GPIO7         | BCK         |
| GPIO5         | WS          |

| ESP32-S3 GPIO | Touch board |
| ------------- | ----------- |
| VCC (3V)      | VCC         |
| GND           | GND         |
| GPIO4         | I/O         |

| ESP32-S3 GPIO | battery     |
| ------------- | ----------- |
| + pole on back| +           |
| - pole on back| -           |

## Parts List

* **1 × ESP32-S3 Supermini** https://www.aliexpress.com/item/1005010376539004.html

* **1 × Headphone amplifier DAC** https://www.aliexpress.com/item/1005008889469187.html

* **1 × Touch sensor** https://www.aliexpress.com/item/4000540638639.html

* **1 × 3.7V 802035-500Mah Battery** (bought mine on temu but can be found on aliexpress too)

* **1 x 4mm switch** https://www.aliexpress.com/item/1005010432259017.html

(3D file includes both with and without hole for switch)

---

## SendspinZero-Source

This device differs from the others by being an input device instead of an output device.

With Sendspin Source role support now available in ESPHome, you can connect turntables, radios, cassette decks, CD players, and other devices with audio output to Music Assistant and play them in sync across your Sendspin devices.

<img width="1672" height="941" alt="c4d55f96-e3dd-48a5-9ce6-a04c773e3c6e" src="https://github.com/user-attachments/assets/c810e856-2f45-44bd-a786-5c5b1d181fea" />


<img width="300" src="https://github.com/user-attachments/assets/f2508c3d-5130-4169-82b9-920bf7dacce7" />

<img width="300" src="https://github.com/user-attachments/assets/d0d03243-bbb5-40b1-9507-065afbf4530a" />

<img width="300" src="https://github.com/user-attachments/assets/852267ae-91e7-4e0e-8733-2bef4d0a82a2" />

Important to remove two capasitors from the PCM1808 or the sound would not be clear:

[Open video](https://github.com/user-attachments/assets/831a7ad7-ee62-4282-af22-7b3cd60827db)



3D files are in [`3D_Files`](3D_Files)

## Pin Mapping

### ESP32-S3 → PCM1808

| ESP32S3 Zero  | PCM1808 pin	|
| ------------- | --------------|
| 5V		| 5V		|
| GND		| GND		|
| 3.3V		| 3.3V		|
| GPIO 3	| BCK		|
| GPIO 4	| OUT		|
| GPIO 5	| LRC		|
| GPIO 6	| SCK		|


| 3.5mm jack	| PCM1808 pin	|
| ------------- | --------------|
| Right		| RIN		|
| GND		| - (GND)	|
| Left		| LIN		|

---

If using for WLED audio reactive: (note: no hole in 3D case for LED cable)

 <img width="503" height="570" alt="Screenshot 2026-10-10 at 10 35 44" src="https://github.com/user-attachments/assets/b9169cc5-e3da-43b7-ab20-b8622b2445eb" />


| ESP32S3 Zero  | LED strip	|
| ------------- | --------------|
| GND     | GND		|
| GPIO 8  | DATA	|
| 5V		  | VCC		|


## Parts List

* **1 × ESP32-S3 Zero**
  [https://www.aliexpress.com/item/1005009890203011.html](https://www.aliexpress.com/item/1005009890203011.html)

  (be sure you select esp32-s3, not esp32-c3 which the page defaults to.)

* **1 × PCM1808 ADC**
  [https://www.aliexpress.com/item/1005008885079639.html](https://www.aliexpress.com/item/1005008885079639.html)


* **1 × 3.5mm female Jack**
  [https://www.aliexpress.com/item/1005008243857446.html](https://www.aliexpress.com/item/1005008243857446.html)

* 10 short cords.

---

## SendspinZero-Ear

Now that you have a SendspinZero player, all it needs to become a voice assistant is an ear.

<img width="600" src="https://github.com/user-attachments/assets/506cbe4d-081a-4adc-b5ea-39529329b7b2" />

SendspinZero-Ear is a speakerless voice assistant that uses your existing SendspinZero player as its speaker. It supports a stop word that can end a conversation or silence a ringing timer. You configure which player to use by setting its name on the SendspinZero-Ear device in Home Assistant.

If your player has a display, it continues to show its usual content while the voice assistant is active. You can display the voice assistant phases on a Home Assistant dashboard.

Keeping the microphone separate from the speaker makes it easier for the assistant to hear the wake word while music is playing. It also lets you use the speaker you already have.


3D files will be there shortly.

<img width="600" src="https://github.com/user-attachments/assets/9de93b72-2099-4762-8d2a-cc1f4ca1ac81" />

## Pin Mapping

### ESP32-S3 → INMP441

| ESP32S3 Zero  | INMP441 pin  	|
| ------------- | --------------|
| GND		| GND+L/R	|
| 3.3V		| VDD  	|
| GPIO 4	| WS		|
| GPIO 5	| SCK		|
| GPIO 6	| SD		|


## Parts List

* **1 × ESP32-S3 Zero**
  [https://www.aliexpress.com/item/1005009890203011.html](https://www.aliexpress.com/item/1005009890203011.html)
* 1 × INMP441 microphone
  [https://www.aliexpress.com/item/1005012097806013.html](https://www.aliexpress.com/item/1005012097806013.html)

---

## SendspinZero-USB

This one is a little different from the other SendspinZero devices. There are no audio components to wire up, just two wires for power..

<img width="400" src="https://github.com/user-attachments/assets/a1c3251e-4798-446e-bf81-f5aaf2e43461" />

<img width="400" src="https://github.com/user-attachments/assets/9e113583-8c35-4b08-a658-ec26416de624" />

or no wires at all if using a splitter cable:

<img width="400" src="https://github.com/user-attachments/assets/d33f3b04-26e3-4583-a332-3c31b4c7dac0" />


You’ll find the 3D files in the [`3D_Files`](3D_Files) folder.

That leaves the Zero’s USB port free for a USB sound card dongle (UAC 1.0). Hook up the dongle’s output to your stereo or powered speakers, plug a 3.5 mm microphone of your choice into its input, and you’ve got a voice assistant, a Sendspin music player, or both.

<img width="600" src="https://github.com/user-attachments/assets/ff348df7-3005-4760-a64b-5793950674b7" />

## Pin Mapping

### ESP32-S3 → USB-C module

| Zero  | USB PLUG |
| ----- | ---------|
| GND		| GND 	|
| 5V  	| 5V  	|


## Parts List

* 1 × ESP32-S3 Zero (doh)
  [https://www.aliexpress.com/item/1005009890203011.html](https://www.aliexpress.com/item/1005009890203011.html)
* 1 × USC-C module
  [https://www.aliexpress.com/item/32894272386.html](https://www.aliexpress.com/item/32894272386.html)

This is just the USB-C module I had on hand and what the case is made for. Any USB-C module that provides the 5 V and GND connections we need will do. Leave this module’s TX and RX pins disconnected. They use 5 V logic, and the ESP32-S3 Zero uses 3.3 V logic.

WARNING!, do NOT connect a charger to both usb ports, it can damage the device.

Soundcard dongle i used [https://www.aliexpress.com/item/1005006117722774.html](https://www.aliexpress.com/item/1005006117722774.html)

---

EOL

---
