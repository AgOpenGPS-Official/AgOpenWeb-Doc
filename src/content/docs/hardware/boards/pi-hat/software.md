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
- **Network**: the Pi's name on the network, its Wi-Fi and its Ethernet (see
  [Network](#network))
- **Event logger**, **Logs**
- **System Update**

:::caution
If the tablet that controls AgOpenWeb loses its link, AutoSteer turns off. Keep
the tablet close to the Pi, and on a network it does not leave. The Pi can run
its own Wi-Fi access point for the cab: set it up on the **Network** page.
:::

## Network

The **Network** page sets the Wi-Fi and the Ethernet, each on its own, and both
can be in use at once: for example the tablet on the Pi's own Wi-Fi and the
tractor's modules on the Ethernet.

### Wi-Fi

- **Client**: the Pi joins a Wi-Fi network it knows, such as the farm's. It gets
  its address from that network.
- **Access point (in-cab)**: the Pi makes its own Wi-Fi network, and the
  tablets join it. The Pi is at **192.168.5.126**, the address of an
  All-In-One board's steer module, and gives the tablets addresses on
  192.168.5.x. The first three numbers can be changed; the last is always 126.

| On the access point          | What it is          |
| ---------------------------- | ------------------- |
| `http://192.168.5.126:5174/` | AgOpenWeb           |
| `http://192.168.5.126/`      | the HAT's own pages |

In client mode, the Pi can start its access point when it finds no known
network 90 s after it starts: tick the box, and save the access point once.

### Ethernet

- **Client** (as installed): the Pi takes an address from a router on the
  cable. With none, it gives itself a 169.254.x.x address, so a laptop on the
  cable still finds it at `agopenweb.local`.
- **Module network**: for the tractor's modules on the cable. The Pi is at
  **192.168.6.126**, with the first three numbers changeable, and can give
  addresses (.200 to .250) to modules that ask for one. Modules with a fixed
  address keep it.

The module network needs a subnet of its own: not the access point's, and not
that of the Wi-Fi network the Pi is on. The page refuses a clash. Tablets on the
access point still reach the modules' own web pages through the Pi, while the
modules' messages stay on the cable and off the Wi-Fi.

:::tip
If modules are set for 192.168.5.x, as for an All-In-One board, set the module
network to 192.168.5.126 and move the access point to another address first,
such as 192.168.6.126.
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
