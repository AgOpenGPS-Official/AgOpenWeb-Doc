---
title: 'What you need'
description: The Pi, the receiver and the other parts that go with an AOW HAT.
sidebar:
  order: 1
---

## The Pi

A **Raspberry Pi 4 Model B**. 2 GB of memory is enough.

A Raspberry Pi **5 does not work**: its pins are wired differently inside, and
the HAT's software cannot reach them.

The same HAT also fits Raspberry Pi's **CM4 IO Board** with a Compute Module 4.
Its J2 does not line up there, so three short wires take its place (see
[Key power](/hardware/boards/pi-hat/key-power/)), and the power wiring is
different (see [Wiring](/hardware/boards/pi-hat/wiring/)).

## The receiver

One of these, fitted on the HAT:

| Receiver            | Antennas | Notes                         |
| ------------------- | -------- | ----------------------------- |
| Unicore **UM982EB** | two      | heading from the two antennas |
| EMAX **UM981**      | one      | has an IMU built in           |

An external IMU can be added: a BNO085 (in RVC mode) on an RS-232 port, or a
TM171 on a USB port.

## The other parts

| Part                                                                  | Why                                                                |
| --------------------------------------------------------------------- | ------------------------------------------------------------------ |
| A **12 V to 5 V converter**, 5.1 V and 3 A, with a USB-C lead         | powers the Pi from the tractor's constant 12 V                     |
| A **1 × 3 male header with long pins** (about 8 mm above the plastic) | soldered into the Pi's J2 holes; the HAT's J2 socket plugs onto it |
| Four **M2.5 standoffs, 11 mm**                                        | hold the HAT above the Pi                                          |
| A **low heatsink** for the Pi                                         | the Pi's processor sits under the HAT                              |
| A **microSD card**, 16 GB or more, or a USB SSD                       | the Pi's storage                                                   |
| A **26-way ribbon cable** and a panel connector                       | from the HAT's J3 to the outside of the enclosure                  |
| An **enclosure**                                                      | leave room above the HAT for the receiver and its antenna leads    |
| A **motor driver** (Cytron MD13S or IBT-2)                            | for a steering motor or valve                                      |

:::note
The Pi's J2 holes carry the signals the HAT uses to turn the Pi on and off and
to restart it if it hangs. Without the header there, the key will not start the Pi.
How to fit it: [Key power](/hardware/boards/pi-hat/key-power/).
:::
