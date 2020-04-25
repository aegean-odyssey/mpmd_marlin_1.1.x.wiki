### Future?

_more belongs here, comment on..._

* _more documentation (of course)_

* _Long file name support for delete file_

* The `__HAL_SystemReset()` function does not seem to work. The function allows the firmware to force the CPU to reset, but when called, the printer resets and hangs. I've been quietly grousing about the HAL libraries, blaming HAL for this issue, but it occurs to me that the real issue is perhaps with the printer's bootloader. That is the bootloader, by design, detects the system reset and halts the machine. As a work-around, the firmware currently resets the CPU by executing a tight loop and waiting for the CPU's watchdog timer to reset the machine. Here again, though, the bootloader seems to detect this type of reset and deviates from its power-on reset behavior. After a watchdog reset, the bootloader will flash the `firmware.bin` file (if found) regardless on the existence of the `fcupdate.flg` file -- not the intended behavior whenever we need to restart the Marlin firmware. A proper fix would avoid involving the bootloader by jumping to early initialization code instead of reseting the CPU. __`MAYBE FIX`__ 

* The linear advance feature (`LIN_ADVANCE`) does not work. When this is feature is compiled into the firmware, the printer generates a hardware fault (reboots) immediately as the printer goes into motion -- regardless of whether linear advance is enabled or not. It would be nice to get this feature to work, or at least figure out why it doesn't. 

* _Octoprint-plugin improvements_
* _Pronterface script improvements_

* _WIFI?_
* _Malyan UI?_