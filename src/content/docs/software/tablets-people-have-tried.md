---
title: Tablets people have tried
description: Tablets and computers users have run AgOpenWeb on, and how they did. Anyone with a GitHub account can add theirs.
sidebar:
  order: 3
---

AgOpenWeb is beta, and there is no recommended list of tablets. This page
collects what users have tried, good and bad. Each entry is one person's report
of one device on one AgOpenWeb version, so check the date and the version
before you buy.

What every device needs (system, screen size, a cable to the modules) is on
[What you need](/software/what-you-need/).

## Add your tablet

1. Click **Edit page** at the bottom of this page. GitHub asks you to sign in
   and opens the page for editing in your own copy.
2. Copy the block below to the end of the right section: Android, Windows or
   other.
3. Fill in what you know, and delete the lines you can't answer.
4. Save the change and open the pull request GitHub offers. The maintainers
   check it and publish it.

Add a tablet that did **not** work too. That saves the next person the money.

```md
### Make and model

- **Tried by:** your name, month and year
- **AgOpenWeb:** version, e.g. v26.7.8, or Beta and its date
- **System:** e.g. Android 14 or Windows 11
- **Processor and graphics:** e.g. Helio G99, Mali-G57
- **Memory:** e.g. 8 GB
- **Screen:** size, pixels, how it reads in the sun
- **Map speed:** FPS in the GPS details, Grid on and off
- **Ethernet:** adapter and chip. Worked? How it got its address
- **Power:** charger in the cab. Charges with the adapter in?
- **Problems:** what went wrong
- **Verdict:** Works well, Works with limits, or Not usable
```

## What to look at

### Ethernet

The modules need a cable to the tablet
([why](/software/what-you-need/#an-ethernet-cable-to-the-modules)). Most
tablets have no Ethernet socket, so they use a USB Ethernet adapter, and this
is where most tablets fail:

- The tablet needs a driver for the adapter's chip. Windows usually has one.
  On Android it depends on the tablet, so say which chip worked.
- Many Android tablets have no setting to type a fixed address for the adapter.
  Then the adapter needs a router on the modules' network that hands out
  addresses (DHCP). A cable straight to a module may not work.
- A tablet with one USB-C socket needs an adapter or hub with its own charging
  port (PD in), to charge and use Ethernet at the same time.

### Processor and graphics

The maintainer tests on a Samsung Galaxy Tab S7 FE (Snapdragon 778G, Adreno
642L graphics) and a 12.9-inch iPad Pro of the second generation (A10X), each
bought used for under $150. A mid-range processor and graphics of that class
are a good choice, and 4 GB of memory is enough. An older tablet from a big
brand often has better processor and graphics than a newer low-end one from an
unknown brand.

### Map speed

The map is drawn up to 30 times a second. Tap the GPS quality in the status bar
to see the **FPS** in the GPS details. A slow tablet shows a low FPS and the
map trails behind the tractor, mostly in turns.

On the Android tablets tried so far, **Grid** (in
[Screen & Alerts](/software/screen-and-alerts/)) cost the most. Give your FPS
with Grid on and off.

### Screen and power

A 10-inch screen or larger, in landscape. Say how it reads in the sun, and if
the touch misses taps. Most cabs have only 12 V: say which charger worked.

## Android tablets

### Xiaomi Redmi Pad 2

- **Tried by:** Renato, November 2026
- **AgOpenWeb:** Beta builds of November 2026
- **Processor and graphics:** MediaTek Helio G100-Ultra, Mali-G57 MC2
- **Screen:** 11 inch, 2560 × 1600
- **Map speed:** with Grid on, 13 to 28 FPS when turning, zoomed out or in 3D.
  With Grid off, the full 30 in nearly every view. Measured in the tablet's
  browser, as a second screen of a Windows tablet.
- **Ethernet:** WAVLINK USB-C to Gigabit Ethernet adapter with a 95 W charging
  port (PD in). Worked.
- **Power:** a 12 V to USB adapter

### Xiaomi Redmi Pad Pro

- **Tried by:** Renato, November 2026
- **AgOpenWeb:** Beta builds of November 2026
- **Processor and graphics:** Qualcomm Snapdragon 7s Gen 2, Adreno 710
- **Screen:** 12.1 inch, 2560 × 1600
- **Ethernet:** WAVLINK USB-C to Gigabit Ethernet adapter with a 95 W charging
  port (PD in). Worked.
- **Power:** a 12 V to USB adapter

## Windows tablets

The Windows tablets on the AgOpenGPS [Windows Tablet](/hardware/other-components/tablet/)
page are a good place to start. Add one here once you have run AgOpenWeb on it.

### Microsoft Surface Pro 4

- **Tried by:** Renato, November 2026
- **AgOpenWeb:** Beta builds of November 2026
- **Processor and graphics:** Intel Core i5-6300U, Intel HD Graphics 520
- **Memory:** 4 GB
- **Screen:** 12.3 inch, 2736 × 1824
- **Map speed:** 15 to 30 FPS, with Grid on or off. The screen has many pixels
  for these graphics.
- **Ethernet:** TP-Link UE306 (USB 3.0, ASIX AX88179 chip).
  Windows has the driver. Worked, with its address from the cab router (DHCP).
- **Problems:** the touch screen of one of two bought used failed after years:
  a touch that never lets go in one corner. The Surface Diagnostic Toolkit
  found it.
- **Verdict:** Works well

## Other computers

Mac, Linux, single-board computers and mini PCs.

Nothing yet. Be the first.
