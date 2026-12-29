# HuntPad

<img src="https://raw.githubusercontent.com/konvarec/HuntPadCustomRepo/main/images/huntpad-v2.png" alt="HuntPad icon" width="128">

HuntPad is an FFXIV / Dalamud companion for hunt activity. Open it with `/huntpad`.

Current release **0.4.2.45** for Dalamud API 15. If other enemies remain in combat after a confirmed B-rank kill, HuntPad stops attacking and moves away on foot. Once combat ends and movement stops, automatic identification resumes in the same area. The 15-second respawn timer still starts at the kill. Automatic scouting now shows ON or OFF and clears the previous status on start. Cooperative series follow the leader's list mode. Append areas to an instant list during a run, or skip the current or an upcoming area in the auto-list. Continuous scouting skips an area after 10 active minutes without progress when two or three S-rank candidates remain. Disable this option under scouting settings. The leader controls group skips. Update all cooperating HuntPad clients before use. The map and compact window show last A-rank sightings from the current S-rank cycle only. Older sightings without a cycle stay hidden until the next observation. After a KO during automated scouting, HuntPad requests a home point return. Continuous scouting skips the affected area after confirming revival at home. The auto-list shows S-rank point progress and skips identified areas. Copy its remaining entries to the instant list to edit their order. Auto-list ranks weather- and moon-dependent marks by their next eligible spawn time and shows the countdown. Scouting eligibility still ends when the base respawn timer opens. Initial setup shows loaded plugin versions, shared observations, and player pause lists. Map and notification preferences have their own tab. Participants wait at their own B kills for 15 seconds and check for a nearby respawn. Scouts assigned two eligible B species prioritize the other species after two consecutive kills of the same one.

## Features

- Display nearby players, mobs, and FATEs on a map
- Show risky-mob spawn candidates and record observed spawn points
- Automatically fit the map to the hunt area's spawn points
- Count S-rank trigger progress
- Notify on unobserved spawns and check risky-mob respawn-time data
- Narrow down the next S-rank spawn location with automatic B-rank hunting
- Coordinate B-rank kills and patrol assignments in the same area with HuntVoidWatcher 0.7.1.0 or later.
- Patrol the current area without attacking, on an interval of 10–720 minutes
- Receive shared A- and B-rank spawn observations from HuntVoidWatcher 0.7.0.0 or later

## Installation

1. Open Dalamud Settings and go to **Experimental**.
2. Add this URL under **Custom Plugin Repositories**:

   ```text
   https://raw.githubusercontent.com/konvarec/HuntPadCustomRepo/main/pluginmaster.json
   ```

3. Reopen the Plugin Installer and install **HuntPad**.
4. Enter the distribution access key on first launch, then open the map with `/huntpad`.

The access key is shared with Observer (HuntVoidWatcher). Do not post it in this repository or in Issues.

## Quick Start

- Open the map: `/huntpad`
- Open **表示切替** on the map for the **●**, **◎**, **視野**, **A日時**, and **#** display toggles
- Open automatic identification (**自動特定**), single patrol (**1回巡回**), and recurring patrol (**定期巡回**) with `/huntpad scout`. All three modes require vnavmesh and Wrath Combo. Both patrol modes require a flying mount and Wrath Combo's automatic combat set to OFF.
- To use Web map reports in HuntPad, enable shared spawn points and install HuntVoidWatcher 0.7.0.2 or later.
- Fit the map to spawn points: enable **Auto-fit map to hunt spawn points** under **表示・通知 → 地図の表示**
- Inspect spawn records: use **Copy POP record diagnostics** under **表示・通知 → 診断**

## Moving from 0.1.0.19 or Earlier

HuntPad 0.2.0.0 and later use a new internal identity. Disable the older plugin, refresh the Plugin Installer, and install HuntPad as a new plugin. Do not enable both versions at the same time.

On first launch only, if `HuntPad.json` does not yet exist, HuntPad imports your previous spawn records, settings, and access state. The previous settings file is kept as a backup.

## Repository Contents

- `pluginmaster.json`: repository index
- `HuntPad/<version>/latest.zip`: plugin package
- `images/huntpad-v2.png`: Plugin Installer icon

This repository contains no source code, logs, or access keys.
