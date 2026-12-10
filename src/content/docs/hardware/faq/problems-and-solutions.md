---
title: 'Problems and solutions'
description: Where to look when something does not work, from the GPS and the corrections to the modules, the steering, the sections, U-turns and the screen.
sidebar:
  order: 14
---

Find what you see below. Each line says what to check first and links to the
page that explains it.

## GPS

- **"GPS data lost" over the map.** No position is arriving. See
  [GPS data lost](/hardware/faq/is-agio-running-agio/).
- **The status bar says No Fix.** The receiver is talking but has no position
  yet. Make sure the antennas are outside with a clear view of the sky, and
  give it a minute.
- **The heading is wrong with two antennas.** See
  [If the heading offset is wrong](/software/connect/gps-receivers/#if-the-heading-offset-is-wrong).

## RTK corrections

- **The NTRIP line shows a problem**, such as **Login refused** or **Mount
  point not found**. See
  [What the status says](/software/connect/ntrip/#what-the-status-says).
- **Corrections arrive, but the fix stays at Float or lower.** See
  [Corrections arrive but there is no RTK](/software/connect/ntrip/#corrections-arrive-but-there-is-no-rtk).

## Modules

- **A module's dot stays red in Network IO.** Check its power and its Ethernet
  cable, then see
  [When a module stays red](/software/connect/network-io/#when-a-module-stays-red).
- **Scan for Modules finds it, but the dot stays red.** The module and the
  computer are on different subnets. See
  [Subnet](/software/connect/network-io/#subnet).
- **A module you never fitted shows red.** Untick it in
  [Network IO](/software/connect/network-io/#modules).

## Steering

- **AutoSteer will not switch on, or goes off by itself.** AgOpenWeb says why
  in a message. See
  [AutoSteer will not engage, or goes off](/software/autosteer-off/).
- **The wheels turn the wrong way.** Run the
  [Steer Wizard](/software/setup/steer-wizard/), and check **Invert WAS** and
  **Invert motor**.
- **The tractor weaves, or is slow to come back to the line.** See
  [Where to start when tuning](/software/setup/autosteer/#where-to-start-when-tuning).
- **The tractor runs a steady distance to one side of the line.** This is not a
  tuning problem. Run [Smart WAS](/software/setup/smart-was/), and check the
  [antenna offset](/software/setup/vehicle/#antenna).

## Sections

- **A section shows on the map, but no valve opens.** See
  [When a section shows but no valve opens](/software/section-control/#when-a-section-shows-but-no-valve-opens).
- **The product starts late or runs on at the edges.** See
  [Timing and the painted map](/software/section-control/#timing-and-the-painted-map).

## U-turns

- **No U-turn at the end of the pass.** AgOpenWeb says why near the bottom of
  the map. See [When no turn is made](/software/u-turns/#when-no-turn-is-made).
- **The turn arrows say "Too fast".** With **Manual turns** on, they work only
  below the speed set in
  [Speed limits](/software/setup/autosteer/#speed-limits).

## The screen

- **The window stays blank, or the app does not start.** See
  [Troubleshooting](/software/install/troubleshooting/).
- **A tablet cannot open the screen.** See
  [A tablet cannot reach the address](/software/install/troubleshooting/#a-tablet-cannot-reach-httpaddress5174).
- **"No connection to AgOpenWeb".** The screen has lost the computer that runs
  AgOpenWeb. It reconnects by itself within a few seconds if AgOpenWeb is still
  running. See
  [Troubleshooting](/software/install/troubleshooting/#the-screen-says-no-connection-to-agopenweb).
- **The map trails behind the tractor.** The tablet is slow. See
  [Map speed](/software/tablets-people-have-tried/#map-speed): **Grid** costs
  the most, and a lower **Quality** in
  [Screen & Alerts](/software/screen-and-alerts/) helps too.

## Hardware

- **U-Center cannot update or configure the F9P.** See the
  [common mistakes](/hardware/boards/configuring-boards/configuring-the-zed-f9p/#common-mistakes).

## Still stuck?

Make a [bug report](/software/charts-logs-bug-reports/#bug-report) at the
moment it happens, then ask for help: see
[Help! I need to speak to someone!](/hardware/faq/help-i-need-to-speak-to-someone/).
