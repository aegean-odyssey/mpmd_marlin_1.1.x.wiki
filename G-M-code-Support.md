### Supported G-codes, M-codes

The mpmd_marlin_1.1.x firmware supports many of Marlin's G/M-codes, as well as a few
additional commands and extra capabilities. Most debugging features and commands, though,
are disabled. The `EMERGENCY_PARSER` feature of Marlin is enabled -- with a side-effect 
being that commands must be entered in upper case (e.g. M30 or G1, not m30 or g1).

We list the supported commands, below.

#### Marlin Index
Here is a list of the G/M-codes supported by the mpmd_marlin_1.1.x firmware. Each code in
the list links to the official Marlin G-code documentation.

 •[G0‑G1:&nbsp;Linear&nbsp;Move&nbsp;](http://marlinfw.org/docs/gcode/G000-G001.html) 
 •[G2‑G3:&nbsp;Controlled&nbsp;Arc&nbsp;Move&nbsp;](http://marlinfw.org/docs/gcode/G002-G003.html) 
 •[G4:&nbsp;Dwell&nbsp;](http://marlinfw.org/docs/gcode/G004.html) 
 •[G27:&nbsp;Park&nbsp;toolhead&nbsp;](http://marlinfw.org/docs/gcode/G027.html) 
 •[G28:&nbsp;Auto&nbsp;Home&nbsp;](http://marlinfw.org/docs/gcode/G028.html) 
 •[G29:&nbsp;Bed&nbsp;Leveling&nbsp;(Automatic)&nbsp;](http://marlinfw.org/docs/gcode/G029-abl-bilinear.html) 
 •[G30:&nbsp;Single&nbsp;Z‑Probe&nbsp;](http://marlinfw.org/docs/gcode/G030.html) 
 •[G33:&nbsp;Delta&nbsp;Auto&nbsp;Calibration&nbsp;](http://marlinfw.org/docs/gcode/G033.html) 
 •[G90:&nbsp;Absolute&nbsp;Positioning&nbsp;](http://marlinfw.org/docs/gcode/G090.html) 
 •[G91:&nbsp;Relative&nbsp;Positioning&nbsp;](http://marlinfw.org/docs/gcode/G091.html) 
 •[M0‑M1:&nbsp;Unconditional&nbsp;stop&nbsp;](http://marlinfw.org/docs/gcode/M000-M001.html) 
 •[M16:&nbsp;Expected&nbsp;Printer&nbsp;Check&nbsp;](http://marlinfw.org/docs/gcode/M016.html) 
 •[M17:&nbsp;Enable&nbsp;Steppers&nbsp;](http://marlinfw.org/docs/gcode/M017.html) 
 •[M18‑M84:&nbsp;Disable&nbsp;steppers&nbsp;](http://marlinfw.org/docs/gcode/M018.html) 
 •[M20:&nbsp;List&nbsp;SD&nbsp;Card&nbsp;](http://marlinfw.org/docs/gcode/M020.html) 
 •[M21:&nbsp;Init&nbsp;SD&nbsp;card&nbsp;](http://marlinfw.org/docs/gcode/M021.html) 
 •[M22:&nbsp;Release&nbsp;SD&nbsp;card&nbsp;](http://marlinfw.org/docs/gcode/M022.html) 
 •[M23:&nbsp;Select&nbsp;SD&nbsp;file&nbsp;](http://marlinfw.org/docs/gcode/M023.html) 
 •[M24:&nbsp;Start&nbsp;or&nbsp;Resume&nbsp;SD&nbsp;print&nbsp;](http://marlinfw.org/docs/gcode/M024.html) 
 •[M25:&nbsp;Pause&nbsp;SD&nbsp;print&nbsp;](http://marlinfw.org/docs/gcode/M025.html) 
 •[M26:&nbsp;Set&nbsp;SD&nbsp;position&nbsp;](http://marlinfw.org/docs/gcode/M026.html) 
 •[M27:&nbsp;Report&nbsp;SD&nbsp;print&nbsp;status&nbsp;](http://marlinfw.org/docs/gcode/M027.html) 
 •[M28:&nbsp;Start&nbsp;SD&nbsp;write&nbsp;](http://marlinfw.org/docs/gcode/M028.html) 
 •[M29:&nbsp;Stop&nbsp;SD&nbsp;write&nbsp;](http://marlinfw.org/docs/gcode/M029.html) 
 •[M30:&nbsp;Delete&nbsp;SD&nbsp;file&nbsp;](http://marlinfw.org/docs/gcode/M030.html) 
 •[M31:&nbsp;Print&nbsp;time&nbsp;](http://marlinfw.org/docs/gcode/M031.html) 
 •[M32:&nbsp;Select&nbsp;and&nbsp;Start&nbsp;](http://marlinfw.org/docs/gcode/M032.html) 
 •[M33:&nbsp;Get&nbsp;Long&nbsp;Path&nbsp;](http://marlinfw.org/docs/gcode/M033.html) 
 •[M73:&nbsp;Set&nbsp;Print&nbsp;Progress&nbsp;](http://marlinfw.org/docs/gcode/M073.html) 
 •[M75:&nbsp;Start&nbsp;Print&nbsp;Job&nbsp;Timer&nbsp;](http://marlinfw.org/docs/gcode/M075.html) 
 •[M76:&nbsp;Pause&nbsp;Print&nbsp;Job&nbsp;](http://marlinfw.org/docs/gcode/M076.html) 
 •[M77:&nbsp;Stop&nbsp;Print&nbsp;Job&nbsp;Timer&nbsp;](http://marlinfw.org/docs/gcode/M077.html) 
 •[M81:&nbsp;Power&nbsp;Off&nbsp;](http://marlinfw.org/docs/gcode/M081.html) 
 •[M82:&nbsp;E&nbsp;Absolute&nbsp;](http://marlinfw.org/docs/gcode/M082.html) 
 •[M83:&nbsp;E&nbsp;Relative&nbsp;](http://marlinfw.org/docs/gcode/M083.html) 
 •[M92:&nbsp;Set&nbsp;Axis&nbsp;Steps‑per‑unit&nbsp;](http://marlinfw.org/docs/gcode/M092.html) 
 •[M104:&nbsp;Set&nbsp;Hotend&nbsp;Temperature&nbsp;](http://marlinfw.org/docs/gcode/M104.html) 
 •[M105:&nbsp;Report&nbsp;Temperatures&nbsp;](http://marlinfw.org/docs/gcode/M105.html) 
 •[M106:&nbsp;Set&nbsp;Fan&nbsp;Speed&nbsp;](http://marlinfw.org/docs/gcode/M106.html) 
 •[M107:&nbsp;Fan&nbsp;Off&nbsp;](http://marlinfw.org/docs/gcode/M107.html) 
 •[M108:&nbsp;Break&nbsp;and&nbsp;Continue&nbsp;](http://marlinfw.org/docs/gcode/M108.html) 
 •[M109:&nbsp;Wait&nbsp;for&nbsp;Hotend&nbsp;Temperature&nbsp;](http://marlinfw.org/docs/gcode/M109.html) 
 •[M110:&nbsp;Set&nbsp;Line&nbsp;Number&nbsp;](http://marlinfw.org/docs/gcode/M110.html) 
 •[M111:&nbsp;Debug&nbsp;Level&nbsp;](http://marlinfw.org/docs/gcode/M111.html) 
 •[M112:&nbsp;Emergency&nbsp;Stop&nbsp;](http://marlinfw.org/docs/gcode/M112.html) 
 •[M113:&nbsp;Host&nbsp;Keepalive&nbsp;](http://marlinfw.org/docs/gcode/M113.html) 
 •[M114:&nbsp;Get&nbsp;Current&nbsp;Position&nbsp;](http://marlinfw.org/docs/gcode/M114.html) 
 •[M115:&nbsp;Firmware&nbsp;Info&nbsp;](http://marlinfw.org/docs/gcode/M115.html) 
 •[M117:&nbsp;Set&nbsp;LCD&nbsp;Message&nbsp;](http://marlinfw.org/docs/gcode/M117.html) 
 •[M118:&nbsp;Serial&nbsp;print&nbsp;](http://marlinfw.org/docs/gcode/M118.html) 
 •[M119:&nbsp;Endstop&nbsp;States&nbsp;](http://marlinfw.org/docs/gcode/M119.html) 
 •[M125:&nbsp;Park&nbsp;Head&nbsp;](http://marlinfw.org/docs/gcode/M125.html)
 •[M140:&nbsp;Set&nbsp;Bed&nbsp;Temperature&nbsp;](http://marlinfw.org/docs/gcode/M140.html) 
 •[M155:&nbsp;Temperature&nbsp;Auto‑Report&nbsp;](http://marlinfw.org/docs/gcode/M155.html) 
 •[M190:&nbsp;Wait&nbsp;for&nbsp;Bed&nbsp;Temperature&nbsp;](http://marlinfw.org/docs/gcode/M190.html) 
 •[M200:&nbsp;Set&nbsp;Filament&nbsp;Diameter&nbsp;](http://marlinfw.org/docs/gcode/M200.html) 
 •[M201:&nbsp;Set&nbsp;Print&nbsp;Max&nbsp;Acceleration&nbsp;](http://marlinfw.org/docs/gcode/M201.html) 
 •[M203:&nbsp;Set&nbsp;Max&nbsp;Feedrate&nbsp;](http://marlinfw.org/docs/gcode/M203.html) 
 •[M204:&nbsp;Set&nbsp;Starting&nbsp;Acceleration&nbsp;](http://marlinfw.org/docs/gcode/M204.html) 
 •[M205:&nbsp;Set&nbsp;Advanced&nbsp;Settings&nbsp;](http://marlinfw.org/docs/gcode/M205.html) 
 •[M211:&nbsp;Software&nbsp;Endstops&nbsp;](http://marlinfw.org/docs/gcode/M211.html) 
 •[M220:&nbsp;Set&nbsp;Feedrate&nbsp;Percentage&nbsp;](http://marlinfw.org/docs/gcode/M220.html) 
 •[M221:&nbsp;Set&nbsp;Flow&nbsp;Percentage&nbsp;](http://marlinfw.org/docs/gcode/M221.html) 
 •[M301:&nbsp;Set&nbsp;Hotend&nbsp;PID&nbsp;](http://marlinfw.org/docs/gcode/M301.html) 
 •[M302:&nbsp;Cold&nbsp;Extrude&nbsp;](http://marlinfw.org/docs/gcode/M302.html) 
 •[M303:&nbsp;PID&nbsp;autotune&nbsp;](http://marlinfw.org/docs/gcode/M303.html) 
 •[M304:&nbsp;Set&nbsp;Bed&nbsp;PID&nbsp;](http://marlinfw.org/docs/gcode/M304.html) 
 •[M400:&nbsp;Finish&nbsp;Moves&nbsp;](http://marlinfw.org/docs/gcode/M400.html) 
 •[M401:&nbsp;Deploy&nbsp;Probe&nbsp;](http://marlinfw.org/docs/gcode/M401.html) 
 •[M402:&nbsp;Stow&nbsp;Probe&nbsp;](http://marlinfw.org/docs/gcode/M402.html) 
 •[M410:&nbsp;Quickstop&nbsp;](http://marlinfw.org/docs/gcode/M410.html) 
 •[M420:&nbsp;Bed&nbsp;Leveling&nbsp;State ](http://marlinfw.org/docs/gcode/M420.html) 
 •[M421:&nbsp;Set&nbsp;Mesh&nbsp;Value ](http://marlinfw.org/docs/gcode/M421.html)
 •[M500:&nbsp;Save Settings&nbsp;](http://marlinfw.org/docs/gcode/M500.html) 
 •[M501:&nbsp;Restore&nbsp;Settings&nbsp;](http://marlinfw.org/docs/gcode/M501.html) 
 •[M502:&nbsp;Factory&nbsp;Reset&nbsp;](http://marlinfw.org/docs/gcode/M502.html) 
 •[M503:&nbsp;Report&nbsp;Settings&nbsp;](http://marlinfw.org/docs/gcode/M503.html) 
 •[M504:&nbsp;Validate&nbsp;EEPROM&nbsp;contents&nbsp;](http://marlinfw.org/docs/gcode/M504.html) 
 •[M524:&nbsp;Abort&nbsp;SD&nbsp;print&nbsp;](http://marlinfw.org/docs/gcode/M524.html) 
 •[M600:&nbsp;Filament&nbsp;Change&nbsp;](http://marlinfw.org/docs/gcode/M600.html) 
 •[M603:&nbsp;Configure&nbsp;Filament&nbsp;Change&nbsp;](http://marlinfw.org/docs/gcode/M603.html) 
 •[M665:&nbsp;Delta&nbsp;Configuration&nbsp;](http://marlinfw.org/docs/gcode/M665.html) 
 •[M666:&nbsp;Set&nbsp;Delta&nbsp;endstop&nbsp;adjustments&nbsp;](http://marlinfw.org/docs/gcode/M666.html) 
 •[M851:&nbsp;XYZ&nbsp;Probe&nbsp;Offset&nbsp;](http://marlinfw.org/docs/gcode/M851.html) 
 •[M900:&nbsp;Linear&nbsp;Advance&nbsp;Factor&nbsp;](http://marlinfw.org/docs/gcode/M900.html) 
 •[M928:&nbsp;Start&nbsp;SD&nbsp;Logging&nbsp;](http://marlinfw.org/docs/gcode/M928.html) 
 •[M999:&nbsp;STOP&nbsp;Restart&nbsp;](http://marlinfw.org/docs/gcode/M999.html) 


#### Additions/ Changes

We've modified some of Marlin's G/M code commands. For the most part, though, our modifications 
extend a command's capability, but does not change a command's original behavior. The affected
commands are listed below.

To work around limitations of the LCD/UI, we use the printer's single LED/pushbutton as a simple user
interface (UI) for the M0/M1 and M600 commands. During normal operation, a flashing LED indicates that
the printer is waiting for input from the user. The user presses the LED/pushbutton to continue.

As of firmware release, `119r12`, the M106/M107 fan control is supported in both the auto fan
flavors `-ACfan` and the part cooling flavors `-PCfan` of firmware.  The `-ACfan` firmware 
combines both fan functions into one: when the fan is disabled (`M106 S0`, `M107`), the fan 
operates automatically at 100% whenever the hotend temperature exceeds 50&deg;C. Otherwise,
the `M106 S<n>` command sets the fan speed. The `-PCfan` firmware treats the fan as a part 
cooling fan only, directly controlled via the M106/M107 commands.

As of firmware release, `119r12`, the M205 command's Q parameter has been changed to B to match 
Marlin's 2.0 firmware. Though M205 Q is part of Marlin 1.1.9, we adopt Marlin 2.0's version of 
the M205 command.

As of firmware release, `119r10`, the M665 command includes parameters to individually adjust the
diagonal rod length and effective radius for each tower (in a similar manner to adjusting the tower
angles). Note that with this change, the calibration radius is now set using the "V" parameter instead
of the "B" parameter _(not backward compatible with Marlin)_.

Firmware release, `119r11`, includes Marlin's linear advance feature; controlled via the M900 command.
It is not clear if linear advance is a workable addition to the firmware, so the feature is disabled
by default. More information about linear advance can be found in the Marlin documentation 
([_see Linear Advance_](https://marlinfw.org/docs/features/lin_advance.html)). 

Codes M988 and M989 are not part of the original Marlin firmware. We've added these codes to 
provide a mechanism to capture the printer's serial output (in a file on the SD card). This
capability is useful in creating some of the utility commands. (For example the AUTOCALIBRATE.gcode
command uses M988/M989 to record the results of the entire calibration process.)


 •[G29:&nbsp;Bed&nbsp;Leveling&nbsp;(Automatic)&nbsp;](http://marlinfw.org/docs/gcode/G029-abl-bilinear.html) 
```gcode
G29 P0     ; auto bed level, adjust for height (Z) only (same as G33 P1)
G29 C1     ; create a plane bed level mesh using a least square fit of the existing mesh
```
> As of firmware release, `119r12`
```gcode
G29 C0       ; creates a valid mesh of all zeros (F, B, L, R can also be used)
G29 C0 Z<n>  ; creates a valid mesh of all <n> values (F, B, L, R can also be used)
G29 D        ; (dryrun) does not change the mesh; can be used to sample the bed
G29 J        ; (without W) clears the mesh
G29 W I<n> J<n> U  ; writes NaN in slot (I,J)
G29 Q[1]     ; print the current mesh information 
G29 Q0       ; list the current mesh in settings format
G29 H        ; Marlin 2.0's H parameter is NOT supported
```
 •[G30:&nbsp;Single&nbsp;Z‑Probe&nbsp;](http://marlinfw.org/docs/gcode/G030.html) 
> As of firmware release, `119r12`
```gcode
; G30 outputs, Bed X: <n> Y: <n> Z: <n> Q: <n>
; where Q: <n> is the mesh-corrected Z value (Q only displays if the mesh is available)
```
 •[M0‑M1:&nbsp;Unconditional&nbsp;stop&nbsp;](http://marlinfw.org/docs/gcode/M000-M001.html)
```gcode
M0 ...
M1 ...
; uses the pushbutton LED for user input:
; blue flashing -- waiting for user (press to continue)
```
 •[M20:&nbsp;List&nbsp;SD&nbsp;Card&nbsp;](http://marlinfw.org/docs/gcode/M020.html)
```gcode
M20 P1     ; list SD card contents using long file names
```
 •[M106:&nbsp;Set&nbsp;Fan&nbsp;Speed&nbsp;](http://marlinfw.org/docs/gcode/M106.html)<br/>
 •[M107:&nbsp;Fan&nbsp;Off&nbsp;](http://marlinfw.org/docs/gcode/M107.html) 
```gcode
M106 ...
M107
; not available with the "auto-control" fan variant of firmware (-ACfan)  
; i.e., available with the "part-cooling" fan variant of firmware (-PCfan)
```
> As of firmware release, `119r12`
```gcode
M106 S<n>  ; set the fan speed, 0-255. (-ACfan: 0 enables the AC fan)
M107       ; disable the fan (-ACfan: enables the AC fan)
```
 •[M111:&nbsp;Debug&nbsp;Level&nbsp;](http://marlinfw.org/docs/gcode/M111.html)
```gcode
M111 S128  ; (high bit set) disable probe compensation
```
 •[M115:&nbsp;Firmware&nbsp;Info&nbsp;](http://marlinfw.org/docs/gcode/M115.html)
```gcode
M115       ; also shows version, release, compile-time options, build date
```
 •[M117:&nbsp;Set&nbsp;LCD&nbsp;Message&nbsp;](http://marlinfw.org/docs/gcode/M117.html)
```gcode
M117 ...   ; non-functional on the LCD - the command is ignored
```
 •[M118:&nbsp;Serial&nbsp;print&nbsp;](http://marlinfw.org/docs/gcode/M118.html) 
```gcode
M118 {<string>}  ; send a control string ({<string>}) to the LCD
```
 •[M205:&nbsp;Set&nbsp;Advanced&nbsp;Settings&nbsp;](http://marlinfw.org/docs/gcode/M205.html) 
> As of firmware release, `119r12`:
```gcode
M205 B<n>  ; changed to B (from Q) to match Marlin's 2.0 firmware
```
 •[M401:&nbsp;Deploy&nbsp;Probe&nbsp;](http://marlinfw.org/docs/gcode/M401.html)<br>
 •[M402:&nbsp;Stow&nbsp;Probe&nbsp;](http://marlinfw.org/docs/gcode/M402.html) 
```gcode
M401       ; the hotend is the probe, so the command is ignored
M402       ; the hotend is the probe, so the command is ignored
```
 •[M600:&nbsp;Filament&nbsp;Change&nbsp;](http://marlinfw.org/docs/gcode/M600.html) 
> `NOTE:` If supplied, the absolute value for the parameters E (retract), L (load), 
> and U (unload) must be less than `EXTRUDE_MAXLENGTH` (500). Thanks to
> [@whudson](https://github.com/whudson) for bringing this to light.
```gcode
M600 ...
; uses the pushbutton LED for user input:
; cyan flashing -- waiting for user to insert filament (press to continue)
; yellow flashing -- waiting for user before re-heating nozzle (press to continue)
; yellow solid -- nozzle re-heating, please stand-by
; NOTE: absolute value of E, L, U parameters must be less than EXTRUDE_MAXLENGTH (500)
```
 •[M665:&nbsp;Delta&nbsp;Configuration&nbsp;](http://marlinfw.org/docs/gcode/M665.html) 
```gcode
; as of 119r10 (also note that the previous parameter "B" is now defined as "V")
M665 A<number> B<number> C<number> ; individually adjust to the diagonal rod length
M665 D<number> E<number> F<number> ; individually adjust the effective radius
M665 V<number> ; set the calibration radius
```
 •M988:&nbsp;Open&nbsp;Capture&nbsp;File&nbsp; 
```gcode
M988 <filename>  ; open an output log file in the root directory (DOS 8.3 format)
```
 •M989:&nbsp;Close&nbsp;Capture&nbsp;File&nbsp; 
```gcode
M989        ; close an open output log file
M989 P1     ; close and delete an open output log file
```
 •[M990:&nbsp;Simple&nbsp;Upload&nbsp;](https://github.com/aegean-odyssey/mpmd_marlin_1.1.x/wiki/M990-Simple-Upload) 
```gcode
M990 S<size> /<filename>  ; upload to <filename> (DOS 8.3 format)
```
