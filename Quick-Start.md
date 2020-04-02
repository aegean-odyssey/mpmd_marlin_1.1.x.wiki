### The Quick How-to

Here is an overview of the process to install the mpmd_marlin_1.1.x firmware 
onto the Monoprice MP Mini Delta 3d printer. Follow these steps to convert the
"stock" Mini Delta printer into an "open-source" Mini Delta printer.

* __Step 1. Install the firmware__
	_(see [Installing the Firmware](Installing-the-firmware))_

  *assembling the micro SD card*

	* prepare a compatible micro SD card 
	_(see [micro SD card](Installing-the-firmware#formatting-a-compatible-sd-card))_
	* rename the [appropriate firmware file](Which-Firmware%3f) _(see [Which Firmware?](Which-Firmware%3f))_ to __`FIRMWARE.BIN`__
	* copy the file, __`FIRMWARE.BIN`__, into the root directory of the SD card
	* unzip the files in __`mpmd_marlin_1.1.x-uSDCard.zip`__
	* copy the file, __`FCUPDATE.FLG`__, into the root directory of the SD card
	* copy the folder, __`setup_gcode`__, into the root directory of the SD card
	* copy the examples folder, __`models`__ into the SD card's root directory

  *flashing the firmware*

	* place the micro SD in the printer, then power up the printer
		* the LED quickly flashes white while programming
		* the printer resets (after about 10 seconds)
	 	* the LED flashes green once then remains solid white
	 	* _Congatulations, programming is complete!_
	* delete the file, __`FCUPDATE.FLG`__, from the SD card
	<br/>_(this prevents the printer from continually updating its firmware)_ 


* __Step 2. Calibrate the printer__
	_(see [Calibrating the Printer](Calibrating-the-Printer))_

	> `NOTE:` If your printer is an older model (pre-2018?), please see
	> "[Calibrating the Printer](Calibrating-the-Printer)"
	> for important calibration instructions.

  Use the printer's `PRINT` function to select the following commands: 

	* __`/setup_gcode/AUTO_CALIBRATE.gcode`__ *(run a complete calibration with bed level)*
	* __`/setup_gcode/M851_Z450.gcode`__ *(adjust the bed offset -- 0.450 is a good guess)*
	* __`/setup_gcode/M500_SAVE.gcode`__ *(save the settings to the flash memory)*


* __Step 3. Print an Example Model__

  Use the printer's `PRINT` function to select a model to print: 

	* __`/models/monoprice_cat.gcode`__ *(or other file in the models folder)*


* __Step 4. Print Other Models__
	_(see [Configuring a Print](Configuring-a-Print))_

  *slicing your own 3d models*
  
	* install a (Mini Delta) printer profile in your slicing program 
	* configure the print start and end G-code in your slicing program
	* slice models, copy to and print from the micro SD card
