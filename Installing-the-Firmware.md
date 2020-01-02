### Using the Mini Delta Bootloader

* *more details belong here...*

Install the firmware
* place files, firmware.bin and fcupdate.flg, in the root directory of the sd card
* power up the printer -- led flashes white while programming
* printer resets -- led is green briefly, then solid white
* delete the file, fcupdate.flg

Again, with a properly formatted micro SD card, the bootloader's procedure to update the printer's 
flash memory is quite reliable and trouble-free. For our software testing, we routinely update 
the firmware in our Mini Delta printers without incident.

### Formatting a Compatible SD Card

Extensive information about formatting micro SD cards for use with the Monoprice MP Mini
Delta 3d printer can be found at the mcheah/Marlin4MPMD link, [SD Cards](https://github.com/mcheah/Marlin4MPMD/wiki/SD-Cards). Our direct experience, though, does not exactly jive with the @mcheah information. We experimented with a handful of micro SD cards and ___so far___, have found:
* all tested cards could be used in the printer's normal operation (i.e., not updating firmware);
* ___NO___ SDHC  (SD High Capacity) (4GB, 8GB, 16GB) could be used to update the printer's firmware;
* the 128MB (non-SDHC) cards that ship with the printer were able to update the printer's firmware; and
* non-SDHC cards (128MB, 1GB, 2GB) could be formatted to successfully update the printer's firmware.

Currently from our limited experience with a handful of micro SD cards, we had the most success with
the following procedure to create a micro SD card for updating the firmware in the Monoprice MP Mini Delta 3D printer:
1. use a non-SDHC (2GB or less in size) micro SD card (e.g. the card shipped with the printer); 
2. format the micro SD card with a MBR (master boot record) partition table;
3. format the micro SD card with MS-DOS FAT16 file in the first (1st) partition;
4. completely erase the card (clear the directory entries, free contiguous space for files);
5. copy the firmware file, `FIRMWARE.BIN`, to the root directory of the micro SD card
(an attempt to ensure that the 8.3 DOS name matches the file name); and
6. create a file, `FCUPDATE.FLG`, (zero size is OK) in the root directory of the micro SD card
(an attempt to ensure that the 8.3 DOS name matches the file name).

Again, with a properly formatted micro SD card, the bootloader's procedure to update the printer's 
flash memory is quite reliable and trouble-free. For our software testing, we routinely update 
the firmware in our Mini Delta printers without incident.