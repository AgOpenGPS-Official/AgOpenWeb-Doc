---
title: 'Software'
description: Install, set up and update the software on an AOW HAT's Raspberry Pi.
sidebar:
  order: 4
---

The Pi runs two programs, installed together:

- **`aow-hatd`**, the HAT's own program: it does what an All-In-One board's
  Teensy does.
- **AgOpenWeb**, as a daemon with no display of its own.

## Install

1. With **Raspberry Pi Imager**, write **Raspberry Pi OS Lite (64-bit)** to the
   SD card. In its settings, set a user, your Wi-Fi network and turn SSH on.
2. Start the Pi with the HAT fitted and log in over SSH.
3. Set the Pi to turn its power off when it shuts down, so the HAT can switch
   off the receiver: see
   [Key power](/hardware/boards/pi-hat/key-power/#2-set-the-pi-to-power-off-when-it-shuts-down).
4. Optional, for steering that reacts on time even when the Pi is busy: install
   the real-time kernel. The HAT's installer selects it.

   ```bash
   sudo apt install linux-image-rpi-v8-rt
   ```

5. Download the newest `aow-hat-…-linux-arm64.tar.gz` from the
   [releases page](https://github.com/chriskinal/AgOpenWeb-HAT/releases), copy
   it to the Pi, and install it:

   ```bash
   mkdir aow-hat
   tar xzf aow-hat-*-linux-arm64.tar.gz -C aow-hat
   cd aow-hat
   sudo ./install.sh --hat
   sudo reboot
   ```

6. Check that the key starts and stops the Pi: see the test on
   [Key power](/hardware/boards/pi-hat/key-power/#3-test-it).

The release carries AgOpenWeb too, so this installs both. The first install
names the Pi **`agopenweb`** on the network.

## Open the screens

On a tablet on the same network:

| Address                        | What it is          |
| ------------------------------ | ------------------- |
| `http://agopenweb.local:5174/` | AgOpenWeb           |
| `http://agopenweb.local/`      | the HAT's own pages |

The HAT's pages are those of the All-In-One firmware, with a few for the HAT:

- **Device settings**, **GPS** (the UM98x receiver), **CAN**, **ISOBUS**
- **Serial**: what is found on the RS-232 and USB ports, and the NMEA and RTCM
  outputs
- **Network**: the Wi-Fi network, the Pi's own access point for the cab, and
  the Pi's name on the network
- **Event logger**, **Logs**
- **System Update**

:::caution
If the tablet that controls AgOpenWeb loses its link, AutoSteer turns off. Keep
the tablet close to the Pi, and on a network it does not leave. The Pi can run
its own Wi-Fi access point for the cab: set it up on the **Network** page.
:::

## Update

Download the newest `aow-hat-…-linux-arm64.aowpkg` from the
[releases page](https://github.com/chriskinal/AgOpenWeb-HAT/releases) and load
it on the **System Update** page. It installs whatever has changed, the HAT's
software, AgOpenWeb, or both, and puts the old versions back if the new ones do
not start.

Each release carries the AgOpenWeb release it was tested with. The **Nightly**
on the releases page has the newest of both and is for testing only.

## Without a HAT

A Raspberry Pi can also run AgOpenWeb with an All-In-One board connected by
Ethernet. That needs only AgOpenWeb: see
[Linux](/software/install/linux/).
