---
title: Coming from AgOpenGPS
description: Bring your fields, vehicles, tools and NTRIP login from AgOpenGPS into AgOpenWeb, what to check before the first drive, and what works differently.
sidebar:
  order: 3
---

AgOpenWeb can take over your fields, your vehicle and tool profiles and your
NTRIP login from AgOpenGPS. Your hardware stays as it is: the same boards, the
same steering, the same GPS receiver.

It reads copies of the files and never touches the AgOpenGPS folder, so
AgOpenGPS can stay installed and keeps working. Run only one of the two at a
time: both talk to the modules on the same network ports.

## Before you start

- **AgOpenGPS 6.8.2 or newer.** The profiles are read in the layout AgOpenGPS
  has used since 6.8.2 (the `VehicleProfiles` and `ToolProfiles` folders). On
  an older version, update AgOpenGPS first and start it once, so that it
  converts its own profiles.
- **Modules on an Ethernet cable.** AgOpenWeb opens no USB or serial ports, so
  a module that reached AgIO over USB needs to be on the network instead. See
  [What you need](/software/what-you-need/#an-ethernet-cable-to-the-modules).
  A GPS receiver plugged into the computer by USB needs a small bridge
  program: see
  [A receiver on USB](/software/connect/gps-receivers/#a-receiver-on-usb).
- **A receiver that sends 10 positions a second.** This is the AgOpenGPS
  standard, and the one AgOpenWeb is made for.
- **AgOpenWeb installed and started once**, so that it has made its data
  folder: see [Install](/software/install/).

## Copy the folders

1. Close AgOpenWeb. On Android, press **Back** on the guidance screen and
   choose **Exit**.
2. Open `Documents/AgOpenGPS` and copy these five folders into AgOpenWeb's
   data folder:

   | Folder            | What it holds                                 |
   | ----------------- | --------------------------------------------- |
   | `Fields`          | Your fields                                   |
   | `VehicleProfiles` | Your tractors                                 |
   | `ToolProfiles`    | Your implements                               |
   | `Environment`     | The U-turn, tram and GPS settings             |
   | `AgIO`            | The NTRIP caster and login you set up in AgIO |

3. Start AgOpenWeb.

Copy the folders themselves, with their names, so that they sit beside each
other in the data folder. If AgOpenWeb already has a `Fields` folder, let the
copy merge into it.

### Where the data folder is

| Device               | Folder                                                                           |
| -------------------- | -------------------------------------------------------------------------------- |
| Windows, macOS       | `AgOpenWeb` in your **Documents** folder                                         |
| Linux, with a window | `AgOpenWeb` in your **Documents** folder, or in your home folder                 |
| Linux daemon         | `/home/agopenweb/AgOpenWeb/`                                                     |
| Android              | `Android/data/com.agopenweb.android/files/AgOpenWeb` on the tablet's own storage |

The full list, and how to check which folder your copy uses, is on
[Back up, or move to another tablet](/software/install/back-up-and-move/#where-the-folder-is).

**Android.** Connect the tablet to the computer that has AgOpenGPS with a USB
cable, choose **File transfer** on the tablet, and copy the folders into
`Android/data/com.agopenweb.android/files/AgOpenWeb` from the computer. Many
tablets do not let their own file manager open `Android/data`.

**Linux daemon.** Copy the folders to the device, move them into
`/home/agopenweb/AgOpenWeb/`, and give them to the daemon's user before you
start it again:

```bash
sudo systemctl stop agopenweb
sudo cp -r Fields VehicleProfiles ToolProfiles Environment AgIO /home/agopenweb/AgOpenWeb/
sudo chown -R agopenweb:agopenweb /home/agopenweb/AgOpenWeb
sudo systemctl start agopenweb
```

## What is converted

The profiles and the NTRIP login are converted when AgOpenWeb starts. A field
is converted the first time you open it.

| From AgOpenGPS      | Becomes in AgOpenWeb                       |
| ------------------- | ------------------------------------------ |
| Each tractor        | A vehicle profile                          |
| Each implement      | A tool profile                             |
| AgIO's NTRIP caster | An NTRIP profile, with its login           |
| Each field          | A field, and a job if it had a worked area |

### With each tractor

- Its measurements: wheelbase, track width, maximum steer angle, and the
  antenna's height, pivot distance and offset.
- The steering: Pure Pursuit or Stanley and their gains, the steering gain,
  the PWM limits, counts per degree, Ackermann, the wheel angle sensor's zero,
  the speed limits, the dead zone, and the hardware choices of the steer module
  (inverted sensor, motor or relays, the motor driver, the steer switch, the
  turn, pressure or current sensor).
- GPS and roll: single or dual antenna and its heading offset, the fusion
  weight, reverse detection, the roll zero, filter and invert, and the RTK
  alarm.

### With each implement

- Its kind (fixed, front, trailing, TBT), width, overlap, offset and hitch
  lengths.
- Its sections or zones and their widths, the look-ahead and turn-off times,
  and the work and steer switches.
- The machine module: the relay pins, the hydraulic lift and the four user
  values.
- The U-turn radius, the distance from the boundary and the extension, and
  the tram width and passes.

### With each field

- The boundary and its obstacles, the headland and the headland lines.
- The AB lines and curves, the contours and the recorded paths.
- The flags, the background picture and the elevation log.
- The worked area AgOpenGPS had saved for the field. AgOpenWeb keeps worked
  area in [jobs](/software/fields-and-boundaries/#fields-and-jobs), so it
  arrives as one job whose name starts with `imported`.

Tram lines are not copied. AgOpenWeb draws them again from the tram settings.

The copied AgOpenGPS files are deleted from AgOpenWeb's folder once they are
converted, so a profile you delete later does not come back. The originals in
`Documents/AgOpenGPS` are untouched.

:::note[If a profile did not appear]
A profile AgOpenWeb already has under the same name is left as it is, and the
AgOpenGPS file of that name is not read. The
[Log Viewer](/software/charts-logs-bug-reports/#log-viewer) lists what was
imported and what was left out: look for **AgOpenGPS profiles**.
:::

## What is not brought across

Set these up again in AgOpenWeb:

- **The vehicle and tool in use.** See the first check below.
- **The network settings of AgIO.** The modules and the computer must be on
  the same subnet, as before: see
  [Network IO](/software/connect/network-io/#subnet).
- **Hotkeys**, and the look of the screen: colours, day and night mode, which
  buttons are shown, the sounds. See
  [Language, app settings and hotkeys](/software/app-settings/) and
  [Screen and alerts](/software/screen-and-alerts/).
- **The language.** Units (metric or imperial) do come across.

## Check before the first drive

The settings were converted, signs and units included, but they steer your
tractor. Go through these once, in the yard.

1. **The vehicle and tool in use.** AgOpenWeb picks the tractor and the
   implement whose files were saved last. AgOpenGPS keeps its own choice
   somewhere a copy does not bring, and a copy that does not keep the files'
   dates can make a different pair the newest. Open **Vehicle & Tool** and
   check both: see [Profiles](/software/setup/profiles/).
2. **The antenna.** Open the [Vehicle](/software/setup/vehicle/#antenna) page
   and check the offset is on the side the antenna really is, **Left** or
   **Right**, and that the height and pivot distance are yours.
3. **The hitch.** AgOpenGPS keeps one hitch length with each implement.
   AgOpenWeb keeps the tractor's hitch points with the
   [tractor](/software/setup/vehicle/#hitch) and the implement's own length
   with the [tool](/software/setup/tool/#hitch), so that a tool works behind
   any tractor. The import works both out so that the tool sits where
   AgOpenGPS had it. Look at the tool on the map: it should be as far behind
   (or ahead of) the tractor as before.
4. **The sections.** Check the number of sections and the total width on the
   [Tool](/software/setup/tool/#sections) page.
5. **The modules.** [Network IO](/software/connect/network-io/) should show
   each module green, and [System Data](/software/connect/system-data/) a
   position arriving 10 times a second.
6. **NTRIP.** The imported profile becomes the default, and connects by
   itself, only if NTRIP was switched on in AgIO. The caster AgIO ships with
   (`NTRIP.itsware.net`, never set up) is not imported. See
   [RTK corrections](/software/connect/ntrip/).
7. **The steering.** With the tractor stopped and everyone clear of the
   steering wheel, use **Free Drive** in
   [Test Mode](/software/setup/autosteer/#test-mode): the wheels should turn
   the way you ask, and **Actual Steer Angle** should follow. Then engage
   AutoSteer on a line at walking speed before you work with it.

If the steering was never quite right in AgOpenGPS, the
[Steer Wizard](/software/setup/steer-wizard/) sets it up from the start.

## What works differently

Most buttons and settings carry the names you know and behave the same way.
These do not:

- **There is no AgIO.** The host does its work. The modules, the subnet and
  NTRIP are under [Network IO](/software/connect/network-io/).
- **The screen is a web page.** A second tablet can show it, and only one
  screen is in control at a time: see
  [Using a second screen](/software/install/second-screen/).
- **Worked area belongs to a job.** A field holds any number of jobs, each
  with its own worked area, so a new piece of work starts clean without
  deleting the last one. See
  [Fields and jobs](/software/fields-and-boundaries/#fields-and-jobs).
- **U-turns are planned differently.** AgOpenWeb works out each turn from the
  shape of the field and the machine. The turn style and the smoothing you set
  in AgOpenGPS are not used, and the extension is now the straight run a pass
  must have for a turn to land on it. Your radius and distance from the
  boundary are kept. Read [U-turns](/software/u-turns/) before the first
  headland.
- **A boundary can be hard.** Mark a fence, wall or ditch as hard and the turn
  keeps the whole tool away from it, not only the tractor. AgOpenGPS has no
  such setting, so every imported boundary starts soft, as it was. See
  [Soft and hard boundaries](/software/u-turns/#soft-and-hard-boundaries).
- **Modules by cable only, no serial ports.** See
  [What you need](/software/what-you-need/#an-ethernet-cable-to-the-modules).

## Going back

AgOpenWeb never writes AgOpenGPS files. A field or profile changed in
AgOpenWeb does not change in AgOpenGPS, and there is no export back. Your
AgOpenGPS folder is as you left it, so you can close AgOpenWeb and start
AgOpenGPS again at any time.
