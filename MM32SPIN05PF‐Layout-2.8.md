This is a Work in Progress
##Resources
* [Layout 2.8 Discussion](https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x/issues/22)
* [Layout 2.8 Images](https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x/tree/main/Schematics_2.8)

## SWD Header Pins
![swd-mm32](https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x/assets/142502122/b99f505a-c5ee-46e8-88f4-f837e22c8684)

## SWD Header Pins
We will need to solder on some header pins to the SWD connections the PCB.
* Once the SWDIO programming header pins have been soldered, check your work.
* Verify continuity with your voltmeter between the header pins and the following MCU pins
 * Hint: Using a sewing needle can help to accurately contact the small pins on the MCU

<b style="font-weight:normal;" id="docs-internal-guid-94b4a0f7-7fff-a0c6-d211-1f8cd91c81f8"><div dir="ltr" style="margin-left:36pt;" align="left">
PCB |   |   |   | Pin
D | SWDIO |   | PA13 | 34
R | Reset |   | nRST | 7
C | SWCLK |   | SWCLK | 37
3.3 | VCC |   | VDDA | 9
G | Ground |   | VSSA | 8

</div></b>
![](<b style="font-weight:normal;" id="docs-internal-guid-94b4a0f7-7fff-a0c6-d211-1f8cd91c81f8"><div dir="ltr" style="margin-left:36pt;" align="left">
PCB |   |   |   | Pin
-- | -- | -- | -- | --
D | SWDIO |   | PA13 | 34
R | Reset |   | nRST | 7
C | SWCLK |   | SWCLK | 37
3.3 | VCC |   | VDDA | 9
G | Ground |   | VSSA | 8

</div></b>)

![](https://private-user-images.githubusercontent.com/60077676/279855382-826c5891-f24c-4f7f-8b16-407860a8d7a9.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MDYxNjEzODMsIm5iZiI6MTcwNjE2MTA4MywicGF0aCI6Ii82MDA3NzY3Ni8yNzk4NTUzODItODI2YzU4OTEtZjI0Yy00ZjdmLThiMTYtNDA3ODYwYThkN2E5LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDAxMjUlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwMTI1VDA1MzgwM1omWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWMwNjc1YTQ0ZjEyZTk3NGQ3N2Q4OTcwYTFmY2RiZDQ2NWRlMTBiMDRmMzFjOGFjYTFmMDM3ZGRmMWRhMzA0ZjUmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.Pp2MR73sOWF-GWhqDGbWP6mZRHGZ1IDL-lV4bCQ6F3o)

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