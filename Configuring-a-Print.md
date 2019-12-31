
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

### Slicer Profiles
[Slicers :: MP Mini Delta / Malyan M300 (Unofficial) Wiki](https://www.mpminidelta.com/slicers/start)