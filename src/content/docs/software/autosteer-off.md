---
title: AutoSteer will not engage, or goes off
description: What each AutoSteer message means, and what to do when AutoSteer will not switch on or switches itself off.
sidebar:
  order: 12
---

AgOpenWeb always says why. When AutoSteer will not switch on, or switches
itself off, a message near the bottom of the map gives the reason, and the
AutoSteer-off sound plays.

Missed the message? Open the **Log Viewer** (File menu or **Tools**). Every
time AutoSteer goes off, the log has a line starting `[AutoSteer] Off:` with
the reason. A [bug report](/software/charts-logs-bug-reports/#bug-report)
keeps those lines too.

## The AutoSteer button

The last of the guidance switches on the right shows the state by its
picture:

| Button       | Meaning                                                                                                       |
| ------------ | ------------------------------------------------------------------------------------------------------------- |
| Grey         | No guidance line is active, so there is nothing to steer to. Choose a line, or switch on Contour              |
| Off          | Ready. Tap it, press **A**, or use the steer switch or button on the steer module                             |
| On           | AutoSteer is steering                                                                                         |
| Flashing red | AgOpenWeb asks to steer, but the steer module says it is not steering: see [below](#the-steer-module-stopped) |

On an observer's screen the button is locked. Only the screen in control can
switch AutoSteer on: see
[Using a second screen](/software/install/second-screen/#one-screen-is-in-control).

## When it will not switch on

The message starts with **AutoSteer not available**, and says what is
missing:

| Message ends with                                                 | What to do                                                                                                                                                                               |
| ----------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| no active track                                                   | Choose a guidance line in the field bar, or switch on Contour. See [Guidance lines](/software/guidance-lines/)                                                                           |
| set the wheelbase in Vehicle settings                             | The wheelbase is 0 or missing. See [Vehicle](/software/setup/vehicle/)                                                                                                                   |
| set the antenna position in Vehicle settings                      | The antenna height, distance from the axle or offset is missing                                                                                                                          |
| the overlap must be less than the implement width (Tool settings) | With that overlap every pass would be on the same line. See [Tool](/software/setup/tool/)                                                                                                |
| the min steer speed must be below the max (AutoSteer settings)    | Fix **Min steer speed** and **Max steer speed** in [AutoSteer settings](/software/setup/autosteer/#speed-limits)                                                                         |
| the dual antenna heading is …° off the direction of travel        | The dual antenna's **Heading offset** does not match how the antennas are mounted. See [If the heading offset is wrong](/software/connect/gps-receivers/#if-the-heading-offset-is-wrong) |
| the dual antenna reads reversing                                  | Drive forwards. If you already are, the **Heading offset** is 180° out                                                                                                                   |

**AutoSteer is off while the steer wizard is open** means what it says: the
[Steer Wizard](/software/setup/steer-wizard/) moves the steering itself, so
close it first.

## When it goes off by itself

### Speed

| Message                                             | Why                                                           |
| --------------------------------------------------- | ------------------------------------------------------------- |
| AutoSteer disengaged - above maximum steering speed | You went faster than **Max steer speed**. It goes off at once |
| AutoSteer disengaged - below minimum steering speed | You were slower than **Min steer speed** for 8 seconds        |

The 8 seconds let you switch AutoSteer on standing still and then pull away.
A limit set to 0 is not used. The simulator has no speed limits. Both limits
are in [AutoSteer settings, Speed limits](/software/setup/autosteer/#speed-limits).

### GPS

- **GPS data lost**, over the map: no position has arrived for 2 seconds.
  AutoSteer and the sections go off. See
  [GPS data lost](/hardware/faq/is-agio-running-agio/).
- **AutoSteer off: no GPS/guidance update for over 1 s**: AutoSteer was on,
  but no new position reached the steering for a second. Look for a loose GPS
  cable or a receiver that stalls.
- **AutoSteer disengaged - RTK fix lost**: the fix dropped out of RTK fixed
  (float counts as lost). This happens only when **RTK lost alarm** and
  **Alarm stops AutoSteer** are both on, in
  [Vehicle, the GPS tab](/software/setup/vehicle/#rtk).
- **AutoSteer disengaged - the dual antenna heading is …° off the direction of
  travel**: as above, the **Heading offset** is wrong.
- **GPS far from field**: a position more than 10 km from the open field.
  AutoSteer goes off and AgOpenWeb asks whether to close the field.

### The steer module stopped

The steer module can stop steering by itself: its steer switch or button, or a
kickout when you take the wheel.

- **AutoSteer off: steer module stopped steering (switch, button or
  kickout)**. When a pressure or current sensor is in use, the message adds
  its reading and trip point.
- **AutoSteer off: pressure sensor …% reached the trip point** (or current
  sensor): you turned the wheel, or the trip point is too low for this
  tractor. See [Turn sensors](/software/setup/autosteer/#turn-sensors).

A pressure or current sensor switched on in **Turn sensors** always switches
AutoSteer off at its trip point. For the module's own stop, it depends on
**Steer switch / button** in the AutoSteer settings, Hardware tab:

- **Switch** or **Button**: AutoSteer goes off in AgOpenWeb too.
- **None**: AutoSteer stays on in AgOpenWeb, and its button flashes red until
  the module steers again.

**AutoSteer off: steering runaway** means the wheels turned away from the
angle AgOpenWeb asked for, instead of towards it. The motor or the steering
sensor (WAS) is the wrong way round. Run the
[Steer Wizard](/software/setup/steer-wizard/) and check **Invert motor** and
**Invert WAS**.

### Things you did

AutoSteer goes off, so that you switch it on again on purpose, when:

| Message                                                                             | Because                                                                   |
| ----------------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| AutoSteer off: vehicle settings changed, or implement, GPS or roll settings changed | A setting the steering uses changed while AutoSteer was on                |
| Guidance stopped: track changed                                                     | You chose another guidance line                                           |
| Guidance stopped: '…' is hidden, or '…' was deleted                                 | The active line was hidden or deleted                                     |
| Guidance stopped - contour off                                                      | You switched Contour off while it was steering                            |
| AutoSteer disengaged - past end of curve                                            | The end of an open curve, with no U-turn to take over                     |
| AutoSteer off: recorded path started, or stopped                                    | A [recorded path](/software/more-field-tools/) started or stopped playing |
| AutoSteer disengaged - end of the recorded path                                     | The recorded path has ended                                               |
| AutoSteer disengaged for the steer wizard                                           | You opened the Steer Wizard                                               |
| AutoSteer off: simulator turned on, or turned off                                   | The position now comes from somewhere else                                |

Closing the field also switches AutoSteer off.

### The screen in control went away

If the screen in control stops answering for 1.5 seconds (the tablet went to
sleep, or the Wi-Fi dropped), AutoSteer and the sections go off. The next
screen to take control is told when and why. See
[When the operator's screen goes away](/software/install/second-screen/#when-the-operators-screen-goes-away).

## What does not switch it off

- **Leaving the field.** AutoSteer stays on outside the boundary, as in
  AgOpenGPS. The boundary turns red, and the
  [machine module](/software/setup/machine-module/) can act on it.
- **Reversing.** With **Steer in reverse** off, the steering pauses while you
  back up, and AutoSteer is still on when you drive forwards again.
- **A pass with no line where you are.** AutoSteer stays on and holds the
  wheels straight until there is a line again.
