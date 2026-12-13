---
title: U-turns
description: Let AgOpenWeb turn the tractor at the end of each pass, set the turn's size, and keep the tool off a fence.
sidebar:
  order: 9
---

At the end of a pass AgOpenWeb can turn the tractor round onto the next pass
by itself, with AutoSteer doing the steering. You can also start a turn
yourself, at any point along the pass.

:::caution[You are still the driver]
A U-turn steers, but it does not brake, change gear or watch for people,
animals or a wet patch. Stay in the seat with your hands near the wheel, and
take over whenever the turn does not look right.
:::

## What a turn needs

- **A field with an outer boundary.** The turns are made inside it.
- **A guidance line**: an AB line or a curve. U-turns are not made on a closed
  track that goes round the field, or in contour mode.
- **AutoSteer engaged.** The turn is a path that AutoSteer follows.

## The turn line

AgOpenWeb draws a **turn line** inside the boundary, as far in as the
**Distance from boundary** setting says. A pass ends where it crosses the turn
line, and the turn is kept inside it.

A pass that crosses the turn line but stays inside the boundary, and comes back
inside the turn line after it, is not ended there. That happens past a point of
the fence with more field beyond it. The pass is driven on through that stretch
and turns at its real end. A hard boundary adds one check: see
[Soft and hard boundaries](#soft-and-hard-boundaries).

The headland plays no part in where a turn is made. It is for the sections,
the hydraulic lift and the drawing. If the headland is narrower than the turn
is deep, the turn starts before the headland line or ends after it, with the
sections still working. Widen the headland or reduce the turn radius.

## Automatic U-turns

Tap **U-Turn** on the right bar to switch them on. While they are on, an
indicator at the upper right of the map shows what comes next:

- **Green**, with a distance: a turn is planned. The arrow points the way it
  will go, and the distance is how far ahead it starts.
- **Orange**, with no distance: no turn is planned at this end of the pass.

![A planned U-turn: the green indicator at the upper right says it starts in 36 m, and the turn is drawn ahead of the tractor. The yellow arrows at the upper left start a turn by hand](./img/uturn-planned.png)

**Tap the arrow** to turn the other way. The first turn on a new line goes
towards the part of the field still to be worked, so you rarely need to.

About 20 m before the turn starts, AgOpenWeb sounds an alarm. **Screen &
Alerts**, **Alerts & Sounds**, **U-Turn** switches the sound on and off.

AutoSteer then drives the turn: out of the pass, round, and onto the next
pass, where line guidance takes over again. As soon as the turn starts, the
pass number and the highlighted line move to the pass it lands on.

A turn is driven forwards only. If you back up during a turn, the turn is
cancelled and guidance stays on the pass you were on.

Before a turn is finished AgOpenWeb already looks at the far end of the pass
it leads to. If no turn will be possible there, it tells you a whole pass
early: **No U-turn at the end of the next pass**, with the reason.

### Which pass it turns onto

Two buttons at the left of the field bar decide that.

**U-turn skip rows** is how many passes each turn jumps over. Tap it to step
from 0 to 9. At 0 the turn lands on the pass beside the one you are on.

**U-turn skip mode**:

| Mode               | What the turns do                                                                                                                                                                                      |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Normal             | Every turn jumps the same number of passes                                                                                                                                                             |
| Alternative        | The turns go out and back across the field, a long jump then one a pass shorter, so every turn is wide and every pass still gets worked                                                                |
| Skip worked tracks | Each turn goes to the next pass not yet worked, in an order planned from **U-turn skip rows**: every second pass at 0 or 1, every third at 2, and so on, working the passes in between on the way back |

AgOpenWeb keeps count of the passes that are worked: the ones the coverage
map shows as covered, and the ones driven on AutoSteer. A turn never lands on
a worked pass, and never on a pass the skip setting leaves out. If the next
pass in the order has no turn, the turn goes to the next one that has.

When nothing is left to turn onto, a message near the bottom of the map says
**End of field reached**. Short pieces of a pass in a corner or beyond a neck,
too short or too far off to turn onto, may still be unworked then: finish them
by hand.

### The shape of the turn

You do not pick a shape. For each end of a pass AgOpenWeb searches for the
shortest path the tractor can follow at the **Radius** you set, from this pass
onto the next, that stays inside the turn line and clear of the obstacles. On
a square end that is a plain loop. On a slanted end, round a corner or beside
an obstacle it is whatever fits: the turn may leave the pass early, run along
the turn line, or swing out before it comes round.

The turn ends where it lands on the next pass. From there line guidance brings
the tractor straight, as it does after any change of line.

A pass that meets an obstacle ends in front of it. The turn there goes round
the obstacle onto the rest of the same pass when there is room, and otherwise
onto the next pass.

## Manual U-turns

The two yellow arrows at the upper left of the map start a turn **now**, to
that side, onto the pass the skip setting picks. The turn starts at the
tractor, so you can turn in the middle of a field, or at an end where no
automatic turn was made.

A manual turn is searched for the same way, from where the tractor is. It
takes a moment, and the tractor drives on meanwhile. If no turn fits from
there, a message says why, for example **No U-turn: there is no room to turn
here: the tractor is too near the boundary or an obstacle**.

The arrows show only while AutoSteer is engaged. **Screen & Alerts**,
**On-Screen Buttons**, **U-Turn** hides them.

To stop a manual turn being started at speed, switch **Manual turns** on in
the AutoSteer panel's **Speed limits** tab and set **Manual turns speed**. A
tap on an arrow above that speed only shows **Too fast: slow down below**
that speed. It starts off, at 12 km/h.

## The U-Turn settings

Open **Vehicle & Tool**, **Configure Tool…**, then the **U-Turn** tab. The
settings belong to the tool profile. A change works at once. Tap **Save
Profile** to keep it.

![Tool Configuration, the U-Turn tab](./img/tool-uturn.png)

| Setting                | What it does                                                                                                                          |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| Radius                 | The radius of the turn. Too small, and the tractor cannot follow it. It is not taken from the tractor's measurements: set it yourself |
| Distance from boundary | How far in from the boundary the turn line is. See below                                                                              |
| Extension              | The straight run the next pass must have at this end for a turn to land on it. Shorter lets turns land on short passes                |
| Max Turn Length        | The longest turn AgOpenWeb will make. A turn that would be longer, round a bay or a long way along the boundary, is not made          |

A new tool starts with a radius of 8 m, 2 m from the boundary, a 20 m
extension and a longest turn of 400 m.

**U-Turn Compensation** in the AutoSteer panel's **Algorithm** tab moves the
tractor's path through the turn out or in, if it runs wide or cuts in.

## Soft and hard boundaries

The field's outer boundary is **soft** unless you say otherwise. Open **Field
Tools**, then **Boundary**. The list shows each boundary with a **Hard**
column. Tap it on the outer boundary's row to switch between **Soft** and
**Hard**.

![The boundary list: the outer boundary is soft, the obstacle is hard](./img/boundary-menu.png)

**Soft**: the turn keeps the **tractor** inside the turn line, as in
AgOpenGPS. A wide tool can swing out past it.

**Hard**: for a fence, a wall, a ditch or a row of trees. The turn keeps the
**tool** at least **Distance from boundary** away from the boundary. AgOpenWeb
follows each corner of the tool through the turn, using its width and its
**Implement length** from the [Tool page](/software/setup/tool/#hitch), and
only makes a turn on which no corner comes nearer than that. If no turn fits,
none is made, and you take over. With a wide tool, far fewer ends get a turn
at a hard boundary than at a soft one.

Beside a hard boundary, a stretch of a pass outside the turn line, as above, is
driven only where the whole machine fits inside the boundary: both ends of the
tool, and the tractor's wheels. Where it does not, the pass ends there, and the
U-turn is made before it.

A manual U-turn starts at the tractor. If no turn from there keeps the tool
off a hard boundary, it is refused.

:::tip[On a hard boundary, enter only the gap]
The tool's overhang is already counted. Enter the gap you want between the
tool and the fence, not the overhang plus the gap. Counting the overhang twice
moves turns in that would have fitted, or refuses them.
:::

## When no turn is made

AgOpenWeb says why in a message near the bottom of the map, with a sound, and
you take over at the end of the pass. The indicator at the upper right turns
orange.

Not every field can be worked with automatic turns. Which shapes are hard, and
how often to expect a turn by hand: see
[U-turns: the limits](/software/u-turns-limits/).

![No turn at this end: the indicator is orange, and the message says why](./img/uturn-none.png)

The messages you will see most:

| Message                                                                              | What it means                                                                  |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| No turn fits between here and the next pass                                          | No path at this radius stays inside the turn line and clear of the obstacles   |
| The next pass has only 15 m in the field at this end; 20 m is needed to turn onto it | The next pass is shorter here than the **Extension**                           |
| The turn would be 520 m long; Max Turn Length is 400 m                               | A turn exists, but it is longer than you allow                                 |
| The only turn onto the next pass here swings far out and back or loops over the pass | The next pass is too close for this radius. Skipping passes gives room to turn |
| There is no room to turn here: the tractor is too near the boundary or an obstacle   | A manual turn asked where none can start                                       |
| No turn was found in the time allowed                                                | The search did not finish before the tractor reached the end of the pass       |
| End of field reached                                                                 | Nothing is left to turn onto                                                   |

Each ends with **Take over manually at the end of this pass**, or **of the
next pass** when you are told early. Where one setting would have given the
end a turn, the message says so: **With no Extension a turn would fit here**,
**With half the distance from boundary a turn would fit here**, or **With a
Soft boundary a turn would fit here**.

After a turn by hand, switch AutoSteer on again on a pass that is not worked,
and the automatic turns carry on from there.

You do not need to do anything after changing a setting: the turns are planned
again at once.
