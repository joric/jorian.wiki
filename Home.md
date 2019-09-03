Welcome to the jorian wiki!

## Precompiled binaries

### Radio firmware

Press 3 thumb keys simultaneously to switch between RGB modes. Receiver module firmware is not really modified, but I've added 250k baud support as in [here](https://github.com/reversebias/mitosis/pull/10) for 3.3V Pro Micros.

* [jorian-left.hex](https://github.com/joric/mitosis/raw/jorian-rgb/precompiled/jorian-left.hex)
* [jorian-right.hex](https://github.com/joric/mitosis/raw/jorian-rgb/precompiled/jorian-right.hex)
* [jorian-receiver.hex](https://github.com/joric/mitosis/raw/jorian-rgb/precompiled/jorian-receiver.hex)

### QMK firmware
Added [Jian layout](http://www.keyboard-layout-editor.com/#/gists/4b6c2af67148f58ddd6c6b2976c4370f).
Receiver speed changed to 250k baud as well.

* [mitosis_jorian.hex](https://github.com/joric/qmk_firmware/raw/mitosis-jorian/keyboards/mitosis/keymaps/jorian/precompiled/mitosis_jorian.hex)

## Source code

* https://github.com/joric/mitosis/tree/jorian-rgb (mitosis-keyboard-basic/mitosis-receiver-basic)
* https://github.com/joric/qmk_firmware/tree/mitosis-jorian/keyboards/mitosis/keymaps/jorian

## Instructional Video

[![](http://img.youtube.com/vi/Uoy7foopaZE/0.jpg)](https://youtu.be/Uoy7foopaZE)

Receiver in this video is built from [BlueMicro YJ-14015](https://github.com/jpconstantineau/NRF52-Board/tree/master/YJ-14015) 
and 3.3V Pro Micro (no level shifters or voltage regulators required).

## References

Possible bluetooth firmware: https://github.com/joric/bluetosis/tree/jorian

RGB modes are incomplete. Critical section interferes with radio, should've used radio notification and update on inactivity.
