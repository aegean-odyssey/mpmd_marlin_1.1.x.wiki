### OctoPrint-plugin

Starting with release `119r09`, the contents of the micro SD card include the OctoPrint plugin, `AO M900 Upload to SDCard`. As the name implies, this plugin exploits the custom `M990` command found in the mpmd_marlin_1.1.x firmware to upload a file to the printer's SD card. Though not a speed demon, it is significantly faster than Marlin's `M28` command, and it transfers the gcode file unaltered. In our testing, transfer rates of ~8Mbytes/minute were typical.

> Thanks go to [jneilliii](https://github.com/jneilliii). My work on the plugin (this early version and an upcoming full-fledge implementation) was stymied. His generous help and OctoPrint expertise turned incomplete code into a functioning OctoPrint plugin.

#### Installing the plugin

( _more belongs here..._ )