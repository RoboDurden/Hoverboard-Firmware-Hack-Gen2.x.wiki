# Autodetect

if your board is not listed in the Wiki and you really want to use it, please follow the step below to use autodetect to add support for new layout

## Video Tutorial
* [Youtube Video](https://youtube.com/watch?v=uhACc6_LUSQ)

## Preparation

To be able to use the autodetect feature you will need the below parts

* A constant current power supply set to 24V2A
* All the electronics from the hoverboard you would want to use except the battery
* A SWD programmer
* A ESP32
* A PC with serial terminal software

## Identifying The MCU and SWD Connector

Only GD32f series is supported by autodetect, if you have new mcu please start a new issue with name of the MCU and pictures

SWD connector is typically located near the mcu with 4 pins which is 3V3 GND SWDIO SWCLK (order will vary), some contain a 5th pin NSRST.

![image](https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x/assets/142502122/719c9176-37b8-4d69-9dcf-7430c05ea2c8)


## Serial Port

To use the autodetect, you need to establish connection to the motherboard controller, so you will need to find at least one serial port, all known gen2.x boards use serial0(tx=pa2 rx=pa3) for comms masterslave (this is usually the 4 pin cable between the master and slave boards), as it is very easily accessible we will use it for connecting our ESP to.

**The VCC on comms masterslave connector is 12/15v, do not connect it to the ESP! You will fry your ESP.**

## Flashing Firmware

Download the prebuilt binary 
* [hoverboard autodetect GD32F130 tx=PA2, rx=PA3](https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x/blob/main/BinariesToTest/hoverboard%20autodetect%20GD32F130%20tx%3DPA2%2C%20rx%3DPA3.bin)
* [hoverboard autodetect GD32F130 tx=PB6, rx=PB7](https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x/blob/main/BinariesToTest/hoverboard%20autodetect%20GD32F130%20tx%3DPB6%2C%20rx%3DPB7.bin)
* [hoverboard autodetect STM32F103/GD32F103 tx=PB6, rx=PB7](https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x/blob/main/BinariesToTest/hoverboard%20autodetect%20STM32F103%20tx%3DPB6%2C%20rx%3DPB7.bin)

Installation method please see [SWD flashing](example.com)

## Flash Repeater Software on ESP

It is suggested to just use your esp32 for autodetect purpose, although not necessary, it will convert the serial voltage to 3.3v for you

The autodetect packet is sent in plain acsii so if you wanted you can use a USB to serial adapter with baud 19200

Flash this [firmware](https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x-MM32/blob/main/Arduino%20Examples/Autodetect/Autodetect.ino) on esp, you need to build it your self with arduino ide. Make sure to update your lines on line 22 of the autodetect.ino file to reflect your esp.

`      oSerialHover.begin(19200, SERIAL_8N1, 16, 17); '

## Connecting Serial Lines

The wiring diagram is like one in [remote uartbus](https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x/wiki/Control-Methods#Remote-UART-Bus) but with only one board and no diodes is needed.


![](https://private-user-images.githubusercontent.com/142502122/300270060-a0c75fc2-c356-406b-b9a0-546e640213a4.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MDY5OTUxMzgsIm5iZiI6MTcwNjk5NDgzOCwicGF0aCI6Ii8xNDI1MDIxMjIvMzAwMjcwMDYwLWEwYzc1ZmMyLWMzNTYtNDA2Yi1iOWEwLTU0NmU2NDAyMTNhNC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQwMjAzJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MDIwM1QyMTEzNThaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1hZmRjMmZiNWIyODlmN2ZiY2FhOWU5MGQwMDczZTZjNWI3YjI3NGU1ZDIwNzA2OWM4NjEzMGY1YTU5NmVhOWJjJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZhY3Rvcl9pZD0wJmtleV9pZD0wJnJlcG9faWQ9MCJ9.Hz7hdEXaZcEza7qsWfmwgbnPz9EtCFUpEw3GOZvXvNA)


## Start Autodetect

Connect all the led and motor wires like it original is to the master board, do not connect the bluetooth module, and connect the esp to masterslave cable like mentioned above, connect the battery connector to the Constant Current power supply, and bridge the power button with a piece of wire, all the leds should light up, if not the board is likely damaged.

Follow the guide in the serial terminal to complete all the steps, if the board automatically switches off please start over again, please skip the current DC test unless the motor is mounted to original housing.

Copy all the pin configuration after the steps are finished.




































