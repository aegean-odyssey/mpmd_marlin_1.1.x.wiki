### Choosing the Appropriate Firmware

The file name of the firmware identifies the compile-time options
(described below) chosen for the particular firmware (.bin) file.
Select the variant of firmware that matches your printer's stepper motor
wiring, the power adapter in use, and the desired fan control. 

```
e.g. [mpmd_marlin_1.1.x][-119r06][-SM0001][-ACfan][-05Alimit].bin

note: brackets [] are not part of the file name
```

#### Stepper Motor Directions

Sadly, Monoprice does not seem to configure the stepper motors in its
MP Mini Delta printer in a consistent manner. So far, we've identified
two configurations -- the XYZ motors move in one direction with the
E(xtruder) motor moving in the opposite direction. One can imagine two
more configurations (where all motors move in the same direction) may
be "in the field" as well. To accomodate these configurations, we build
four variations:

* ```-SM0001 - XYZ positive, E negative  (seems to be the 2018 wiring)```
* ```-SM1110 - XYZ negative, E positive  (seems to be the 2019 wiring)```
* ```-SM0000 - XYZ positive, E positive  (we've not seen this, yet)```
* ```-SM1111 - XYZ negative, E negative  (we've not seen this, yet)```

#### Automatic Fan or Part Cooling Fan

The Monoprice MP Mini Delta has one fan that serves as both the hot
end cooling fan and as the part cooling fan. Since Marlin is designed
to drive two separate fans, we provide two variations to designate the
role of the printer's single fan:

* ```-ACfan - the fan operates automatically as the hot end cooling fan```
* ```-PCfan - the fan is controlled (M106/M107) as the part cooling fan```

#### 60W or 120W Power Supply

Monoprice provides a 60W (5A@12v) power adapter to supply power to the
printer. Though the power supply is adequate, it cannot supply power to
heat the hot end and the heated bed at the same time. With a larger
120W (10A@12v) power supply, this restriction does not existed. To
accommodate both scenarios, we've two variations of firmware:

* ```-05Alimit - for use with a 60W (5A@12v) power adapter```
* ```-10Alimit - for use with a 120W (10A@12v) power adapter```
