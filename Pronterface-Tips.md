### Using Pronterface


#### Faster uploads

Starting with release 119r09, the contents of the micro SD card include `miscellany/ao_m990.py`, a python (command line) script that can upload files (via the USB port) to the MP Mini Delta printer. The script exploits the custom M990 command found in the mpmd_marlin_1.1.x firmware to upload a file to the printer's SD card. Though not a speed demon, it is significantly faster than Marlin's M28 command, and it transfers the gcode file unaltered. In our testing, transfer rates of ~8Mbytes/minute were typical.

The M990 g-code can be used from Pronterface to upload ___the currently loaded file___ to the printer's micro SD card. To configure Pronterface to allow for faster uploads, use the following steps:

* Copy the command, `ao_m990.py`, to a location that is included in your computer's command search path (make sure that the file is executable).

* In Pronterface, create a macro (menubar `Settings/Macros/<New...>`) called `AO_M990` with the following script:
  ```
  ! self.ao = 'ao_m990.py -d "{}" -s "{}" "$s"'.format(self.p.port, self.p.baud)
  ! self.disconnect()
  ! print('AO_M990: {}'.format(self.filename))
  ! self.do_run_script(self.ao)
  ! self.connect()
  ```
* In Pronterface, add a custom button (click the `+` button). Give it an appropriate title (e.g. Upload to SD) and set the command to `AO_M990` (the name of the macro in the previous step). Click on this custom button to upload ___the currently loaded file___ to the printer's micro SD card.