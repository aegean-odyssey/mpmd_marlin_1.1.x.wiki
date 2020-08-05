### Creating Your Own Print Files

[`Start/End G-Code`](#startend-g-code)
[`Slicer Profiles`](#slicer-profiles)
[`PrusaSlicer-settings`](#prusaslicer-settings)

_(more details belong here...)_

#### Start/End G-code

##### Sample start G-code

The -05Alimit variant of the firmware deliberately constrains the power to the printer's hotend and 
its heated bed to stay with the power limits imposed by the power-supply that ships with the Monoprice 
Mini Delta printer. As a result, it is possible that Marlin may consider the printer's "sluggish" heating
of the bed as a hardware problem and trigger a fault. Fortunately, startup G-code can steer clear of
this problem by pre-heating the nozzle.

The start G-code below incorporates a pre-heat, a quick calibration check, and a nozzle priming strip.

###### [@tclupper](https://github.com/tclupper) offers the following start G-code for use with __`PrusaSlicer (Slic3r)`__:
```gcode
G28
; set and wait on hot end temperature (Set nozzle to just below PLA melting point)
M104 S150 T0
M109 S150 T0
; set and wait on bed temperature
M140 S[first_layer_bed_temperature]
M190 S[first_layer_bed_temperature]
; set and wait on hot end temperature (Finish raising the hot-end temp to set value)
M104 S[first_layer_temperature] T0
M109 S[first_layer_temperature] T0
; home axes, probe/adjust z-offset, and pause 4s
G29 P0
G0 X0 Y0 Z60 F3600 ; [DV: added feedrate]
G4 S4
; extrude a strip outside of the perimeter
G92 E0
G1 X-54 Y0 Z0.32 F2700
G3 X0 Y-54 I54 E20 F900
G92 E0
```

###### [@Loc-Deu](https://github.com/Loc-Deu) makes some modifications for __`Cura slicer`__:
```gcode
G28
; set and wait on hot end temperature (Set nozzle to just below PLA melting point)
M104 S155 T0
M109 S155 T0
; set and wait on bed temperature
M140 S55
M190 S55
; set and wait on hot end temperature (Finish raising the hot-end temp to set value)
M104 S{material_print_temperature}    ;Start heating extruder
M140 S{material_bed_temperature}      ;Start heating bed
M109 S{material_print_temperature}    ;Wait for extruder to reach temp before proceeding
M190 S{material_bed_temperature}      ;Wait for bed to reach temp before proceeding
; home axes, probe/adjust z-offset, and pause 4s
G29 P0
G0 X0 Y0 Z60 F3600 ; [DV: added feedrate]
G4 S4
; extrude a strip outside of the perimeter
G92 E0
G1 X-54 Y0 Z0.32 F2700
G3 X0 Y-54 I54 E20 F900
G92 E0
```

###### [@PurpleHullPeas](https://github.com/PurpleHullPeas) makes a slight modification to the default Start Gcode for __`Cura slicer`__:
```gcode
G90 ; switch to absolute positioning 
G92 E0 ; reset extrusion distance 
G1 E20 F200 ; purge 20mm of filament to prime nozzle. 
G92 E0 ; reset extrusion distance 
G4 S5 ; Pause for 5 seconds to allow time for removing extruded filament 
G28 ; start from home position 
G1 E-6 F900 ; retract 6mm of filament before starting the bed leveling process 
G92 E0 ; reset extrusion distance 
G4 S5 ; pause for 5 seconds to allow time for removing extruded filament 
G29 P0 ; Single probe for mpmd_marlin_1.1.x firmware. Adjust z-offset with M851 Z#.##.
G1 Z30 ; raise Z 30mm to prepare for priming the nozzle 
G1 E5 F200 ; extrude 5mm of filament to help prime the nozzle just prior to the start of the print 
G92 E0 ; reset extrusion distance 
G4 S5 ; pause for 5 seconds to allow time for cleaning the nozzle and build plate if needed 
```

###### [@Jaxtheripper](https://github.com/Jaxtheripper) makes some modifications for __`Simplify 3D`__:
```gcode
G28
; set and wait on hot end temperature
M104 S[extruder0_temperature] T0
M109 S[extruder0_temperature] T0
; set and wait on bed temperature
M140 S[bed0_temperature]
M190 S[bed0_temperature]
; home axes, probe/adjust z-offset, and pause 4s
G29 P0
G0 X0 Y0 Z60 F3600
G4 S4
; extrude a strip outside of the perimeter
G92 E0
G1 X-50 Y0 Z0.32 F2700
G3 X0 Y-50 I50 E20 F900
G92 E0
```

##### Sample end G-code

At the end of the print, the following G-code ensures that the stepper motors and heaters
are turned off. For the -PCfan (part cooling fan control) variant of firmware, it may be
desirable to (eventually) set the fan speed to zero. The -ACfan (automatically controlled
 fan) variant of the firmware automatically turns off the fan when the hotend temperature
drops below 50°C.

```gcode
; mpmd_marlin_1.1.x firmware
; heaters off, home, motors off
M104 S0 T0
M140 S0
G28
M84
```

#### Slicer Profiles

_(more details belong here...)_

[Slicers :: MP Mini Delta / Malyan M300 (Unofficial) Wiki](https://www.mpminidelta.com/slicers/start)

#### PrusaSlicer-settings

_(more details belong here...)_

The repository, [aegean-odyssey/PrusaSlicer-settings](https://github.com/aegean-odyssey/PrusaSlicer-settings),...