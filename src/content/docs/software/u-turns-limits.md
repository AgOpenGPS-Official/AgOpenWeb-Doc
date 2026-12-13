---
title: 'U-turns: the limits'
description: What automatic U-turns do well, which field shapes are beyond them, how often to expect a turn by hand, and what you can do about it.
sidebar:
  label: U-turn limits
  order: 9
---

Automatic U-turns do not work every field. On a field with plain ends they
make nearly every turn. On a field with necks, bays and slivers they refuse
some turns, and on a few fields they refuse so many that turning by hand is
the better way to work it. This page says where those limits are, so that you
know what to expect before you drive.

How the turns work and their settings: see [U-turns](/software/u-turns/).

## In short

- A turn is made only where a turn of your radius fits inside the turn line
  and the next pass has room to land on: the **Extension** setting, 20 m as
  installed.
- Where it does not fit, **no turn is made, and AgOpenWeb tells you why**
  before you reach the end of the pass. You turn by hand, pick up the next
  pass with AutoSteer, and the automatic turns carry on from there.
- A refused turn is the limit being reported. It is not a fault.
- Some ground is not worth working with automatic turns at all. That is your
  decision, as it is when you drive by hand.

:::caution[A refused turn means you drive]
When no turn is planned, AutoSteer keeps steering along the pass. It does not
stop at the turn line, the boundary or an obstacle. Take over before the end
of the pass.
:::

## What makes a field hard

A U-turn needs room in two places: room to get round, and room on the next
pass to settle before work starts again. Every hard field is short of one or
the other.

| The field has                             | Why the turn is refused                                                                                                                         |
| ----------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| Short passes: a corner, a point, a sliver | The next pass is shorter inside the turn line at this end than the **Extension**, so AutoSteer cannot settle on it                              |
| A neck                                    | The passes through it are cut into two stretches. Getting from one part of the field to the other takes a long turn through the neck, or none   |
| A bay off a side or an end                | The passes in the bay end inside the field. The turn out of the bay has to go round a corner of the boundary                                    |
| An obstacle near the boundary             | The gap between them may be narrower than the turn, and a pass that ends at the obstacle may have no room to turn there                         |
| A pass that runs along the boundary       | The next pass is closer to the boundary than **Distance from boundary** allows                                                                  |
| A wide tool on a hard boundary            | The tool's end has to stay **Distance from boundary** off the fence all the way round, so the turn needs far more room than the tractor does    |
| Ends at an angle to the passes            | Each pass ends before or after the one beside it, so the turn has to run along the turn line to reach it, and needs that much more of the field |

A field can have several of these at once. A boundary drawn round two pieces
of ground joined by a narrow strip is a neck, two sets of short passes and a
sliver, all in one field.

## What to expect

The table shows how many turns in every 100 end as a turn by hand, for six
field shapes and for five real fields with irregular boundaries, at the
settings a new tool starts with (2 m from the boundary).

| Field shape                         | 6 m tool, radius 6 m | 12 m tool, radius 8 m | 36 m tool, radius 10 m |
| ----------------------------------- | -------------------- | --------------------- | ---------------------- |
| Rounded, no corners to speak of     | 2                    | 3                     | 9                      |
| Slanted ends                        | 4                    | 4                     | 12                     |
| A sharp point                       | 6                    | 8                     | 11                     |
| A bay off a side                    | 7                    | 7                     | 19                     |
| A neck                              | 7                    | 8                     | 17                     |
| A bay in an end                     | 8                    | 11                    | 24                     |
| Real fields with irregular outlines | 30                   | 43                    | 78                     |

What the figures say:

- **No shape gets every turn.** On the rounded fields, with no passes skipped,
  about half the drives finished without one turn by hand, and the others
  needed one or two. With a pass skipped at each turn, every drive needed at
  least one.
- **A wider tool is refused more often per turn, but turns less often.** A
  36 m boom makes few turns in a field, so one refused turn is a large share
  of them. Counted per field, the wide tools needed fewer turns by hand than
  the narrow ones.
- **The irregular real fields are in a different class.** With a 6 m tool,
  three turns in ten were by hand. With a 36 m boom, nearly eight in ten: on
  those fields a wide tool is turned by hand, with the automatic turn as the
  exception.
