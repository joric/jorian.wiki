# Version 1.0

You can solder two different builds with version 1.0 PCBs (Jorian Christmas Edition):

* Jorian Basic - recommended (uses CR2032 battery, lasts longer, Mitosis with extra keys)
* Jorian RGB (LEDs + chargers + LIR2032) - not recommended (drains the battery, see [[Issues]])

Mind that 03962A chargers don't have power selector so they don't work without the battery.

**WARNING! 03962A charger needs replacing 1.2K resistor with 33K for 45 mAh (LIR2032) batteries!**

![](https://user-images.githubusercontent.com/852547/136074068-6f8b8e7f-edb2-44a1-bdb8-11167ddd5a0f.jpg)

## Soldering

There are three parts: receiver and two keyboard halves. You can skip receiver if you're planning to use [bluetooth firmware](https://github.com/joric/bluetosis).

### Receiver

I used [BlueMicro nRF51 breakout PCB](https://github.com/jpconstantineau/NRF52-Board/tree/master/Misc%20PCBs/YJ-14015), YJ-14015 module and a regular 5V black Pro Micro. 

* Replace 5V regulator with 3.3V regulator (only if you're using 5V Pro Micro)
* Solder 4 pins: VCC, GND, RX and TX (see [mitosis/#10](https://github.com/reversebias/mitosis/pull/10) for details)

![](https://i.imgur.com/Ed3KmLV.jpg)

### Keyboard

* Solder thumb and pinky parts with 2-row headers, make solder bridges to connect the parts
* Solder battery holders (or battery pad jumpers if you want battery between the PCBs)
* Solder the YJ-14015 Bluetooth modules
* Solder battery OR Li-Po jumpers (both sides), solder i2c jumpers (facing up side)

### Next steps are for Jorian RGB only

* Solder LEDs (22 sk6812mini LEDs for each side, see [pictures](https://imgur.com/a/ox6qtGx) for the reference)
* Solder 3.3V regulator (SOT23-5) and two 10 uF capacitors (see Kicad)
* Solder charger jumpers on the bottom plate ([left and right](https://i.imgur.com/m4YsL9f.jpg) PCBs)
* Solder charger jumpers on the top plate for the battery ([left](https://i.imgur.com/A1xyRWA.jpg) and [right](https://i.imgur.com/XuNksij.jpg) plates)
* Solder chargers (03962A, file them if needed), solder B+ and B- pins
* Solder top and bottom plates together via B+ and B- pins

![](https://i.imgur.com/8HH0nLw.png)

Solder jumpers are kind of messed up in 1.0, solder as below (Li-Po charger version only):

![](https://i.imgur.com/m4YsL9f.jpg)

![](https://i.imgur.com/A1xyRWA.jpg)

![](https://i.imgur.com/XuNksij.jpg)

### LED order (start from the center)

![](https://i.imgur.com/F1JsPoi.png)

## References

* https://imgur.com/a/ox6qtGx Jorian pictures gallery on Imgur