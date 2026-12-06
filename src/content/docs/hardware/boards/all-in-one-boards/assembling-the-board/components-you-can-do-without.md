---
title: 'Components you can do without'
sidebar:
  order: 1
---

When you order an All-in-One v4.5 board assembled by JLCPCB, you can leave a
few parts out of the order if you will never use what they are for. The list
comes from the `READ ME.txt` beside each board in the
[Boards repository](https://github.com/AgOpenGPS-Official/Boards/tree/main/TeensyModules).

The saving is small: a few dollars on an order of five boards. These are tiny
surface-mount parts, and adding one later means soldering it by hand, so if
you are not sure, leave them in.

## No CANbus

If nothing will talk to the board over CANbus, you do not need:

| Part                           | Standard | Micro |
| ------------------------------ | -------- | ----- |
| CAN transceiver, MCP2562-E/SN  | U17      | U17   |
| CAN protection diode, PESD1CAN | D5       | D5    |

You do need them to steer through the tractor's CANbus or with a
[Keya motor](/hardware/steering-options/keya-motor/), which is wired to the
board's CAN pins. See [CANBUS](/hardware/steering-options/canbus/).

## No Danfoss valve

If you will not steer with a
[Danfoss valve](/hardware/steering-options/danfoss-valve/), you do not need:

| Part                       | Standard | Micro |
| -------------------------- | -------- | ----- |
| Driver chip, TC4427        | U3       | U14   |
| 1 kΩ resistor              | R10      | R43   |
| "Danfoss Us" jumper header | H22      | H22   |
| 2-pin header               | none     | H21   |

## Not worth leaving out

The Speed Pulse output and the Lock circuit: there is not much to save by
leaving their parts out.
