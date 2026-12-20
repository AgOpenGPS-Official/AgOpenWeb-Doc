---
title: 'Key power: the J2 header'
description: Fit the Pi's J2 header and set the Pi up, so the AOW HAT can start and stop it with the key.
sidebar:
  label: 'Key power (J2)'
  order: 3
---

The Pi runs from constant 12 V, and the HAT starts and stops it with the key.
It does that through three pins that are not on the 40-pin header: the Pi's
**J2**.

| J2 pin | Signal      | What the HAT does with it                                                                                             |
| ------ | ----------- | --------------------------------------------------------------------------------------------------------------------- |
| 1      | `GLOBAL_EN` | holds it low to keep the Pi off while the key is off; releases it, or pulses it, to start the Pi when the key goes on |
| 2      | GND         | ground                                                                                                                |
| 3      | `RUN`       | high while the Pi runs: the HAT stays on until it falls; pulls it low to restart the Pi if its software hangs         |

Without J2 connected, the Pi starts as soon as it has power, key or not. Once
it has shut down it does not start again until its power is cut, and the
watchdog cannot restart it.

## 1. Fit a header in the Pi's J2

The Pi 4B's J2 is three empty holes labelled **J2**, near the end of the board
where the 40-pin header's pin 1 is: about 12 mm in from that end and 20 mm up
from the edge with the USB-C socket.

1. Take a **1 × 3 male header with long pins**: about 8 mm of pin above the
   plastic. A standard header is too short to reach the HAT's socket.
2. Put it in from the **top** of the Pi, long pins up, and solder it from
   underneath.
3. The HAT's J2 socket, on its underside, plugs onto it when the HAT goes onto
   the 40-pin header. Check that the pins enter the socket and none is bent
   over.

The pins are in the same order on the Pi and the HAT, `GLOBAL_EN` at pin 1, so
the header lines up by itself.

:::note[The first HATs]
The first HATs, from October 2026, have their J2 socket where the CM4 IO Board
has its pads, 3.5 mm away from the Pi's J2. Connect them with three short wires
instead: Pi J2 pin 1 to HAT J2 pin 1, 2 to 2, 3 to 3. To find pin 3 on the Pi, measure with the Pi running: `RUN` reads
about 3.3 V to ground.
:::

## 2. Set the Pi to power off when it shuts down

As it comes, the Pi stays powered after it shuts down, with `RUN` high. The
HAT waits for `RUN` to fall before it turns the receiver and CAN off, so they
would stay on. Two settings in the Pi's boot EEPROM change that.

On the Pi, over SSH:

```bash
sudo rpi-eeprom-config --edit
```

Add these two lines, then save and close the editor:

```
POWER_OFF_ON_HALT=1
WAKE_ON_GPIO=0
```

Reboot to load them:

```bash
sudo reboot
```

`POWER_OFF_ON_HALT=1` works only with `WAKE_ON_GPIO=0`. To check them later:
`rpi-eeprom-config` with no options lists the settings.

:::note[CM4 IO Board]
The IO board has the same three signals, in the same order, on its **J1**
pads, but 3.5 mm from where the HAT's J2 sits, so the socket does not plug on.
Solder three short wires to the J1 pads, pad 1 to J2 pin 1, 2 to 2, 3 to 3, and
at the HAT end to a 1 × 3 male header plugged into its J2 socket. The first
HATs, from October 2026, have J2 over the J1 pads and plug straight on, with a
1 × 3 header in J1. A CM4's EEPROM is written with `rpiboot` over the IO board's micro-USB
port, with the boot jumper fitted, not from Linux.
:::

## 3. Test it

With the software installed (see [Software](/hardware/boards/pi-hat/software/)),
J3 wired (see [Wiring](/hardware/boards/pi-hat/wiring/)) and constant 12 V
connected:

| Do this                                  | It should                                                                                                                  |
| ---------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| Connect the battery with the key **off** | stay off                                                                                                                   |
| Turn the key **on**                      | start                                                                                                                      |
| Turn the key **off**                     | shut down after 3 seconds; a few seconds after that the HAT's LEDs and the receiver go off, and J2 pin 3 (`RUN`) reads 0 V |
| Turn the key **on** again                | start again                                                                                                                |
| With the key on, run `sudo poweroff`     | shut down, then start again about 2 seconds later: with the key on, the key decides                                        |

If the Pi shuts down but the LEDs and the receiver stay on, the EEPROM settings
are missing. If the key does not start it, check J3 pin 21 and the J2 header.
