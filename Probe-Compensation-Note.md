### Probe Compensation Note

The Monoprice MP Mini Delta 3d printer uses the nozzle and three (3) switches attached to the printer's build plate to implement a Z-probe function. This function is used to automatically calibrate the printer and to create its automatic bed leveling mesh. 

It's a simple way to use the nozzle as a z-probe, but the probe's z offset varies with the probe's x,y position. Marlin firmware, though, assumes that the probe's z-offset is constant and knows nothing about this type of probe.

My thought was that we could modify Marlin firmware to more accurately model this printer's z-probe mechanism with the goal to improve the firmware's auto-calibration command (G33) and to improve its auto bed leveling command (G29). Here are some notes about the implementation.

___[spoiler alert]___ 

_It didn't work well -- only a marginal improvement. Definitely a work-in-progress._

### Probe Patch

The Monoprice MP Mini Delta 3d printer employs three (3) mechanical switches under its build plate to detect the nozzle's contact with the build plate. This ability gives the Mini Delta a means for automatic calibration and bed-leveling, by "tapping" the build plate to determine a height (z-axis) value. The technique is flawed, though,
as the build plate tilts during the measurement process. Here we provide an extremely naive model of the measurement error associated with the "tapping" process. The reasoning is as follows:

* Normally, the build plate rests on top of three micro-switches.

* The nozzle presses on the build plate until any one of the three switches makes contact. At this point, the current z-axis position is the build plate height (for a given x and y position).

* There are seven possible orientations of the build plate in which at least one switch is depressed. We make the (probably wrong) simplifying assumption that any swith is at one end of its travel or the other (i.e. the z-axis position at the location of the switch is either zero or its full travel position, nothing in-between).

* All three switches may make contact at the center (x,y = 0,0) of the build plate. The code below uses the radius of the probe's position to the center of the build plate to identify the "all three switches depressed" orientation of the build plate. Otherwise, the angle of the probe's position around the z-axis determines which of the remaining six orientations to use. There are three small regions where two of the three switches are depressed, and three remaining regions where only one of the three switches is depressed.

* The code computes a plane for each orientation. Once the orientation is selected (from the probe's x, y position), the code computes the "expected" z-axis value, z = f(x,y), where f() is the equation of a plane for the selected orientation. This z value represents the measurement (height) error due to the tilt of the build plate.

* Finally, we remove the switch travel from the result to normalize the (height) error to zero at (x:0,y:0). This last step is to mimic an "ideal" probe where the offset is uniform across the bed *AND* in such a way that is backward compatible with the existing calibration procedure for our firmware.

### Derivation

#### Switch Locations

![\mbox{ /* (effective) radius of bed switches in opened and closed states  (mm) */ }](https://render.githubusercontent.com/render/math?math=%5Cmbox%7B%20%2F*%20(effective)%20radius%20of%20bed%20switches%20in%20opened%20and%20closed%20states%20%20(mm)%20*%2F%20%7D)

![{\it ENDCAP\_RADIUS}=65.0](https://render.githubusercontent.com/render/math?math=%7B%5Cit%20ENDCAP%5C_RADIUS%7D%3D65.0)

![{\it SWITCH\_RADIUS}=50.0](https://render.githubusercontent.com/render/math?math=%7B%5Cit%20SWITCH%5C_RADIUS%7D%3D50.0)

![A=\left\[ {\it Ax} , {\it Ay} , {\it Az} \right\]](https://render.githubusercontent.com/render/math?math=A%3D%5Cleft%5B%20%7B%5Cit%20Ax%7D%20%2C%20%7B%5Cit%20Ay%7D%20%2C%20%7B%5Cit%20Az%7D%20%5Cright%5D)

![B=\left\[ {\it Bx} , {\it By} , {\it Bz} \right\]](https://render.githubusercontent.com/render/math?math=B%3D%5Cleft%5B%20%7B%5Cit%20Bx%7D%20%2C%20%7B%5Cit%20By%7D%20%2C%20%7B%5Cit%20Bz%7D%20%5Cright%5D)

![C=\left\[ {\it Cx} , {\it Cy} , {\it Cz} \right\]](https://render.githubusercontent.com/render/math?math=C%3D%5Cleft%5B%20%7B%5Cit%20Cx%7D%20%2C%20%7B%5Cit%20Cy%7D%20%2C%20%7B%5Cit%20Cz%7D%20%5Cright%5D)

### Results

_(more to come)_
