# Frequently Asked Questions

## Common Issues
* [I'm getting a Thermal Runaway Protection error with the `-05Alimit` firmware.](#im-getting-a-thermal-runaway-protection-error-with-the--05alimit-firmware)



***
## Common Issues

### I'm getting a Thermal Runaway Protection error with the `-05Alimit` firmware.

Yes, the "thermal runaway" results from a limitation of the `-05Alimit` variant of the firmware.

Since the firmware gives priority to heating the nozzle (hotend), it does not maintain the bed temperature while it heats the nozzle (e.g if the nozzle PID control loop demands 80% of the power, the bed will receive a maximum of 20% of the power regardless what its PID control dictates). If Marlin cannot control the temperature (in this case the bed temperature) within a certain time period, it faults signalling the "thermal runaway" condition. Heating the nozzle first can avoid the situation where there is insufficient (remaining) power to heat the bed.

More discussion in [issue #1](/aegean-odyssey/mpmd_marlin_1.1.x/issues/1).

