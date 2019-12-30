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


## Quick Start

* __Step 1. Install the firmware__
	* place files, firmware.bin and fcupdate.flg, in the root
	directory of the sd card
	* power up the printer -- led flashes white while programming
	* printer resets -- led is green briefly, then solid white
	* delete the file, fcupdate.flg

* __Step 2. Calibrate the printer__
	* perform the initial calibration, G33
	* create a bed leveling grid, G29 
	* adjust the probe Z offset, M851
	* save, M500

* __Step 3. Print__
	* install a (Mini Delta) printer profile in your slicing program 
	* configure the print start and end G-code in your slicing program
	* slice models, and print from the micro sd card


## Installing Firmware

* *more details belong here... for now,*

_Please see [mcheah/Marlin4MPMD](https://github.com/mcheah/Marlin4MPMD) -- the installation procedure is more or less the same._


## Calibrating the Printer

Once installed, the mpmd_marlin_1.1x firmware requires an initial calibration. 
This calibration process can be executed in two ways, with a serial terminal 
program via the USB port or directly on the printer via a micro SD card:

### via the USB port

* calibrate the machine parameters
```gcode
G33         ; automatically calibrate
M500        ; save
```

* produce a bed level (bi-linear) mesh
```gcode
M851 Z0     ; reset the probe offset
G28         ; home (w/ new probe offset)
G29         ; compute a bed level mesh
M851 Z0.6   ; set a nominal probe offset
M500        ; save
```

* adjust the z offset (machine specific)
```gcode
M851 Z0.450 ; machine specific offset
M500        ; save
```

### via the SD card

The setup_gcode folder contains a set of "command" (gcode) files that 
extend the capabilities of the printer. Place these files on the micro
SD card and use the printer's "print" function to access them.

Select print on the Mini Delta and choose the file, AUTO_CALIBRATE.gcode,
(in the folder, setup_gcode) to perform the initial calibration for the
printer. This command will calibrate the printer geometry, create a bed 
leveling grid, and save the settings to flash memory. The output that is
normally sent to the serial port during this process is captured and 
saved to a file, CALIBRAT.txt, on the micro sd card.

The initial calibration sets the "Z-height" to 0.6mm, which by design
places the nozzle above the build plate when the nozzle is moved to the
origin (X0 Y0 Z0). This offset can be adjusted with the "M851 Zn.nnn" 
M-code command and stored to the flash memory with the M500 M-code 
command. "Print" the files, M851_Znnn.gcode and M500_SAVE.gcode, 
respectively, to perform these functions.

_**to recap**_

* calibrate the machine and bed level parameters
```
AUTO_CALIBRATE.gcode
```

* adjust the z offset (machine specific) and save
```
M851_Zxxx.gcode         ; where "xxx" is the offset (e.g. 450 is 0.450mm)
M500_SAVE.gcode
```

#### Other command files
```sh
/fcupdate.flg                      ; file to signal the bootloader to update
/firmware.bin                      ; mpmd_marlin_1.1.x firmware update
/setup_gcode/
	AUTO_CALIBRATE.gcode       ; initial calibration (creates CALIBRAT.TXT)
	CREATE_FCUPDATE.gcode      ; create the fcupdate.flg file
	DELETE_FCUPDATE.gcode      ; delete the fcupdate.flg file
	FILAMENT_LOAD.gcode        ; (currently unimplemented)
	FILAMENT_UNLOAD.gcode      ; (currently unimplemented)
	G0_X0_Y0_Z0.gcode          ; move the nozzle to X0 Y0 Z0
	G28_HOME.gcode             ; move to the home position (home)
	G29_BED_LEVEL.gcode        ; calculate a bed level grid (creates BEDLEVEL.TXT)
	M500_SAVE.gcode            ; save the current settings to flash
	M501_RESTORE.gcode         ; load the saved settings from flash
	M502_FACTORY.gcode         ; load the factory default settings
	M503_REPORT.gcode          ; configuration info (creates REPORT.TXT)
	M851_Z000.gcode            ; set the "probe" Z offset to 0.000mm 
	M851_Z300.gcode            ; set the "probe" Z offset to 0.300mm
	M851_Z350.gcode            ; set the "probe" Z offset to 0.350mm
	M851_Z400.gcode            ; set the "probe" Z offset to 0.400mm
	M851_Z450.gcode            ; set the "probe" Z offset to 0.450mm
	M851_Z500.gcode            ; set the "probe" Z offset to 0.500mm
	M851_Z550.gcode            ; set the "probe" Z offset to 0.550mm
	M851_Z600.gcode            ; set the "probe" Z offset to 0.600mm
	M851_Z650.gcode            ; set the "probe" Z offset to 0.650mm
	M851_Z700.gcode            ; set the "probe" Z offset to 0.700mm
	M851_Z750.gcode            ; set the "probe" Z offset to 0.750mm
	M851_Z800.gcode            ; set the "probe" Z offset to 0.800mm
```


## Configuring a Print

* *more details belong here ...*

### Start/End G-code

* sample start g-code
```gcode
; mpmd_marlin_1.1.x firmware
; home
G28
; set and wait on the hot end temperature
M104 S[first_layer_temperature] T0
M109 S[first_layer_temperature] T0
; set and wait on the bed temperature
M140 S[first_layer_bed_temperature]
M190 S[first_layer_bed_temperature]
; probe/adjust z-offset and pause 4s
G29 P0
G0 X0 Y0 Z80 F3600
G4 S4
; extrude a priming strip along the perimeter
G92 E0
G1 X-54 Y0 Z0.32 F2700
G3 X0 Y-54 I54 E20 F900
G92 E0
```

* sample end g-code
```gcode
; mpmd_marlin_1.1.x firmware
; heaters off, home, motors off
M104 S0
M140 S0
G28
M84
```