- **A hard boundary costs a little more.** Over all the shapes, 12 turns in
  100 were by hand on a hard boundary and 11 on a soft one.

:::note[Where the figures come from]
The figures are counted, not estimated: 2,307 simulated drives over 59 fields
(54 made for the purpose in the six shapes above, a third of them with
obstacles, and 5 real ones), each worked from one side to the other, with and
without passes skipped, on soft and on hard boundaries.

**It is a simulation.** The tractor follows the turn exactly. There is no
wheel slip, no slope and no implement swinging wide. On real ground a turn
that fits on the screen can still be one you would rather make yourself.

**They are the planner's figures.** They were counted with the turn planner
that makes the U-turns in AgOpenWeb, over all the fields in one run, not in
the app on a tractor.
:::

## What you can do

**Settings.** Each of these gives the turn more room. Radius, Distance from
boundary and Extension are on the
[U-Turn tab](/software/u-turns/#the-u-turn-settings); hard or soft is set on
the boundary.

- **Radius**: use the smallest radius your tractor and tool follow well. A
  smaller turn fits in less room.
- **Distance from boundary**: every metre here is a metre less for the turn
  and for the next pass to land on. Enter the gap you need and no more. On a
  hard boundary the tool's overhang is already counted.
- **Extension**: the straight run the next pass must have for the turn to
  land on it. Shorter lets turns land on short passes in corners and points.
  Keep it long enough for your tractor and tool to come straight on the pass
  at working speed.
- **Hard boundary**: mark a boundary hard only where the tool must stay off
  it, such as a fence or a ditch. Where the tool may swing over the edge,
  leave it soft.

**The field.**

- **Choose the line.** Passes that meet the ends squarely turn best, and long
  passes turn better than short ones. On a field with a bay, try a line that
  runs along the bay.
- **Leave ground out.** A sliver beyond a neck that you would not bother with
  by hand is not worth an automatic turn either. Record the boundary without
  it.
- **Make two fields of one.** Two pieces of ground joined by a neck work
  better as two fields, each with its own boundary and its own line.
- **Work round the edge yourself.** Passes round the edge of the field take
  in the corners and the short ends that the turns cannot reach.

**While you drive.**

- Watch the indicator at the upper right of the map. **Orange** means no turn
  is planned at this end, and the message near the bottom of the map says why.
  See [When no turn is made](/software/u-turns/#when-no-turn-is-made).
- After a turn by hand, pick up the pass you chose with AutoSteer. The next
  automatic turn is planned from there.

## What AgOpenWeb will not do

- **It will not find a turn for every boundary.** Some fields are beyond the
  limits, and no setting changes that.
- **It will not make a turn it cannot finish inside the turn line**, or one
  that takes the tool past a hard boundary, to save you a turn by hand.
- **It will not choose which parts of a field are worth working.** It sees one
  boundary and the passes inside it. A sliver counts the same as the main part
  of the field until you leave it out.
- **It will not always hand back before the worked ground.** A turn ends where
  it lands on the next pass. Where the boundary meets the passes at a slant or
  steps in, the turn has to leave its pass early and land further along the
  next one, which can be inside the worked ground. The tool is then still
  coming onto its line for the first few metres of the pass, and those metres
  may show a small gap or overlap against the pass beside them. A tool set to
  one side or trailed shows it most. In our test drives this was one or two
  turns in a field.
- **It will not stop the tractor.** Not at a refused turn, and not at an
  obstacle.

## A limit, or a fault?

If a turn is refused and the message gives a reason from the table above, the
field is past the limit at that end. Change a setting, or turn by hand.

Report it as a fault when:

- a turn is made that leaves the turn line, or takes the tool past a hard
  boundary or into an obstacle;
- a turn is refused on an end where there is plainly room: long passes, square
  to the boundary, nothing in the way;
- the automatic turns do not carry on after a turn by hand.

A small gap or overlap in the first metres of a pass, at a slanted or stepped
end, is the limit described above and not a fault.

Use **Bug Report Dump** in the File menu just after it happens, and say which
end of which pass. See
[Bug reports](/software/charts-logs-bug-reports/#bug-report).
