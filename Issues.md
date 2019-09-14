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

Single SOT-23 substitite (high-side power switch): [G5243A](https://www.aliexpress.com/item/32906275427.html) (vanxy store, recommended), AP2821, STMPS2151.
```
1) RT9711
2) STMPS2141, 51, 61, 71
3) FPF2123-FPF2125
4) TPS2041B, 2051B
5) RT9167
6) G5244
7) G5250
8) RT9724
9) G5241
10) G5242, 5243
11) NCP380
12) FP6861
13) RT9706
14) AAT4612
15) AAT4250
16) AAT4610
17) AAT4618
18) NCT3521U
19) MIC5214
20) RT9702
21) PI5PD2051B, 41B
22) PI5PD2061, 65
23) R5524N
24) LN9701
25) AOZ1310
26) YF9001
27) SiP4610
28) AAT4614
29) R5523N
30) SC1301A/B
```