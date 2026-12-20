---
title: 'Wiring'
description: Power, the key, and every pin of the AOW HAT's J3 field connector.
sidebar:
  order: 2
---

:::caution[Warning]
Turn the power off before you plug or unplug J3 or the receiver. J3 pin 21 is
12 V, next to signal pins that take only 3.3 V or 5 V.
:::

## Power and the key

The HAT reads the key as a signal. With the key on, the Pi starts. With the key
off for 3 seconds, the Pi shuts down cleanly, and then the HAT turns itself and
the receiver off.

| Wire                                                 | Goes to               | Fuse |
| ---------------------------------------------------- | --------------------- | ---- |
| **Constant 12 V**, through the 12 V to 5 V converter | the Pi's USB-C socket | 5 A  |
| **Constant 12 V** (sense)                            | J3 pin 1              | 1 A  |
| **Key 12 V**, from IGN or RUN                        | J3 pin 21             | 1 A  |
| Ground                                               | J3 pin 2              |      |

- Take the key wire from **IGN or RUN, not ACC**: ACC drops out while the engine
  cranks.
- **With nothing on J3 pin 21, the Pi never starts.**
- **Connect J3 pin 1 too.** Without it the HAT reads the battery as flat and
  cuts the power about 10 seconds after the key goes off, before the Pi has
  finished shutting down.
- If the battery falls below 11.5 V with the key off and the Pi has not shut
  down, the HAT turns it off to save the battery.

### The J2 header

Three of the signals the key needs are not on the 40-pin header. They go
through the Pi's **J2**, a 1 × 3 header that has to be fitted to the Pi first
(how: [Key power](/hardware/boards/pi-hat/key-power/)).

| J2 pin | Signal      | What the HAT does with it                                                                          |
| ------ | ----------- | -------------------------------------------------------------------------------------------------- |
| 1      | `GLOBAL_EN` | keeps the Pi off while the key is off, and starts it when the key goes on                          |
| 2      | GND         | ground                                                                                             |
| 3      | `RUN`       | sees that the Pi is running, so it keeps the HAT on until the Pi has shut down; restarts a hung Pi |

**Without J2 the key does not work.** The Pi starts as soon as it has power,
does not start again after a shutdown, and the HAT turns the receiver and CAN
off a second or two after the key goes off, while the Pi is still running.

:::note[The first HATs]
The first boards, from October 2026, see that the Pi is running from the 40-pin
header's 3.3 V (pin 1), not from J2 pin 3. On those, J2 is still needed to
start the Pi and to restart it if it hangs.
:::

**Only one switched 12 V wire?** Connect the converter, J3 pin 1 and J3 pin 21
all to it. The Pi then starts with the key but loses power at once when the key
is turned off, without shutting down.

### On a CM4 IO Board

The IO board takes 12 V itself, so no converter is needed. The constant 12 V
goes to the IO board's **J20**: pin 1 is +12 V, pins 2 and 3 are ground.

:::danger
J20's pins are the **reverse of the usual floppy-power cable colours**. A stock
adapter wired by colour puts 12 V on the 5 V pin. Build the lead to the IO
board's own pin labels.
:::

## J3: the field connector

J3 is a 26-pin header. A ribbon cable takes it to a panel connector on the
enclosure.

| Pin | Signal                         |     | Pin | Signal               |
| --- | ------------------------------ | --- | --- | -------------------- |
| 1   | Constant 12 V (sense)          |     | 2   | Ground               |
| 3   | 5 V for the wheel angle sensor |     | 4   | Wheel angle sensor   |
| 5   | Ground                         |     | 6   | Motor current sensor |
| 7   | Work switch                    |     | 8   | Steer switch         |
| 9   | Remote switch                  |     | 10  | Steering PWM         |
| 11  | Steering direction             |     | 12  | Steering enable      |
| 13  | Ground                         |     | 14  | CAN1 L               |
| 15  | CAN1 H                         |     | 16  | CAN2 L               |
| 17  | CAN2 H                         |     | 18  | CAN3 L               |
| 19  | CAN3 H                         |     | 20  | Ground               |
| 21  | Key 12 V                       |     | 22  | not used             |
| 23  | RS-232 port 1 TX               |     | 24  | RS-232 port 1 RX     |
| 25  | RS-232 port 2 TX               |     | 26  | RS-232 port 2 RX     |

### Switches

The switches connect their pin to **ground**. Do not put 12 V on a switch pin:
it can damage the Pi.

### Wheel angle sensor

Power the sensor from pin 3 (5 V) and ground, and connect its output to pin 4.
The reading follows the same 5 V, so a change in that voltage does not move the
angle.

### Steering

Pins 10, 11 and 12 are 3.3 V logic for a Cytron MD13S or IBT-2 driver. The
enable pin is held low, steering off, whenever the Pi is off or the HAT's
software is not running.

### CAN

Each bus has a 120 Ω terminating resistor on the HAT, connected by a solder
jumper: **SJ1** for CAN1, **SJ2** for CAN2, **SJ3** for CAN3. Close the jumper
only if the HAT is at an end of that bus.

ISOBUS section control uses CAN2 unless set otherwise.

### Clamping the ribbon

J3 has no latches. Clamp the ribbon or tie it down close to J3, and again at
the panel connector, so vibration cannot work it loose.
