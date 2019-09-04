Please refer to https://github.com/joric/jorian/issues/1

#### Version 1.0 issues

* Breakable parts are impossible to break accurately without incisions, need mouse bites (plate cutouts too)
* If you're soldering extra parts with solder jumpers, solder might leak through the holes to the other side
* LEDs are not flush with the PCB, probaby need 3.7x3.5mm cutouts (file the PCB if you need them flush)
* Very small gap between GND and signal pads for the switches (works fine, maybe fix in the next version)
* Li-Po charger "B-" pad overlaps the battery holder "+", might need a piece of the Kapton tape
* Li-Po charger mounting holes are about 0.1mm off (not really a problem, but should be fixed)
* LEDs are not powering up from the charger without LIR2032 (03962A has Li-Po protection but no power switching)
* **(Major issue) Li-Po charger jumpers on the back side of the PCB are really messed up (fixable with the wire)**

#### Possible future issues
* Battery probably leaks through the turned off LED strip. Maybe add a mosfet to disconnect it altogether.