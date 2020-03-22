### Probe Compensation Note

[`Probe Patch`](#probe-patch)
[`Derivation`](#derivation)
[`Simple Model`](#simple-probe-model)
[`Improved Model`](#improved-probe-model)
[`Results`](#results)
[`What's Next?`](#whats-next)

The Monoprice MP Mini Delta 3d printer uses the nozzle and three (3) switches attached to the printer's build plate to implement a Z-probe function. This function is used to automatically calibrate the printer and to create its automatic bed leveling mesh. 

It's a simple way to use the nozzle as a z-probe, but the probe's z offset varies with the probe's x,y position. Marlin firmware, though, assumes that the probe's z-offset is constant and knows nothing about this type of probe.

My thought was that we could modify Marlin firmware to more accurately model this printer's z-probe mechanism with the goal to improve the firmware's auto-calibration command (G33) and to improve its auto bed leveling command (G29). Here are some notes about the implementation.

___[spoiler alert!]___ 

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

With a little assist from [maxima](http://maxima.sourceforge.net/), we can derive the plane equations and a probe model, that is, the action of the nozzle tapping on the build plate.

#### Switch Locations

###### /* (effective) radius of bed switches in opened and closed states  (mm) */ 

![{\it ENDCAP\_RADIUS}=65.0](https://render.githubusercontent.com/render/math?math=%7B%5Cit%20ENDCAP%5C_RADIUS%7D%3D65.0)

![{\it SWITCH\_RADIUS}=50.0](https://render.githubusercontent.com/render/math?math=%7B%5Cit%20SWITCH%5C_RADIUS%7D%3D50.0)

###### /* switch travel (mm) */

![\mathit{SWITCH\_ TRAVEL}=-0.5](https://render.githubusercontent.com/render/math?math=%5Cmathit%7BSWITCH%5C_%20TRAVEL%7D%3D-0.5)

###### /* center area where 3 switches are depressed (radius, mm) \*\/<br/>\/\* Note: this value is more or less a \"guess\". */

![\mathit{CENTER\_ RADIUS}=25.0](https://render.githubusercontent.com/render/math?math=%5Cmathit%7BCENTER%5C_%20RADIUS%7D%3D25.0)

###### /* ± area where 2 switches are depressed (angle, degrees) \*\/<br/>\/\* Note: this value is more or less a \"guess\". */

![\mathit{SWITCHx2\_ AREA}=10.0](https://render.githubusercontent.com/render/math?math=%5Cmathit%7BSWITCHx2%5C_%20AREA%7D%3D10.0)

###### /* orientation of the three bed switches around the z-axis  (°) */

![{{\theta }_A}=90](https://render.githubusercontent.com/render/math?math=%7B%7B%5Ctheta%20%7D_A%7D%3D90)

![{{\theta }_B}=210](https://render.githubusercontent.com/render/math?math=%7B%7B%5Ctheta%20%7D_B%7D%3D210)

![{{\theta }_C}=330](https://render.githubusercontent.com/render/math?math=%7B%7B%5Ctheta%20%7D_C%7D%3D330)

###### 

![\operatorname{rad}\left( \theta \right) :=\frac{\pi}{180}\, \theta](https://render.githubusercontent.com/render/math?math=%5Crad%5Cleft(%20%5Ctheta%20%5Cright)%20%3A%3D%5Cfrac%7B%5Cpi%7D%7B180%7D%5C%2C%20%5Ctheta)

![\X\left( r,\theta \right) :=r \cos{\left( \rad\left( \theta \right) \right) }](https://render.githubusercontent.com/render/math?math=%5CX%5Cleft(%20r%2C%5Ctheta%20%5Cright)%20%3A%3Dr%20%5Ccos%7B%5Cleft(%20%5Crad%5Cleft(%20%5Ctheta%20%5Cright)%20%5Cright)%20%7D)

![\Y\left( r,\theta \right) :=r \sin{\left( \rad\left( \theta \right) \right) }](https://render.githubusercontent.com/render/math?math=%5CY%5Cleft(%20r%2C%5Ctheta%20%5Cright)%20%3A%3Dr%20%5Csin%7B%5Cleft(%20%5Crad%5Cleft(%20%5Ctheta%20%5Cright)%20%5Cright)%20%7D)

###### /* coordinates for each bed switch when opened, R = ENDCAP_RADIUS */

![{A_{\mathit{opened}}}=\[\X\left( \mathit{ENDCAP\_ RADIUS},{{\theta }_A}\right) ,\Y\left( \mathit{ENDCAP\_ RADIUS},{{\theta }_A}\right) ,0.0\]](https://render.githubusercontent.com/render/math?math=%7BA_%7B%5Cmathit%7Bopened%7D%7D%7D%3D%5B%5CX%5Cleft(%20%5Cmathit%7BENDCAP%5C_%20RADIUS%7D%2C%7B%7B%5Ctheta%20%7D_A%7D%5Cright)%20%2C%5CY%5Cleft(%20%5Cmathit%7BENDCAP%5C_%20RADIUS%7D%2C%7B%7B%5Ctheta%20%7D_A%7D%5Cright)%20%2C0.0%5D)

![{B_{\mathit{opened}}}=\[\X\left( \mathit{ENDCAP\_ RADIUS},{{\theta }_B}\right) ,\Y\left( \mathit{ENDCAP\_ RADIUS},{{\theta }_B}\right) ,0.0\]](https://render.githubusercontent.com/render/math?math=%7BB_%7B%5Cmathit%7Bopened%7D%7D%7D%3D%5B%5CX%5Cleft(%20%5Cmathit%7BENDCAP%5C_%20RADIUS%7D%2C%7B%7B%5Ctheta%20%7D_B%7D%5Cright)%20%2C%5CY%5Cleft(%20%5Cmathit%7BENDCAP%5C_%20RADIUS%7D%2C%7B%7B%5Ctheta%20%7D_B%7D%5Cright)%20%2C0.0%5D)

![{C_{\mathit{opened}}}=\[\X\left( \mathit{ENDCAP\_ RADIUS},{{\theta }_C}\right) ,\Y\left( \mathit{ENDCAP\_ RADIUS},{{\theta }_C}\right) ,0.0\]](https://render.githubusercontent.com/render/math?math=%7BC_%7B%5Cmathit%7Bopened%7D%7D%7D%3D%5B%5CX%5Cleft(%20%5Cmathit%7BENDCAP%5C_%20RADIUS%7D%2C%7B%7B%5Ctheta%20%7D_C%7D%5Cright)%20%2C%5CY%5Cleft(%20%5Cmathit%7BENDCAP%5C_%20RADIUS%7D%2C%7B%7B%5Ctheta%20%7D_C%7D%5Cright)%20%2C0.0%5D)

###### /* coordinates for each bed switch when closed, R = SWITCH_RADIUS */

![{A_{\mathit{closed}}}=\[\X\left( \mathit{SWITCH\_ RADIUS},{{\theta }_A}\right) ,\Y\left( \mathit{SWITCH\_ RADIUS},{{\theta }_A}\right) ,\mathit{SWITCH\_ TRAVEL}\]](https://render.githubusercontent.com/render/math?math=%7BA_%7B%5Cmathit%7Bclosed%7D%7D%7D%3D%5B%5CX%5Cleft(%20%5Cmathit%7BSWITCH%5C_%20RADIUS%7D%2C%7B%7B%5Ctheta%20%7D_A%7D%5Cright)%20%2C%5CY%5Cleft(%20%5Cmathit%7BSWITCH%5C_%20RADIUS%7D%2C%7B%7B%5Ctheta%20%7D_A%7D%5Cright)%20%2C%5Cmathit%7BSWITCH%5C_%20TRAVEL%7D%5D)

![{B_{\mathit{closed}}}=\[\X\left( \mathit{SWITCH\_ RADIUS},{{\theta }_B}\right) ,\Y\left( \mathit{SWITCH\_ RADIUS},{{\theta }_B}\right) ,\mathit{SWITCH\_ TRAVEL}\]](https://render.githubusercontent.com/render/math?math=%7BB_%7B%5Cmathit%7Bclosed%7D%7D%7D%3D%5B%5CX%5Cleft(%20%5Cmathit%7BSWITCH%5C_%20RADIUS%7D%2C%7B%7B%5Ctheta%20%7D_B%7D%5Cright)%20%2C%5CY%5Cleft(%20%5Cmathit%7BSWITCH%5C_%20RADIUS%7D%2C%7B%7B%5Ctheta%20%7D_B%7D%5Cright)%20%2C%5Cmathit%7BSWITCH%5C_%20TRAVEL%7D%5D)

![{C_{\mathit{closed}}}=\[\X\left( \mathit{SWITCH\_ RADIUS},{{\theta }_C}\right) ,\Y\left( \mathit{SWITCH\_ RADIUS},{{\theta }_C}\right) ,\mathit{SWITCH\_ TRAVEL}\]](https://render.githubusercontent.com/render/math?math=%7BC_%7B%5Cmathit%7Bclosed%7D%7D%7D%3D%5B%5CX%5Cleft(%20%5Cmathit%7BSWITCH%5C_%20RADIUS%7D%2C%7B%7B%5Ctheta%20%7D_C%7D%5Cright)%20%2C%5CY%5Cleft(%20%5Cmathit%7BSWITCH%5C_%20RADIUS%7D%2C%7B%7B%5Ctheta%20%7D_C%7D%5Cright)%20%2C%5Cmathit%7BSWITCH%5C_%20TRAVEL%7D%5D)

#### Bed Orientations

###### /* three (generic) points to define a plane */

![A=\left\[ {\it Ax} , {\it Ay} , {\it Az} \right\]](https://render.githubusercontent.com/render/math?math=A%3D%5Cleft%5B%20%7B%5Cit%20Ax%7D%20%2C%20%7B%5Cit%20Ay%7D%20%2C%20%7B%5Cit%20Az%7D%20%5Cright%5D)

![B=\left\[ {\it Bx} , {\it By} , {\it Bz} \right\]](https://render.githubusercontent.com/render/math?math=B%3D%5Cleft%5B%20%7B%5Cit%20Bx%7D%20%2C%20%7B%5Cit%20By%7D%20%2C%20%7B%5Cit%20Bz%7D%20%5Cright%5D)

![C=\left\[ {\it Cx} , {\it Cy} , {\it Cz} \right\]](https://render.githubusercontent.com/render/math?math=C%3D%5Cleft%5B%20%7B%5Cit%20Cx%7D%20%2C%20%7B%5Cit%20Cy%7D%20%2C%20%7B%5Cit%20Cz%7D%20%5Cright%5D)

###### /* an equation for a plane in x, y, z from vectors, u-w and v-w */

![\P\left( w,v,u\right) :=\ev\left( n\mathit{ . }\[x,y,z\]-n\mathit{ . }w=0,n=\express\left( \left( u-w\right) \mbox{\sim  }\left( v-w\right) \right) \right)](https://render.githubusercontent.com/render/math?math=%5CP%5Cleft(%20w%2Cv%2Cu%5Cright)%20%3A%3D%5Cev%5Cleft(%20n%5Cmathit%7B%20.%20%7D%5Bx%2Cy%2Cz%5D-n%5Cmathit%7B%20.%20%7Dw%3D0%2Cn%3D%5Cexpress%5Cleft(%20%5Cleft(%20u-w%5Cright)%20%5Cmbox%7B%5Csim%20%20%7D%5Cleft(%20v-w%5Cright)%20%5Cright)%20%5Cright))

###### /* PLANE: a x + b y + c z + d = 0 */

![\tag{PLANE} a x+b y+c z+d=0](https://render.githubusercontent.com/render/math?math=%5Ctag%7BPLANE%7D%20a%20x%2Bb%20y%2Bc%20z%2Bd%3D0)

![where](https://render.githubusercontent.com/render/math?math=%5Cwhere)

![\begin{align*}a=\left( \mathit{Bz}-\mathit{Az}\right) \, \left( \mathit{Cy}-\mathit{Ay}\right) -\left( \mathit{By}-\mathit{Ay}\right) \, \left( \mathit{Cz}-\mathit{Az}\right) \end{align*}](https://render.githubusercontent.com/render/math?math=%5Cbegin%7Balign*%7Da%3D%5Cleft(%20%5Cmathit%7BBz%7D-%5Cmathit%7BAz%7D%5Cright)%20%5C%2C%20%5Cleft(%20%5Cmathit%7BCy%7D-%5Cmathit%7BAy%7D%5Cright)%20-%5Cleft(%20%5Cmathit%7BBy%7D-%5Cmathit%7BAy%7D%5Cright)%20%5C%2C%20%5Cleft(%20%5Cmathit%7BCz%7D-%5Cmathit%7BAz%7D%5Cright)%20%5Cend%7Balign*%7D)

![\begin{align*}b=\left( \mathit{Bx}-\mathit{Ax}\right) \, \left( \mathit{Cz}-\mathit{Az}\right) -\left( \mathit{Bz}-\mathit{Az}\right) \, \left( \mathit{Cx}-\mathit{Ax}\right) \end{align*}](https://render.githubusercontent.com/render/math?math=%5Cbegin%7Balign*%7Db%3D%5Cleft(%20%5Cmathit%7BBx%7D-%5Cmathit%7BAx%7D%5Cright)%20%5C%2C%20%5Cleft(%20%5Cmathit%7BCz%7D-%5Cmathit%7BAz%7D%5Cright)%20-%5Cleft(%20%5Cmathit%7BBz%7D-%5Cmathit%7BAz%7D%5Cright)%20%5C%2C%20%5Cleft(%20%5Cmathit%7BCx%7D-%5Cmathit%7BAx%7D%5Cright)%20%5Cend%7Balign*%7D)

![\begin{align*}c=\left( \mathit{By}-\mathit{Ay}\right) \, \left( \mathit{Cx}-\mathit{Ax}\right) -\left( \mathit{Bx}-\mathit{Ax}\right) \, \left( \mathit{Cy}-\mathit{Ay}\right) \end{align*}](https://render.githubusercontent.com/render/math?math=%5Cbegin%7Balign*%7Dc%3D%5Cleft(%20%5Cmathit%7BBy%7D-%5Cmathit%7BAy%7D%5Cright)%20%5C%2C%20%5Cleft(%20%5Cmathit%7BCx%7D-%5Cmathit%7BAx%7D%5Cright)%20-%5Cleft(%20%5Cmathit%7BBx%7D-%5Cmathit%7BAx%7D%5Cright)%20%5C%2C%20%5Cleft(%20%5Cmathit%7BCy%7D-%5Cmathit%7BAy%7D%5Cright)%20%5Cend%7Balign*%7D)

![\begin{align*}d = & -\mathit{Ax}\, \left( \left( \mathit{Bz}-\mathit{Az}\right) \, \left( \mathit{Cy}-\mathit{Ay}\right) -\left( \mathit{By}-\mathit{Ay}\right) \, \left( \mathit{Cz}-\mathit{Az}\right) \right)\\ &-\mathit{Ay}\, \left( \left( \mathit{Bx}-\mathit{Ax}\right) \, \left( \mathit{Cz}-\mathit{Az}\right) -\left( \mathit{Bz}-\mathit{Az}\right) \, \left( \mathit{Cx}-\mathit{Ax}\right) \right)\\ &-\mathit{Az}\, \left( \left( \mathit{By}-\mathit{Ay}\right) \, \left( \mathit{Cx}-\mathit{Ax}\right) -\left( \mathit{Bx}-\mathit{Ax}\right) \, \left( \mathit{Cy}-\mathit{Ay}\right) \right) \end{align*}](https://render.githubusercontent.com/render/math?math=%5Cbegin%7Balign*%7Dd%20%3D%20%26%20-%5Cmathit%7BAx%7D%5C%2C%20%5Cleft(%20%5Cleft(%20%5Cmathit%7BBz%7D-%5Cmathit%7BAz%7D%5Cright)%20%5C%2C%20%5Cleft(%20%5Cmathit%7BCy%7D-%5Cmathit%7BAy%7D%5Cright)%20-%5Cleft(%20%5Cmathit%7BBy%7D-%5Cmathit%7BAy%7D%5Cright)%20%5C%2C%20%5Cleft(%20%5Cmathit%7BCz%7D-%5Cmathit%7BAz%7D%5Cright)%20%5Cright)%5C%5C%20%26-%5Cmathit%7BAy%7D%5C%2C%20%5Cleft(%20%5Cleft(%20%5Cmathit%7BBx%7D-%5Cmathit%7BAx%7D%5Cright)%20%5C%2C%20%5Cleft(%20%5Cmathit%7BCz%7D-%5Cmathit%7BAz%7D%5Cright)%20-%5Cleft(%20%5Cmathit%7BBz%7D-%5Cmathit%7BAz%7D%5Cright)%20%5C%2C%20%5Cleft(%20%5Cmathit%7BCx%7D-%5Cmathit%7BAx%7D%5Cright)%20%5Cright)%5C%5C%20%26-%5Cmathit%7BAz%7D%5C%2C%20%5Cleft(%20%5Cleft(%20%5Cmathit%7BBy%7D-%5Cmathit%7BAy%7D%5Cright)%20%5C%2C%20%5Cleft(%20%5Cmathit%7BCx%7D-%5Cmathit%7BAx%7D%5Cright)%20-%5Cleft(%20%5Cmathit%7BBx%7D-%5Cmathit%7BAx%7D%5Cright)%20%5C%2C%20%5Cleft(%20%5Cmathit%7BCy%7D-%5Cmathit%7BAy%7D%5Cright)%20%5Cright)%20%5Cend%7Balign*%7D)

###### /* seven (7) possible plane orientations for the bed */

![{P_{\mathit{XY}}}\left( w,v,u\right) :=\ev\left( \rhs\left( \first\left( \solve\left( \P\left( w,v,u\right) ,z\right) \right) \right) ,\mathit{expand},\mathit{numer}\right)](https://render.githubusercontent.com/render/math?math=%7BP_%7B%5Cmathit%7BXY%7D%7D%7D%5Cleft(%20w%2Cv%2Cu%5Cright)%20%3A%3D%5Cev%5Cleft(%20%5Crhs%5Cleft(%20%5Cfirst%5Cleft(%20%5Csolve%5Cleft(%20%5CP%5Cleft(%20w%2Cv%2Cu%5Cright)%20%2Cz%5Cright)%20%5Cright)%20%5Cright)%20%2C%5Cmathit%7Bexpand%7D%2C%5Cmathit%7Bnumer%7D%5Cright))

![{P_0}\left( x,y\right) :={P_{\mathit{XY}}}\left( {A_{\mathit{closed}}},{B_{\mathit{closed}}},{C_{\mathit{closed}}}\right)](https://render.githubusercontent.com/render/math?math=%7BP_0%7D%5Cleft(%20x%2Cy%5Cright)%20%3A%3D%7BP_%7B%5Cmathit%7BXY%7D%7D%7D%5Cleft(%20%7BA_%7B%5Cmathit%7Bclosed%7D%7D%7D%2C%7BB_%7B%5Cmathit%7Bclosed%7D%7D%7D%2C%7BC_%7B%5Cmathit%7Bclosed%7D%7D%7D%5Cright))

![{P_1}\left( x,y\right) :={P_{\mathit{XY}}}\left( {A_{\mathit{closed}}},{B_{\mathit{opened}}},{C_{\mathit{opened}}}\right)](https://render.githubusercontent.com/render/math?math=%7BP_1%7D%5Cleft(%20x%2Cy%5Cright)%20%3A%3D%7BP_%7B%5Cmathit%7BXY%7D%7D%7D%5Cleft(%20%7BA_%7B%5Cmathit%7Bclosed%7D%7D%7D%2C%7BB_%7B%5Cmathit%7Bopened%7D%7D%7D%2C%7BC_%7B%5Cmathit%7Bopened%7D%7D%7D%5Cright))

![{P_2}\left( x,y\right) :={P_{\mathit{XY}}}\left( {A_{\mathit{closed}}},{B_{\mathit{closed}}},{C_{\mathit{opened}}}\right)](https://render.githubusercontent.com/render/math?math=%7BP_2%7D%5Cleft(%20x%2Cy%5Cright)%20%3A%3D%7BP_%7B%5Cmathit%7BXY%7D%7D%7D%5Cleft(%20%7BA_%7B%5Cmathit%7Bclosed%7D%7D%7D%2C%7BB_%7B%5Cmathit%7Bclosed%7D%7D%7D%2C%7BC_%7B%5Cmathit%7Bopened%7D%7D%7D%5Cright))

![{P_3}\left( x,y\right) :={P_{\mathit{XY}}}\left( {A_{\mathit{opened}}},{B_{\mathit{closed}}},{C_{\mathit{opened}}}\right)](https://render.githubusercontent.com/render/math?math=%7BP_3%7D%5Cleft(%20x%2Cy%5Cright)%20%3A%3D%7BP_%7B%5Cmathit%7BXY%7D%7D%7D%5Cleft(%20%7BA_%7B%5Cmathit%7Bopened%7D%7D%7D%2C%7BB_%7B%5Cmathit%7Bclosed%7D%7D%7D%2C%7BC_%7B%5Cmathit%7Bopened%7D%7D%7D%5Cright))

![{P_4}\left( x,y\right) :={P_{\mathit{XY}}}\left( {A_{\mathit{opened}}},{B_{\mathit{closed}}},{C_{\mathit{closed}}}\right)](https://render.githubusercontent.com/render/math?math=%7BP_4%7D%5Cleft(%20x%2Cy%5Cright)%20%3A%3D%7BP_%7B%5Cmathit%7BXY%7D%7D%7D%5Cleft(%20%7BA_%7B%5Cmathit%7Bopened%7D%7D%7D%2C%7BB_%7B%5Cmathit%7Bclosed%7D%7D%7D%2C%7BC_%7B%5Cmathit%7Bclosed%7D%7D%7D%5Cright))

![{P_5}\left( x,y\right) :={P_{\mathit{XY}}}\left( {A_{\mathit{opened}}},{B_{\mathit{opened}}},{C_{\mathit{closed}}}\right)](https://render.githubusercontent.com/render/math?math=%7BP_5%7D%5Cleft(%20x%2Cy%5Cright)%20%3A%3D%7BP_%7B%5Cmathit%7BXY%7D%7D%7D%5Cleft(%20%7BA_%7B%5Cmathit%7Bopened%7D%7D%7D%2C%7BB_%7B%5Cmathit%7Bopened%7D%7D%7D%2C%7BC_%7B%5Cmathit%7Bclosed%7D%7D%7D%5Cright))

![{P_6}\left( x,y\right) :={P_{\mathit{XY}}}\left( {A_{\mathit{closed}}},{B_{\mathit{opened}}},{C_{\mathit{closed}}}\right)](https://render.githubusercontent.com/render/math?math=%7BP_6%7D%5Cleft(%20x%2Cy%5Cright)%20%3A%3D%7BP_%7B%5Cmathit%7BXY%7D%7D%7D%5Cleft(%20%7BA_%7B%5Cmathit%7Bclosed%7D%7D%7D%2C%7BB_%7B%5Cmathit%7Bopened%7D%7D%7D%2C%7BC_%7B%5Cmathit%7Bclosed%7D%7D%7D%5Cright))

#### Simple Probe Model

The three (3) bed switches are wired in parallel, so any single switch closure signals that the probe (i.e., the nozzle) has touched the bed. With only one switch closure the bed can be in one of three orientations. Here is a simple model of this only one switch closed idea.

###### /* simple bed switch model where only one switch is depressed */

![\begin{align*}{{\mathit{PROBE}}_S}\left( x,y\right) :=\min\left( {P_1}\left( x,y\right) ,{P_3}\left( x,y\right) ,{P_5}\left( x,y\right) \right) \end{align*}](https://render.githubusercontent.com/render/math?math=%5Cbegin%7Balign*%7D%7B%7B%5Cmathit%7BPROBE%7D%7D_S%7D%5Cleft(%20x%2Cy%5Cright)%20%3A%3D%5Cmin%5Cleft(%20%7BP_1%7D%5Cleft(%20x%2Cy%5Cright)%20%2C%7BP_3%7D%5Cleft(%20x%2Cy%5Cright)%20%2C%7BP_5%7D%5Cleft(%20x%2Cy%5Cright)%20%5Cright)%20%5Cend%7Balign*%7D)

![Simple](https://github.com/aegean-odyssey/mpmd_marlin_1.1.x/wiki/probe_model_simple.png)

#### Improved Probe Model

Watching the printer, it's pretty clear that the "one switch closed, two switches fully open (no switch travel)" assumption is not correct -- that in somes cases, more than one switch may be closing (or close to closing). To approximate this condition, we use bed orientations that include 1, 2, or 3 switch closures in the model. Of course, this too is not correct since any one switch closure signals that the probe has touched the build plate. The hope here is that including all orientations that have at least one switch closure provides a better model than the simple model. Here is the improved model.

###### /* bed switch model where 1, 2, or 3  switches are depressed */

![\begin{align*}{PROBE}\left( x,y\right) & :=\\  &/* evaluate \enspace sequentially */\\ &{P_0}\left( x,y\right) \quad{if}\quad \sqrt{{{y}^{2}}+{{x}^{2}}}\lt \mathit{CENTER\_ RADIUS}\\ &{P_4}\left( x,y\right) \quad{if}\quad \atan2\left( x,y\right) \leq-\rad\left( 180.0-\mathit{SWITCHx2\_ AREA}\right)\\ &{P_3}\left( x,y\right) \quad{if}\quad \atan2\left( x,y\right) \leq -\rad\left( 60.0+\mathit{SWITCHx2\_ AREA}\right)\\ &{P_2}\left( x,y\right) \quad{if}\quad \atan2\left( x,y\right) \leq -\rad\left( 60.0-\mathit{SWITCHx2\_ AREA}\right)\\ &{P_1}\left( x,y\right) \quad{if}\quad \atan2\left( x,y\right) \leq -\rad\left( 0.0\right)\\ &{P_4}\left( x,y\right) \quad{if}\quad \atan2\left( x,y\right) \geq +\rad\left( 180.0-\mathit{SWITCHx2\_ AREA}\right)\\ &{P_5}\left( x,y\right) \quad{if}\quad \atan2\left( x,y\right) \geq +\rad\left( 60.0+ \mathit{SWITCHx2\_ AREA}\right)\\ &{P_6}\left( x,y\right) \quad{if}\quad \atan2\left( x,y\right) \geq +\rad\left( 60.0-\mathit{SWITCHx2\_ AREA}\right)\\ &{P_1}\left( x,y\right) \quad{if}\quad \atan2\left( x,y\right) \geq +\rad\left( 0.0\right) \end{align*}](https://render.githubusercontent.com/render/math?math=%5Cbegin%7Balign*%7D%7BPROBE%7D%5Cleft(%20x%2Cy%5Cright)%20%26%20%3A%3D%5C%5C%20%20%26%2F*%20evaluate%20%5Censpace%20sequentially%20*%2F%5C%5C%20%26%7BP_0%7D%5Cleft(%20x%2Cy%5Cright)%20%5Cquad%7Bif%7D%5Cquad%20%5Csqrt%7B%7B%7By%7D%5E%7B2%7D%7D%2B%7B%7Bx%7D%5E%7B2%7D%7D%7D%5Clt%20%5Cmathit%7BCENTER%5C_%20RADIUS%7D%5C%5C%20%26%7BP_4%7D%5Cleft(%20x%2Cy%5Cright)%20%5Cquad%7Bif%7D%5Cquad%20%5Catan2%5Cleft(%20x%2Cy%5Cright)%20%5Cleq-%5Crad%5Cleft(%20180.0-%5Cmathit%7BSWITCHx2%5C_%20AREA%7D%5Cright)%5C%5C%20%26%7BP_3%7D%5Cleft(%20x%2Cy%5Cright)%20%5Cquad%7Bif%7D%5Cquad%20%5Catan2%5Cleft(%20x%2Cy%5Cright)%20%5Cleq%20-%5Crad%5Cleft(%2060.0%2B%5Cmathit%7BSWITCHx2%5C_%20AREA%7D%5Cright)%5C%5C%20%26%7BP_2%7D%5Cleft(%20x%2Cy%5Cright)%20%5Cquad%7Bif%7D%5Cquad%20%5Catan2%5Cleft(%20x%2Cy%5Cright)%20%5Cleq%20-%5Crad%5Cleft(%2060.0-%5Cmathit%7BSWITCHx2%5C_%20AREA%7D%5Cright)%5C%5C%20%26%7BP_1%7D%5Cleft(%20x%2Cy%5Cright)%20%5Cquad%7Bif%7D%5Cquad%20%5Catan2%5Cleft(%20x%2Cy%5Cright)%20%5Cleq%20-%5Crad%5Cleft(%200.0%5Cright)%5C%5C%20%26%7BP_4%7D%5Cleft(%20x%2Cy%5Cright)%20%5Cquad%7Bif%7D%5Cquad%20%5Catan2%5Cleft(%20x%2Cy%5Cright)%20%5Cgeq%20%2B%5Crad%5Cleft(%20180.0-%5Cmathit%7BSWITCHx2%5C_%20AREA%7D%5Cright)%5C%5C%20%26%7BP_5%7D%5Cleft(%20x%2Cy%5Cright)%20%5Cquad%7Bif%7D%5Cquad%20%5Catan2%5Cleft(%20x%2Cy%5Cright)%20%5Cgeq%20%2B%5Crad%5Cleft(%2060.0%2B%20%5Cmathit%7BSWITCHx2%5C_%20AREA%7D%5Cright)%5C%5C%20%26%7BP_6%7D%5Cleft(%20x%2Cy%5Cright)%20%5Cquad%7Bif%7D%5Cquad%20%5Catan2%5Cleft(%20x%2Cy%5Cright)%20%5Cgeq%20%2B%5Crad%5Cleft(%2060.0-%5Cmathit%7BSWITCHx2%5C_%20AREA%7D%5Cright)%5C%5C%20%26%7BP_1%7D%5Cleft(%20x%2Cy%5Cright)%20%5Cquad%7Bif%7D%5Cquad%20%5Catan2%5Cleft(%20x%2Cy%5Cright)%20%5Cgeq%20%2B%5Crad%5Cleft(%200.0%5Cright)%20%5Cend%7Balign*%7D)

![Improved](https://github.com/aegean-odyssey/mpmd_marlin_1.1.x/wiki/probe_model_improved.png)

### Results

We test the firmware's auto-calibration and the probe compensation on a 3d printer fitted with a glass plate. We use the `AUTO_CALIBRATE.gcode` command in the setup_gcode directory on the micro SD card. This command performs the `G33` auto-calibration plus the `G29` auto bed leveling, and then uses the custom `G29 C1` to fit a plane to the existing bed level data. The output of these commands is written to the `CALIBRAT.TXT` file on the micro SD card.

In the first test, the `M111_S128.gcode` disables the probe compensation. 

###### Test#1 - calibration ___without___ probe compensation

```
/setup_gcode/M502_FACTORY.gcode    ; restore to factory settings
/setup_gcode/M111_S128.gcode       ; debug, disable probe compensation
/setup_gcode/AUTO_CALIBRATE.gcode  ; writes results to /CALIBRAT.TXT
```
|||
|:-:|:-:|
|![bed without probe fix](https://github.com/aegean-odyssey/mpmd_marlin_1.1.x/wiki/ac-debug.png)|![lsf without probe fix](https://github.com/aegean-odyssey/mpmd_marlin_1.1.x/wiki/ac-debug-lsf.png)|
|`bed level probe`|`least squares plane fit`|

One would expect that the plot of the bed (with compensation disabled) to look something like the plot of the improved probe model. A quick visual comparison of the two plots shows only a "hint" of similarity. Since the printer under test has a glass print surface, we'd expect that the true bed is actually some kind of tilted plane. The least squares fit of a plane to the data indicates that the bed is slightly tilted from the lower left to the upper right. When printing, though, this does not seem to be the case. 

###### Test#2 - calibration ___with___ probe compensation

```
/setup_gcode/M502_FACTORY.gcode    ; restore to factory settings
/setup_gcode/AUTO_CALIBRATE.gcode  ; writes results to /CALIBRAT.TXT
```
|||
|:-:|:-:|
|![bed with probe fix](https://github.com/aegean-odyssey/mpmd_marlin_1.1.x/wiki/ac-probe.png)|![lsf with probe fix](https://github.com/aegean-odyssey/mpmd_marlin_1.1.x/wiki/ac-probe-lsf.png)|
|`bed level probe`|`least squares plane fit`|

Using the probe compensation during the calibration procedure provides _slightly_ more uniform bed level data, but the results are marginal at best. Again with a glass print surface, we'd expect this bed level probe plot (with probe compensation) to be some kind of tilted plane. The least squares fit of a plane to the data shows the tilt of the bed now from upper left to lower right, and this tilt is more in keeping with our experience when actually printing.

### What's Next?

So far, the results are disappointing -- and a bit confusing. The measurements across the bed are inconsistent, but repeatable. Likewise, the calibration data are mediocre, but the machine prints quite well and reliably (on our sample of three machines). So, what gives?

Clearly, the model developed for the probe compensation is lacking. Perhaps this model can be improved further, but I think improving the probe compensation is only part of an overall solution. Perhaps changes to the calibration process (avoid probing problem areas on the bed) could minimize errors introduced by the bed probe and improve the calibration results. Also, considering the bed level data, we could employ some kind of post-processing of the data (e.g. least squares plane fit) to generate a consistent and more accurate bed level mesh. Hopefully the combination of these techniques will lead to better results. 

So we have some avenues for further experimentation.
