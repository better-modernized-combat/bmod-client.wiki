## Overview

The easiest way to write in patrol paths is to make use of a tool created by Adoxa called 'Tracks'. Tracks effectively draws patrol zones between defined coordinates, and populates each zone with the contents you've defined in the template.

A tracks patrol template file looks something like this:

```ini
[Settings]
system = Li03

[Path]
name = fc_x_grp_convoy_smugglers_0, 0
pos = -12517, 0, -61475
pos = -38841, 0, -50183
pos = -66586, 0, -47481
pos = -71009, 0, -8447
pos = -70460.0642587663, 40, 2450.70551555423
pos = -62388, 0, 24067
pos = -52233, 0, 61510
pos = -29549.4150553385, 0, 71022.4199880231
usage = patrol
density = 2
repop_time = 10
max_battle_size = 4
relief_time = 30
mission_eligible = true
encounter = bm_patrol_scouts, 2, 1
faction = fc_x_grp, 1
```

For BMOD, the templates we use to generate patrols are located in `mod-assets\PATROLS\`. To generate the inis for this patrol path, we would run the following command from the root of the bmod-client repository: `.\build-tools\tracks.exe .\mod-assets\PATROLS\li03_fc_x_grp_scout_sorties.ini`.

This will generate a file containing the patrol zones appended with `-fl`, that can then be pasted into the system file. File order matters for spawning zones, and in Li03.ini, there are two specific comments patrols should sit between: `PATROL PATHS` and `END PATROL PATHS`. Your `-fl.ini` file's contents should go somewhere between these.

When creating patrols, remember the following:
* The start and end coordinate **must** be within 0-2km of a jump gate, jump hole or base that the factions in the patrols are able to dock with. Creating patrols that do not follow this rule will result in hard-to-diagnose crashes. A patrol can loop around and start and end at the same base.
* Patrols should not reference area encounters! You need patrol encounters with two specific parameters: `behavior = patrol_path` and `arrival = cruise`. Other values in these fields will cause crashes.
* When referencing an encounter, you need to ensure that it has `[EncounterParameters]` defined at the top of the file.

In order to make patrols intercept tradelanes, you need to do the following:

* Ensure your patrol has a `tradelane_attack` value defined. This is the percentage chance between 0 and 100 that the tradelane will be intercepted when used.
* Have your patrol intersect a tradelane zone. There are three of these in Colorado: `Zone_Li03_Tradelane_3` `Zone_Li03_Tradelane_7` and `Zone_Li03_Tradelane_11`

Interception mechanics are not fully understood, so there may be some undocumented strangeness here. There appears to be a hard cooldown between interceptions that can happen on a lane. It's yet not clear if this is per-lane or per patrol path.