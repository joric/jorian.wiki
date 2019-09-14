Please refer to https://github.com/joric/jorian/issues/1

#### Version 1.0 PCB issues

* Breakable parts are hard to break without incisions, need mouse bites (plate cutouts too)
* If you're soldering side parts without double row headers, solder leaks through the holes
* Small clearance between switch pads in footprints (works fine, maybe fix in next version)
* Li-Po charger mounting holes are about 0.1mm off (not really a problem, but could be fixed)
* Li-Po solder jumpers on the back side of the PCB are messed up (fixable with wire jumpers)

#### Battery leak

It's been recently discovered that battery could leak from LEDs (apparently there's still current when LEDs are off).
All RGB Keyboards are affected (Corne, Helidox, etc.). According to specs, ws2812 LEDs draw 1mA of current when off:

* https://cdn-shop.adafruit.com/product-files/1138/SK6812+LED+datasheet+.pdf
* https://www.pjrc.com/how-much-current-do-ws2812-neopixel-leds-really-use/

LED's should have a dedicated power line that could be switched off (e.g. with with mosfet).
You could also desolder LEDs so the keyboard won't draw more than it needed for the keymatrix.

Possible scheme mod (LVCC is LED VCC line, digital POWER_PIN turns LVCC on with a logical 1):

![](https://i.imgur.com/fe5iJWG.jpg)

Circuitjs simulation: http://tinyurl.com/y4zxoq2r

1. Single N-MOSFET (Si2036) disconnects GND, there's no room for the second GND net. FAIL.
2. Single P-MOSFET (AO3047) disconnects VCC at logical 1, interferes with deep sleep. FAIL.
3. We need a [high-side switch](https://hackaday.com/2015/09/16/learn-and-build-a-high-side-switch/). Two mosfets and a resistor should work just fine.

![](https://i.imgur.com/fsX1edc.jpg)

Possible substitite (IC key/power switch): AP2821, STMPS2151, [G5243A](https://www.aliexpress.com/item/32906275427.html).
