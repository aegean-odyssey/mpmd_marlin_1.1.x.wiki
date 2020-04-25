### The Future?

I think the mpmd_marlin_1.1.x firmware has reached a fairly stable state. The Monoprice MP Mini Delta's main board has limited I/O and limited program space, so it is challenging to add more of anything in the way of features or capabilities to the firmware. Still, along with bug fixes, there are "loose ends" that could be pursued in the future:

* Better Documentation. Hopefully, as the firmware gets onto more printers and more people report their experiences, the wiki documentation will improve and generally become more useful.

* Long file name (LFN) support is incomplete with the firmware's inability to create a file with a long file name or to properly delete a file with a long file name. True LFN support is a thorny issue -- there are character set problems and file name length considerations that are unresolved in the firmware, and are probably not worth addressing. Also as it stands, the delete command (M30) will delete a file, but the command only removes the DOS8.3 name leaving behind the long file name (if it exists) and creating a mild kind of disk corruption. In the spirit of "do no harm", though, the M30 command should be fixed to properly delete a file with a long file name.

* The `__HAL_SystemReset()` function does not seem to work. The function allows the firmware to force the CPU to reset, but when called, the printer resets and hangs. I've been quietly grousing about the HAL libraries, blaming HAL for this issue, but it occurs to me that the real issue is perhaps with the printer's bootloader. That is the bootloader, by design, detects the system reset and halts the machine. As a work-around, the firmware currently resets the CPU by executing a tight loop and waiting for the CPU's watchdog timer to reset the machine. Here again, though, the bootloader seems to detect this type of reset and deviates from its power-on reset behavior. After a watchdog reset, the bootloader will flash the `firmware.bin` file (if found) regardless on the existence of the `fcupdate.flg` file -- not the intended behavior whenever we need to restart the Marlin firmware. A proper fix would avoid involving the bootloader by jumping to early initialization code instead of resetting the CPU. __`MAYBE FIX`__ 

* The linear advance feature (`LIN_ADVANCE`) does not work. When this is feature is compiled into the firmware, the printer generates a hardware fault (reboots) immediately as the printer goes into motion -- regardless of whether linear advance is enabled or not. It would be nice to get this feature to work, or at least figure out why it doesn't. 

* _Octoprint-plugin improvements_
* _Pronterface script improvements_

* _WIFI? (What The wiFi?)_
* _Malyan UI?_