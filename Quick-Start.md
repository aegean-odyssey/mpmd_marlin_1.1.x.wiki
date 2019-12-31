### The Quick How-to

Here is an overview of the process to install the mpmd_marlin_1.1.x firmware 
onto the Monoprice MP Mini Delta 3d printer. Follow these steps to convert the
"stock" Mini Delta printer to an "open-source" Mini Delta printer.

* __Step 1. Install the firmware__
	_(see [Installing the firmware](Installing-the-firmware))_
	* prepare a compatible micro SD card _(see [micro SD card](Installing-the-firmware#micro-SD-card))_
	* rename the [appropriate firmware file](Which-Firmware%3f) _(see [Which Firmware?](Which-Firmware%3f))_ to __`FIRMWARE.BIN`__
	* copy the file, __`FIRMWARE.BIN`__, into the root directory of the SD card
	* unzip the files in __`mpmd_marlin_1.1.x-uSDCard.zip`__
	* copy the file, __`FCUPDATE.FLG`__, into the root directory of the SD card
	* copy the folder, __`setup_gcode`__, into the root directory of the SD card
	* _(optional)_ copy the example g-code files, __`*.gcode`__ to the SD card
	* place the micro SD in the printer, then power up the printer
		* the LED quickly flashes white while programming
		* the printer resets (after about 10 seconds)
	 	* the LED flashes green once then remains solid white
	 	* _Congatulations, programming is complete!_
	* delete the file, __`FCUPDATE.FLG`__, from the SD card
	<br/>_(this prevents the printer from continually updating its firmware)_ 

* __Step 2. Calibrate the printer__
	_(see [Calibrating the printer](Calibrating-the-Printer))_
	* perform the initial calibration _(i.e. G33, Delta Calibration)_
	* create a bed leveling grid _(i.e. G29, Auto Bed Leveling)_
	* adjust the probe Z offset _(i.e M851, Z probe offset)_ 
	* save _(i.e. M500, Save settings to EEPROM (flash))_

* __Step 3. Print__
	_(see [Configuring a print](Configuring-a-Print))_
	* install a (Mini Delta) printer profile in your slicing program 
	* configure the print start and end G-code in your slicing program
	* slice models, copy to and print from the micro SD card
