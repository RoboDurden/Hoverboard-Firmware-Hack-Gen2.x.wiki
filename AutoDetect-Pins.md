# Autodetect

if your board is not listed in the Wiki and you really want to use it, please follow the step below to use autodetect to add support for new layout

## video toturial
* [Youtube Video](https://youtube.com/watch?v=uhACc6_LUSQ)

## preperation

to be able to use the autodetect feature you will need the below parts

* a constant current power supply set to 24V2A
* all the electronics from the hoverboard you would want to use except the battery
* a SWD programmer
* a ESP32
* a PC with serial terminal software

## identifying the MCU and SWD connector

only GD32f series is supported by autodetect, if you have new mcu please start a new issue already with name of the MCU

SWD connector is typicaly located near the mcu with 4 pin which is 3V3 GND SWDIO SWCLK

![image](https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x/assets/142502122/719c9176-37b8-4d69-9dcf-7430c05ea2c8)


## serial port

to use the autodetect, you need to establish connection to the motherboard controller, so you will need to find at least one serial port, all known gen2.x boards use serial0(pa2 pa3) for comms masterslave, as it is very easily acessable we will use it for connecting our esp to.

**the VCC on comms masterslave connector is 15v, do not connect it to the ESP**

## flashing firmware

download the prebuilt binary for [serial0](https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x/blob/main/BinariesToTest/hoverboard%20autodetect%20GD32F130%20tx%3DPA2%2C%20rx%3DPA3.bin) or [serial1](https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x/blob/main/BinariesToTest/hoverboard%20autodetect%20GD32F130%20tx%3DPB6%2C%20rx%3DPB7.bin)

installation method please see [SWD flashing](example.com)

## connecting serial lines










































