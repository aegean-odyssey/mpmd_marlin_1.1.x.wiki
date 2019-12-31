

* __Step 1. Install the firmware__
	* prepare a compatible micro SD card _(see [micro SD card](https://github.com/aegean-odyssey/mpmd_marlin_1.1.x/wiki/Install-the-firmware.html))_
	* rename the appropriate firmware file _(see [which firmware?](https://github.com/aegean-odyssey/mpmd_marlin_1.1.x/wiki/Which-firmware%3f.html))_ to place files, firmware.bin and fcupdate.flg, in the root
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
