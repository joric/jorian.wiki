Welcome to the jorian wiki!

## Precompiled binaries

### Radio firmware

Press 3 thumb keys simultaneously to switch between RGB modes

* https://github.com/joric/mitosis/raw/jorian-rgb/precompiled/jorian-left.hex
* https://github.com/joric/mitosis/raw/jorian-rgb/precompiled/jorian-right.hex

Receiver module firmware is not really modified, but I've added 250k baud support as in [here](https://github.com/reversebias/mitosis/pull/10) for 3.3V Pro Micros

* https://github.com/joric/mitosis/raw/jorian-rgb/precompiled/jorian-receiver.hex

### QMK firmware

* [mitosis_jorian.hex](https://github.com/joric/qmk_firmware/raw/mitosis-jorian/keyboards/mitosis/keymaps/jorian/precompiled/mitosis_jorian.hex)

Added Jian layout (see http://www.keyboard-layout-editor.com/#/gists/4b6c2af67148f58ddd6c6b2976c4370f)
Receiver speed changed to 250k baud as well.

## Source code

* https://github.com/joric/mitosis/tree/jorian-rgb/
* https://github.com/joric/qmk_firmware/tree/mitosis-jorian/keyboards/mitosis/keymaps/jorian

## References

See https://github.com/joric/bluetosis/tree/jorian

RGB modes are incomplete. Critical section interferes with radio, should've used radio notification and update on inactivity.

* https://github.com/joric/bluetosis/tree/jorian/
* https://github.com/joric/mitosis/tree/jorian-rgb/