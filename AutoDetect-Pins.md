# Autodetect

if your board is not listed in the Wiki and you really want to use it, please follow the step below to use autodetect to add support for new layout

## preperation

to be able to use the autodetect feature you will need the below parts

* a constant current power supply set to 24V2A
* all the electronics from the hoverboard you would want to use except the battery
* a SWD programmer
* a ESP32
* a PC with serial terminal software

## serial port

to use the autodetect, you need to establish connection to the motherboard controller, so you will need to find at least one serial port, all known gen2.x boards use serial0(pa2 pa3) for comms masterslave, as it is very easily acessable we will use it for connecting our esp to.

**the VCC on comms masterslave connector is 15v, do not connect it to the ESP**















































* [Issue](https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x/issues/53)
* [Youtube Video  1](https://www.youtube.com/watch?v=PenYna7ktT0&ab_channel=robodurden)
* [Youtube Video 2](https://www.youtube.com/watch?v=uhACc6_LUSQ&ab_channel=robodurden)
