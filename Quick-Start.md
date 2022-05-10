> #### IMPORTANT CAVEAT
> The `mpmd_marlin_1.1.x` firmware is __NOT__ designed for the __V2__ model of the Monoprice Mini Delta 3D printer. Monoprice recently began selling a __V2__ model of the printer, and I doubt that this firmware is compatible. ___Please, do NOT try to install this firmware on the Monoprice Mini Delta V2 printer.___

### The Quick How-to

Here is an overview of the process to install the `mpmd_marlin_1.1.x` firmware 
onto the Monoprice MP Mini Delta 3d printer. Follow these steps to convert the
"stock" MP Mini Delta printer into an "open-source" MP Mini Delta printer.

> You may also find this reference useful -- [@PurpleHullPeas'](https://github.com/PurpleHullPeas) [_Alternate Firmware Flashing Instructions_](https://drive.google.com/file/d/1qK-VuOvtXk0OAKperCJYZGfuytqHtzNo/view?usp=sharing)

* __Step 1. Install the firmware__
	_(see [Installing the Firmware](Installing-the-firmware))_

  *assembling the micro SD card*

	* prepare a compatible micro SD card 
	_(see [micro SD card](Installing-the-firmware#formatting-a-compatible-sd-card))_
	* rename the [appropriate firmware file](Which-Firmware%3f) _(see [Which Firmware?](Which-Firmware%3f))_ to __`FIRMWARE.BIN`__
	* copy the file, __`FIRMWARE.BIN`__, into the root directory of the SD card
	* unzip the files in __`mpmd_marlin_1.1.x-119r??-uSDCard.zip`__
	_(it's part of the [release](https://github.com/aegean-odyssey/mpmd_marlin_1.1.x/releases/latest); it should be the first asset listed at the bottom of the release page)_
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

  *if the firmware did not flash*
	* refer to [micro SD card](Installing-the-firmware#formatting-a-compatible-sd-card) or use the original microSD card because the bootloader is picky

* __Step 2. Calibrate the printer__
	_(see [Calibrating the Printer](Calibrating-the-Printer))_

	> `NOTE:` If your printer is an older model (pre-2018?), please see
	> "[Calibrating the Printer](Calibrating-the-Printer)"
	> for important calibration instructions.

  Use the printer's `PRINT` function to select the following commands: 

	* __`/setup_gcode/M502_FACTORY.gcode`__ *(reset EEPROM settings to clear possible corruption)*
	* __`/setup_gcode/M500_SAVE.gcode`__ *(save the settings to the flash memory)*
	* __Power Cycle the Printer__ *(turn the printer off and then back on again)*
	* __`/setup_gcode/AUTO_CALIBRATE.gcode`__ *(run a complete calibration with bed level)*
		* You could instead run __`/setup_gcode/CALIBRATE_25MM.gcode`__ if you run into [_this effector collision issue_](https://github.com/aegean-odyssey/mpmd_marlin_1.1.x/issues/11).
	* __`/setup_gcode/M851_Z450.gcode`__ *(adjust the bed offset -- 0.450 is a good guess)*
	* __`/setup_gcode/M500_SAVE.gcode`__ *(save the settings to the flash memory)*


* __Step 3. Print an Example Model__

  Use the printer's `PRINT` function to select a model to print: 

	* __`/models/monoprice_cat.gcode`__ *(or other file in the models folder)*


* __Step 4. Update Start G-Code and Print Other Models__
	_(see [Configuring a Print](Configuring-a-Print))_

  Essentially, just choose one of the [Start/End G-code examples](Configuring-a-Print#startend-g-code) to copy-paste it into your slicer. 

>[@PurpleHullPeas](https://github.com/PurpleHullPeas) _"cuts to the chase"_:
>
> There are a few small, but notable, differences between the recommended Start Gcode for stock firmware versus mpmd_marlin_1.1.x firmware;
>
> a. You should delete any configuration lines (`M92`, `M665`, `M666`, `M301`, `M304`, `M500`, etc.) from your Start Gcode, because they could interfere with other values calibrated earlier in the Quick-Start Guide. I.E., it is recommended that you store your configuration values to EEPROM.
>
> b. Your z-offset was set earlier using `M851` in the "Calibrating the Printer" section of the Quick-Start Guide. Return to that section if you need to adjust it.
>
> c. `G29` does not work the same way as stock firmware. Your mpmd_marlin_1.1.x `G29` line should just read `G29 P0` _(see [Start/End G-code examples](Configuring-a-Print#startend-g-code))_ to do a single probe using the stored mesh from the "Calibrating the Printer" section of the Quick-Start Guide. Just running `G29` will redo the entire 7x7 bed at the default 55 mm probe radius.
>
> d. There are very notable differences in temperature management, so choosing one of the [Start/End G-code examples](Configuring-a-Print#startend-g-code) is a safer bet when it comes to initially heating the nozzle and bed. 

  *slicing your own 3d models*
  
	* install a (Mini Delta) printer profile in your slicing program 
	* configure the print start and end G-code in your slicing program
	* slice models, copy to and print from the micro SD card

* __Step 5. Frequently Asked Questions__

	* Are you having trouble? 
		* Before posting a question to GitHub or social media, please check the [FAQs](https://github.com/aegean-odyssey/mpmd_marlin_1.1.x/wiki/Frequently-Asked-Questions) 
  for some of the most common questions related to mpmd_marlin_1.1.x. 
		* You could also try reading through the topics in the sidebar to see if it is covered elsewhere in this wiki. 

	* Still cannot find your problem listed? The preferred platform for questions related to mpmd_marlin_1.1.x is GitHub. 
		* For firmware bugs, you can file an [issue](https://github.com/aegean-odyssey/mpmd_marlin_1.1.x/issues). 
		* For general troubleshooting questions, you can start a [discussion](https://github.com/aegean-odyssey/mpmd_marlin_1.1.x/discussions). 