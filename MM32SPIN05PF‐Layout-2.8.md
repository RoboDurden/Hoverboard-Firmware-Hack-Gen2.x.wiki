This is a Work in Progress
##Resources
* [Layout 2.8 Discussion](https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x/issues/22)
* [Layout 2.8 Images](https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x/tree/main/Schematics_2.8)

## SWD Header Pins
![swd-mm32](https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x/assets/142502122/b99f505a-c5ee-46e8-88f4-f837e22c8684)

## PYOCD
### Adding MM32spin05pf board
By default the MM32SPIN05PF mcu is not included as a built in target with PYOCD. Don’t be worried though adding the board is easy, as someone else has already built the necessary files.

* Check to make sure your mcu is available by searching on https://www.keil.arm.com/devices/
* ```pyocd pack -u ``` OR ```pyocd pack --update```
* Update the CMSIS Device Family Packs that provide additional target device support.
* ```pyocd pack -i mm32spin05pf``` OR ```pyocd pack install mm32spin05pf```
* Install the CMSIS Device pack for the MM32SPIN05PF
* ```pyocd list -t``` OR ```pyocd list --targets```
* This will list all the installed CMSIS Device packs

### Erasing MM32spin05pf board
1. Connect chip mcu NREST pin to ground
1.1 If using a St Link V2 don't connect the nrst to stlink because the rst on stlink v2 is for stm8 only
2. ```pyocd erase -t mm32spin05pf --chip```
3. Quickly disconnect NREST from ground
3.1 If you see "Timed out waiting for core to halt after reset (state is RESET) [cortex_m]" you didn't pull the NREST to ground connection quick enough.

### Flashing MM32spin05pf board
1. Connect chip mcu NREST pin to ground
1.1 If using a St Link V2 don't connect the nrst to stlink because the rst on stlink v2 is for stm8 only
2.1 ```pyocd flash -t mm32spin05pf c:\blink.hex``` 
2.1.1 ```pyocd flash -t mm32spin05pf file location```
3. Quickly disconnect NREST from ground
3.1 If you see "Timed out waiting for core to halt after reset (state is RESET) [cortex_m]" you didn't pull the NREST to ground connection quick enough.