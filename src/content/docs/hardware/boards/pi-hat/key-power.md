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
| 3      | `RUN`       | pulls it low to restart the Pi if its software hangs (the watchdog)                                                   |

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

:::note[A HAT made for the CM4 IO Board]
A HAT of the CM4 IO Board layout has its J2 socket 3.5 mm away from the Pi's J2.
Connect them with three short wires instead: Pi J2 pin 1 to HAT J2 pin 1, 2 to
2, 3 to 3. To find pin 3 on the Pi, measure with the Pi running: `RUN` reads
about 3.3 V to ground.
:::

## 2. Set the Pi to power off when it shuts down

As it comes, the Pi keeps its 3.3 V on after it shuts down. The HAT waits for
that 3.3 V to go before it turns the receiver and CAN off, so they would stay
on. Two settings in the Pi's boot EEPROM change that.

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
The HAT plugs onto the IO board's **J1** pads instead (same three signals, same
order). A CM4's EEPROM is written with `rpiboot` over the IO board's micro-USB
port, with the boot jumper fitted, not from Linux.
:::

## 3. Test it

With the software installed (see [Software](/hardware/boards/pi-hat/software/)),
J3 wired (see [Wiring](/hardware/boards/pi-hat/wiring/)) and constant 12 V
connected:

| Do this                                  | It should                                                                                                                           |
| ---------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| Connect the battery with the key **off** | stay off                                                                                                                            |
| Turn the key **on**                      | start                                                                                                                               |
| Turn the key **off**                     | shut down after 3 seconds; a few seconds after that the HAT's LEDs and the receiver go off, and the 40-pin header's pin 1 reads 0 V |
| Turn the key **on** again                | start again                                                                                                                         |
| With the key on, run `sudo poweroff`     | shut down, then start again about 2 seconds later: with the key on, the key decides                                                 |

If the Pi shuts down but the LEDs and the receiver stay on, the EEPROM settings
are missing. If the key does not start it, check J3 pin 21 and the J2 header.
