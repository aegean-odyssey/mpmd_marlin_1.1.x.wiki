
### `FAN1` Controller Board Mod

As of release `119r16`, the `mpmd_marlin_1.1.x` firmware includes support for a second controllable fan. This fan is attached to the connector labeled "FAN" on the printer's controller board (circled in the image below).

![printer controller board, top-view](fan1-board.jpg)

Notice, though, that the connector, two resistors, and transistor that make up the switch are not supplied; _these components must be added in order to use the "FAN" output._ 

<img alt="fan output, populated" src="fan1-parts-MatthewUpps.jpg" width="40%" />
<img alt="fan output, schematic" src="fan1-schematic-mulcmu.png" width="58%" />

#### Parts List
|id|description|package|note|
|-|-|-|-|
|R41| 33&ohm; resistor  |SMD 0603| _10&ohm; - 100&ohm; should work_ | 
|R42| 10k&ohm; resistor |SMD 0603| |
|Q3 | AO3402 (A29T) N-channel MOSFET |SOT-23| ___mounted upside down!___ |
|FAN| B2B-XH-A shrouded header |through-hole| |
