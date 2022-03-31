
### `FAN1` Controller Board Mod

As of release `119r16`, the `mpmd_marlin_1.1.x` firmware includes support for a second controllable fan. This fan is attached to the connector labeled "FAN" on the printer's controller board (circled in the image below).

![printer controller board, top-view](fan1-board.jpg)

Notice, though, that the connector, two resistors, and transistor that make up the switch are not supplied; _these components must be added in order to use the "FAN" connector output._ The following images and table give the schematic for the fan output, and the placement of the components on the circuit board, along with a parts list. Be sure to mount the transistor (Q3) upside down. This corrects what appears to be a layout error on the circuit board.

<img alt="fan output, populated" src="fan1-parts-MatthewUpps.jpg" width="40%" />
<img alt="fan output, schematic" src="fan1-schematic-mulcmu.png" width="58%" />

(trying to add image, sorry if it breaks things ;~;)


![Component Placement Visualization](https://user-images.githubusercontent.com/70295538/161037636-b39c23e4-af0e-48fb-8ae4-d00aa3fd36e0.jpg)

[Original Image Size](user-images.githubusercontent.com/1350411/131216254-cf9f8bec-68c0-4e87-982e-7372a3ce2920.jpg)


(trying to add image, sorry if it breaks things ;~;)

#### Parts List
|id|description|package|note|
|-|-|-|-|
|R41| 24&ohm; resistor  |SMD 0603| _10&ohm; - 100&ohm; should work_ | 
|R42| 10k&ohm; resistor |SMD 0603| |
|Q3 | AO3402 (A29T) N-channel MOSFET |SOT-23| ___mounted upside down!___ |
|FAN| B2B-XH-A shrouded header |through-hole| |

#### Using the extra FAN

In the firmware, in Marlin terms, this extra fan is considered `FAN1` (the stock fan is `FAN0`). The G/M-code commands, `M106` (set fan speed) and `M107` (stop fan), control both fans. To set the extra fan (`FAN1`) speed, use `M106 P1 S<speed>` where <speed> is 0 to 255. To stop the extra fan, use `M107 P1`. Likewise to control the original fan (`FAN0`) substitute `P0` for `P1` or omit the `P` option altogether.

#### More

More discussion about the extra FAN can be found is issue [#76, FAN needs support](https://github.com/aegean-odyssey/mpmd_marlin_1.1.x/issues/76).