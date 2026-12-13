---
title: 'Boards - Pi HAT'
description: The AOW HAT, a board on a Raspberry Pi that runs AgOpenWeb and does the work of an All-In-One board.
sidebar:
  order: 2
childList: true
---

The **AOW HAT** is a board that sits on a **Raspberry Pi 4 Model B**. It does
the work of an All-In-One board, and the Pi runs AgOpenWeb itself. The tablet is
only the screen: it shows AgOpenWeb's page over Wi-Fi.

|                               | All-In-One board                                | AOW HAT                         |
| ----------------------------- | ----------------------------------------------- | ------------------------------- |
| What steers                   | a Teensy on the board                           | a program on the Pi, `aow-hatd` |
| Where AgOpenWeb runs          | a tablet or PC, cabled to the board by Ethernet | on the Pi                       |
| What the tablet does          | runs AgOpenWeb                                  | shows its screen, over Wi-Fi    |
| Steering, WAS, GNSS, RTK, CAN | yes                                             | yes, the same functions         |

To AgOpenWeb the HAT looks like an All-In-One board, so the app's settings and
steering wizard work as they do with one.

:::caution[Prototype]
The HAT is new. Two boards have been built and tested on the bench: boot and
shutdown on the key, GNSS with RTK corrections, steering with a potentiometer as
the wheel angle sensor, CAN on a test bus. **It has not steered a tractor yet**,
and no boards are for sale. Build one only if you are happy to be among the
first.
:::

## What is on the board

- A GNSS receiver on the board: a **Unicore UM982EB** (two antennas, for
  heading) or an **EMAX UM981** (one antenna, IMU built in).
- **Three CAN buses**: tractor steering by CAN, and ISOBUS section control.
- **Two RS-232 ports**: a radio for RTK corrections, an external IMU, or a
  second receiver.
- A **wheel angle sensor** input and a **motor current** input.
- **Work, steer and remote switch** inputs.
- **Steering outputs** (PWM, direction, enable) for a Cytron MD13S or IBT-2
  motor driver.
- **Power from the key**: the Pi starts when the key is turned on and shuts down
  cleanly when it is turned off.
- A hardware watchdog, four status LEDs and a buzzer.

## Where the design is

The board design, its parts list and the software are open, in the
[AgOpenWeb-HAT repository](https://github.com/chriskinal/AgOpenWeb-HAT). The
board files are in `hardware/hat/`.
