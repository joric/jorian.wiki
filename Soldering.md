# Version 1.0

You can solder two different builds with version 1.0 PCBs (Jorian Christmas Edition):

* Jorian Basic - recommended (uses CR2032 battery, lasts longer, Mitosis with extra keys)
* Jorian RGB (LEDs + Li-Po LIR2032 + Chargers) - not recommended (drains the battery realy fast)

# Soldering

1. Solder thumb and pinky parts with 2-row headers, make solder bridges to connect the parts
2. Solder battery holders before soldering the modules (or not, if you insert battery between pcbs)
3. Solder the Bluetooth modules
4. Solder i2c jumpers
5. Solder battery OR lipo jumpers

Next steps are Jorian RGB only:

6. Solder 3.3V regulator and capacitors (see Kicad)
7. Solder charger jumpers on the bottom plate (check all the traces with multimeter)
8. Solder charger jumpers on the top plate (for the battery)
9. Solder chargers (03962A, file them if needed), solder B+ and B- pins
10. Solder top and bottom together via B+ and B- pins
11. Solder LEDs (22 sk6812mini leds for each side, see pictures for reference)

![](https://i.imgur.com/8HH0nLw.png)

Also see the gallery for the Li-Po charger jumpers:

* [Left top plate](https://i.imgur.com/A1xyRWA.jpg)
* [Right top plate](https://i.imgur.com/XuNksij.jpg)
* [Left and right PCBs](https://i.imgur.com/m4YsL9f.jpg)
