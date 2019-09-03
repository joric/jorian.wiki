Welcome to the jorian wiki!

## Precompiled binaries

### Radio firmware

Press 3 thumb keys simultaneously to switch between RGB modes. Receiver module firmware is not really modified, but I've added 250k baud support as in [here](https://github.com/reversebias/mitosis/pull/10) for 3.3V Pro Micros.

* [jorian-left.hex](https://github.com/joric/mitosis/raw/jorian-rgb/precompiled/jorian-left.hex)
* [jorian-right.hex](https://github.com/joric/mitosis/raw/jorian-rgb/precompiled/jorian-right.hex)
* [jorian-receiver.hex](https://github.com/joric/mitosis/raw/jorian-rgb/precompiled/jorian-receiver.hex)

### QMK firmware
Added Jian layout (from [KLE](http://www.keyboard-layout-editor.com/#/gists/4b6c2af67148f58ddd6c6b2976c4370f)).
Receiver speed changed to 250k baud as well.

* [mitosis_jorian.hex](https://github.com/joric/qmk_firmware/raw/mitosis-jorian/keyboards/mitosis/keymaps/jorian/precompiled/mitosis_jorian.hex)

## Source code

* https://github.com/joric/mitosis/tree/jorian-rgb (mitosis-keyboard-basic/mitosis-receiver-basic)
* https://github.com/joric/qmk_firmware/tree/mitosis-jorian/keyboards/mitosis/keymaps/jorian

## Instructional Video

[![](http://img.youtube.com/vi/Uoy7foopaZE/0.jpg)](https://youtu.be/Uoy7foopaZE)

Receiver in this video is built from [BlueMicro YJ-14015](https://github.com/jpconstantineau/NRF52-Board/tree/master/YJ-14015) 
and 3.3V Pro Micro (no level shifters).

### build.cmd from the video:
```bat
@echo off
set path=C:\SDK\openocd-0.10.0-dev-00247-g73b676c\bin-x64;%path%

set file=custom\armgcc\_build\nrf51822_xxac.hex
cd custom\armgcc && bash -c "make" || exit

cd %~dp0

openocd -f interface/stlink-v2.cfg -f target/nrf51.cfg ^
-c init -c "reset halt" -c "flash write_image erase %file:\=/%" -c "reset" -c exit
```

For setting up the environment please read the original readme from https://github.com/reversebias/mitosis

## References

Bluetooth firmware in progress: https://github.com/joric/bluetosis/tree/jorian

RGB modes are incomplete. Critical section interferes with radio, should've used radio notification and update on inactivity.
