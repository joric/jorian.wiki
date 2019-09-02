Welcome to the jorian wiki!

### Radio firmware

#### Precompiled binaries

Press 3 thumb keys simultaneously to switch between RGB modes

* https://github.com/joric/mitosis/raw/jorian-rgb/precompiled/jorian-left.hex
* https://github.com/joric/mitosis/raw/jorian-rgb/precompiled/jorian-right.hex

Receiver module firmware is not really modified, but I've added 250k baud support as in [here](https://github.com/reversebias/mitosis/pull/10) for 3.3V Pro Micros

* https://github.com/joric/mitosis/raw/jorian-rgb/precompiled/jorian-receiver.hex

### QMK firmware

* [mitosis_jorian.hex](https://github.com/joric/qmk_firmware/raw/mitosis-jorian/keyboards/mitosis/keymaps/jorian/precompiled/mitosis_jorian.hex)

* https://github.com/joric/qmk_firmware/tree/mitosis-jorian/keyboards/mitosis/keymaps/jorian

#### Source code

* https://github.com/joric/mitosis/blob/jorian-rgb/

## References

See https://github.com/joric/bluetosis/tree/jorian

RGB modes are incomplete. Critical section interferes with radio, should've used radio notification and update on inactivity.

* https://github.com/joric/bluetosis/tree/jorian/
* https://github.com/joric/mitosis/tree/jorian-rgb/