Welcome to the mpmd_marlin_1.1.x wiki!
# mpmd_marlin_1.1.x
a fork of Marlin firmware (bugfix-1.1.x) for the Monoprice MP Mini Delta 3d printer

> **IMPORTANT** mpmd_marlin_1.1.x is a work in progress. There is a great deal of experimenting, testing, and refinement in the works. ***The firmware is largely untested -- USE AT YOUR OWN RISK!***

> [```Latest Release```](https://github.com/aegean-odyssey/mpmd_marlin_1.1.x/releases/latest)

> See the Wiki (coming soon)

## Background

It all began with my effort to understand the build process for the [Marlin4MPMD](https://github.com/mcheah/Marlin4MPMD) project. You see, I wanted to tinker with the firmware of my Monoprice MP Mini Delta 3d printer and studied the Marlin4MPMD project to learn how to proceed. During one of the many periods of confusion, self-doubts, and desperation, I turned to the [Marlin firmware](https://www.marlinfw.org) project as an alternative. Of course, there really is no substitute for actually understanding how things work, so after poring over both projects, I figured I'd developed enough understanding to attempt a "new" port of Marlin firmware for the Monoprice MP Mini Delta 3d printer.

Here is the result.

> **BTW**, the mpmd_marlin_1.1.x project would not be possible without the extensive information curated by @mcheah in the Marlin4MPMD source code and at the Marlin4MPMD GitHub repository ([mcheah/Marlin4MPMD](https://github.com/mcheah/Marlin4MPMD)).

## Highlights/ Features

The mpmd_marlin_1.1.x firmware differs from the MP Mini Delta's stock firmware and from the alternative Marlin4MPMD firmware in features and behavior. Here are a few highlights:

* derived from the Marlin firmware codebase (bugfix-1.1.x branch);
* wifi, as found in the stock Monoprice firmware, is _**NOT**_ implemented;
* two flavors, 5A limit and 10A limit firmware (similar to Marlin4MPMD);
* adds a "kill" switch function missing in the stock Monoprice firmware;
* adds arc support (G2/G3) gcodes;
* adds filament change (M600) gcode;
* adds manual progress update (M73) gcode;
* improves LCD and SD card operation (compared to Marlin4MPMD firmware);
* improves delta calibration (G33) gcode;
* modified automatic bed leveling (G29) gcode;
* most "safety" features of Marlin enabled; and
* calibrate, adjust, etc. from the SD card menu.




* *more details belong here ...*
