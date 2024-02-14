> [!WARNING]
> Warning: This is a work in progress!

## Resources
* [Layout 2.8 Discussion](https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x/issues/22)
* [Layout 2.8 Images](https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x/tree/main/Schematics_2.8)

## Currently Traced Pins
Pin | |Description | Comment|
---|---|-----------|--------|
32 | PA11 | Red LED||
35 | PD2  |Green LED||
36 | PD3  |Blue LED|unpopulated|
34 | PA13 | SWDIO | |
7  | nRST | Reset | |
37 | PA14 | SWCLK ||
9 | VDDA | VCC | 3.3V|
8 | VSSA | Ground ||

## SWD Header Pins
![swd-mm32](https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x/assets/142502122/b99f505a-c5ee-46e8-88f4-f837e22c8684)

We will need to solder on some header pins to the SWD connections the PCB.
* Once the SWDIO programming header pins have been soldered, check your work.
* Verify continuity with your voltmeter between the header pins and the following MCU pins
 * Hint: Using a sewing needle can help to accurately contact the small pins on the MCU


PCB |   |   |   | Pin
-- | -- | -- | -- | --
D | SWDIO |   | PA13 | 34
R | Reset |   | nRST | 7
C | SWCLK |   | PA14 | 37
3.3 | VCC |   | VDDA | 9
G | Ground |   | VSSA | 8


![Screenshot 2024-01-25 5 40 02 PM](https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x/assets/60077676/d73a3e80-1d01-42f5-8eec-87765e33c237)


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
     * If using a St Link V2 don't connect the nrst to stlink because the rst on stlink v2 is for stm8 only
2. ```pyocd erase -t mm32spin05pf --chip```
3. Quickly disconnect NREST from ground
    * If you see "Timed out waiting for core to halt after reset (state is RESET) [cortex_m]" you didn't pull the NREST to ground connection quick enough.

### Flashing MM32spin05pf board
1. Connect chip mcu NREST pin to ground
     * If using a St Link V2 don't connect the nrst to stlink because the rst on stlink v2 is for stm8 only
2. ```pyocd flash -t mm32spin05pf c:\blink.hex``` 
      * ```pyocd flash -t mm32spin05pf file location```
      * A .bin file is also acceptable
3. Once you see "I  Erasing chip... [eraser]" disconnect NREST from ground
      * C Memory transfer fault (Unspecified error.) [__main__]
        * You did not successfully bring NREST to ground
      * W Timed out waiting for core to halt after reset (state is RESET) [cortex_m]
        C cannot write registers pc, r0, r1, r2, r9, sp, lr because core #0 is not halted [__main__]
        * You did not disconnect NREST from ground in time

```
C:\Users\X>pyocd erase -t mm32spin05pf --chip
0002614 W STLink, CMSIS-DAPv2 and PicoProbe probes are not supported because no libusb library was found. [common]
0005179 C Memory transfer fault (Unspecified error.) [__main__]

C:\Users\X>pyocd erase -t mm32spin05pf --chip
0002267 W STLink, CMSIS-DAPv2 and PicoProbe probes are not supported because no libusb library was found. [common]
0004488 I Erasing chip... [eraser]
0008618 W Timed out waiting for core to halt after reset (state is RESET) [cortex_m]
0008710 C cannot write registers pc, r0, r1, r2, r9, sp, lr because core #0 is not halted [__main__]

C:\Users\x>pyocd erase -t mm32spin05pf --chip
0002621 W STLink, CMSIS-DAPv2 and PicoProbe probes are not supported because no libusb library was found. [common]
0005375 I Erasing chip... [eraser]
0006575 I Chip erase complete [eraser]
```


## KEIL
### Adding MM32spin05pf board
By default the MM32SPIN05PF mcu is not included as a built in packs with KEIL. Don’t be worried though adding the board is easy, as someone else has already built the necessary files.

1. Installing the MM32SPIN05PF pack in Keil
2. Inside Keil open the [Pack Installer](https://developer.arm.com/documentation/101407/0539/Creating-Applications/Software-Components/Pack-Installer?lang=en)
![Keil Pack Installer](https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x/assets/60077676/21373a7f-f5dc-4da6-8810-ddeb21c66106)

3. Search for MM32SPIN05PF and install its associated pack 
4. You can also click on Examples and download any example projects included with the pack.
5. This usually includes simple projects such as Blink
![Keil Pack Installer 2](https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x/assets/60077676/b1d15aef-0880-47c8-99c9-6213e525b6b1)

### Downloading MM32spin05pf Blink example project
1. Download the Blink test project/script
1.1 Choose a location to save the files
   *no spaces in the folder path, this will help if you use PYOCD later
2. Open the project in Keil
3. Once open press Alt+F7 to open the "options for Target" menu
4. On the Target tab update the Arm Compiler to "Use default compiler version 6"
![Screenshot 2024-01-25 6 50 33 PM](https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x/assets/60077676/b22a18e8-a915-475a-a94d-19d42d4d4a8f)
5. On the output tab make sure "Create HEX file", click "Select Folder for Objects.." if you want to change the folder where the HEX file will be saved, and change the name of the file from "MBOUT" in the Name of Executable field if you want
    * You will need the HEX file if you choose to flash with PYocd
6. On the Debug tab you will select you SWD programmer
7. Click Settings and make sure you have a device in the SW Device section
![Screenshot 2024-01-25 6 51 13 PM](https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x/assets/60077676/84860d83-5004-4c45-9ec7-b2f72eb8bfa1)
8. Save the files
9. Build the target Menu Project Build or F7
10. Check for errors
11. Flash/Download the hex to your mcu Menu Flash Download or F8


