
### `FAN1` Controller Board Mod

As of release `119r16`, the `mpmd_marlin_1.1.x` firmware includes support for a second controllable fan. This fan is attached to the connector labeled "FAN" on the printer's controller board (circled in the image below).

![printer controller board, top-view](fan1-board.jpg)

Notice, though, that the connector, two resistors, and transistor that make up the switch are not supplied; _these components must be added in order to use the "FAN" connector output._ The following images and table give the schematic for the fan output, and the placement of the components on the circuit board, along with a parts list. Be sure to mount the transistor (Q3) upside down. This corrects what appears to be a layout error on the circuit board.

<img alt="fan output, populated" src="fan1-parts-MatthewUpps.jpg" width="40%" />
<img alt="fan output, schematic" src="fan1-schematic-mulcmu.png" width="58%" />

![Component Placement Visualization](https://user-images.githubusercontent.com/70295538/161037636-b39c23e4-af0e-48fb-8ae4-d00aa3fd36e0.jpg)

Component placement visualization created by Matthew Upp at Gigdigit.

[Original Image Size](https://user-images.githubusercontent.com/1350411/131216254-cf9f8bec-68c0-4e87-982e-7372a3ce2920.jpg)


#### Parts List
|ID|Description|Package|Note|Available Source|Minimum Suggested Purchase Quantity|
|-|-|-|-|-|-|
|R41| 24&ohm; resistor  |SMD 0603| _10&ohm; - 100&ohm; should work_ | [118-CR0603-FX-24R0ELFCT-ND](https://www.digikey.com/en/products/detail/bourns-inc/CR0603-FX-24R0ELF/3783877?s=N4IgTCBcDaIIxwBwFoDCAlADANkwZmQDEANZMAFiwFEAZQ1AFWQDkAREAXQF8g) | x10 |
|R42| 10k&ohm; resistor |SMD 0603| | [RMCF0603FT10K0CT-ND‎](https://www.digikey.com/en/products/detail/stackpole-electronics-inc/RMCF0603FT10K0/1761235?s=N4IgTCBcDaIEoFkDCAxADANjQZhQFQEY0BpNJPAWgDkARQOAIQBdAXyA) | x10 |
|Q3 | AO3402 (A29T) N-channel MOSFET |SOT-23| ___mounted upside down!___ | [785-1002-1-ND](https://www.digikey.com/en/products/detail/alpha-omega-semiconductor-inc/AO3402/1855774?s=N4IgTCBcDaIOwA4CsBaAjABg2dKByAIiALoC%2BQA) | x2 |
|FAN| B2B-XH-A shrouded header |through-hole| | [455-2247-ND](https://www.digikey.com/en/products/detail/jst-sales-america-inc/B2B-XH-A-LF-SN/1651045?s=N4IgTCBcDaICwFYEFoxjgdmQOQCIgF0BfIA) | x1 |

When sourcing these components, it's recommended to get multiple of each with the exception of the shrouded header. These parts are incredibly tiny and can be easily lost, or in case of the MOSFET, damaged when bending the leads. While the parts themselves are cheap, shipping will always cost more for replacements should anything happen.

#### Using the extra FAN

In the firmware, in Marlin terms, this extra fan is considered `FAN1` (the stock fan is `FAN0`). The G/M-code commands, `M106` (set fan speed) and `M107` (stop fan), control both fans. To set the extra fan (`FAN1`) speed, use `M106 P1 S<speed>` where <speed> is 0 to 255. To stop the extra fan, use `M107 P1`. Likewise to control the original fan (`FAN0`) substitute `P0` for `P1` or omit the `P` option altogether.

#### More

More discussion about the extra FAN can be found is issue [#76, FAN needs support](https://github.com/aegean-odyssey/mpmd_marlin_1.1.x/issues/76).

[Video documentation of compoents being added.](https://youtu.be/4482tU0Y4C0)