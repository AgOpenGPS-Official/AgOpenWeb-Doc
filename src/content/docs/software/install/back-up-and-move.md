---
title: Back up, or move to another tablet
description: Where AgOpenWeb keeps your fields, profiles and settings, how to copy them somewhere safe, and how to take them to a new tablet.
sidebar:
  order: 7
---

Everything you set up in AgOpenWeb is in one folder, apart from the program:
your fields with all their jobs, your vehicle and tool profiles, your NTRIP
logins and the app's settings. Copy that folder and you have all of it.

## Where the folder is

| Device               | Folder                                                                                           |
| -------------------- | ------------------------------------------------------------------------------------------------ |
| Windows, macOS       | `AgOpenWeb` in your **Documents** folder                                                         |
| Linux, with a window | `AgOpenWeb` in your **Documents** folder, or in your home folder if you have no Documents folder |
| Windows Service      | `C:\Windows\System32\config\systemprofile\Documents\AgOpenWeb`                                   |
| Linux daemon         | `/home/agopenweb/AgOpenWeb/`                                                                     |
| Android              | `Android/data/com.agopenweb.android/files/AgOpenWeb` on the tablet's own storage                 |

To be sure, open the **File menu**, **App Settings**: **App Directories**
shows the folders this copy of AgOpenWeb uses. See
[App Settings](/software/app-settings/#app-settings).

## What is in it

| Folder or file                      | What it holds                                                                     |
| ----------------------------------- | --------------------------------------------------------------------------------- |
| `Fields`                            | One folder per field: its boundary, headland, guidance lines, flags and every job |
| `Vehicles`                          | One file per vehicle profile, and one with its AutoSteer settings                 |
| `Tools`                             | One file per tool profile                                                         |
| `NtripProfiles`                     | Your NTRIP casters, **with their passwords**                                      |
| `Import`                            | The KML and ISO-XML files you put there to make fields from                       |
| `BugReports`                        | The bug reports you have saved                                                    |
| `appsettings.json`, `appstate.json` | The app's own settings (with the NTRIP login in use), and where it left off       |

The `.bak` files beside them are the last good copy, kept by AgOpenWeb itself:
if a file is damaged, for example by a power cut while it was being saved,
AgOpenWeb reads the `.bak` instead. Copy them too.

## Back it up

1. Close AgOpenWeb, so that the open field and the settings are saved. On
   Android, press **Back** on the guidance screen and choose **Exit**.
2. Copy the whole `AgOpenWeb` folder to a USB stick or another computer.

Do it at the end of a season, before an update, and before you change
tablets. Keep the copy private: the NTRIP profiles and `appsettings.json` hold
your logins.

:::caution[Android]
Uninstalling the app deletes its folder, with every field in it. Copy the
folder off the tablet first. Updating the app over the old one keeps it.
:::

On Android, the folder is easiest to reach from a computer: connect the tablet
with a USB cable, choose **File transfer** on the tablet, and open
`Android/data/com.agopenweb.android/files/` from the computer. Many tablets
do not let their own file manager open `Android/data`.

## Move to another tablet

1. Install AgOpenWeb on the new tablet: see [Install](/software/install/).
2. Start it once, so that it makes its folder, then close it again.
3. Copy your backup over the new tablet's `AgOpenWeb` folder, replacing what
   is there.
4. Start AgOpenWeb. Your fields, profiles and settings are back.

To take only some fields, copy just their folders into `Fields` on the new
tablet. A field's folder holds all of its jobs.

The files are the same on every system, so a backup from a Windows tablet goes
onto an Android tablet, and the other way round.

:::note
The settings that belong to the tablet itself come across too, such as the
screen size, the units and the language. Check them on the first start.
:::
