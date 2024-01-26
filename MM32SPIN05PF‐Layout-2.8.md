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


![](https://private-user-images.githubusercontent.com/60077676/279855382-826c5891-f24c-4f7f-8b16-407860a8d7a9.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MDYxNjEzODMsIm5iZiI6MTcwNjE2MTA4MywicGF0aCI6Ii82MDA3NzY3Ni8yNzk4NTUzODItODI2YzU4OTEtZjI0Yy00ZjdmLThiMTYtNDA3ODYwYThkN2E5LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDAxMjUlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwMTI1VDA1MzgwM1omWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWMwNjc1YTQ0ZjEyZTk3NGQ3N2Q4OTcwYTFmY2RiZDQ2NWRlMTBiMDRmMzFjOGFjYTFmMDM3ZGRmMWRhMzA0ZjUmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.Pp2MR73sOWF-GWhqDGbWP6mZRHGZ1IDL-lV4bCQ6F3o)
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
3. Quickly disconnect NREST from ground
      * If you see "Timed out waiting for core to halt after reset (state is RESET) [cortex_m]" you didn't pull the NREST to ground connection quick enough.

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
1. Open the Keil Pack Installer
2. Search for MM32SPIN05PF
3. Select the board
4. ON the left screen click the Examples tab
5. Click Copy on the "MM32_MBSPIN0xx_Board GPIO LED blinky" option
6. Choose a location to save the files
   *no spaces in the folder path, this will help if you use PYOCD later
7. Check the box "Launch uVision"
![Screenshot 2024-01-25 6 34 32 PM](https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x/assets/60077676/71aa5226-63a2-4bfc-82a9-5659add51195)

8. Once open press Alt+F7 to open the "options for Target" menu
9. On the Target tab update the Arm Compiler to "Use default compiler version 6"
![Screenshot 2024-01-25 6 50 33 PM](https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x/assets/60077676/b22a18e8-a915-475a-a94d-19d42d4d4a8f)
10. On the output tab make sure "Create HEX file", click "Select Folder for Objects.." if you want to change the folder where the HEX file will be saved, and change the name of the file from "MBOUT" in the Name of Executable field if you want
    * You will need the HEX file if you choose to flash with PYocd
11. On the Debug tab you will select you SWD programmer
12. Click Settings and make sure you have a device in the SW Device section
![Screenshot 2024-01-25 6 51 13 PM](https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x/assets/60077676/84860d83-5004-4c45-9ec7-b2f72eb8bfa1)
13. We need update the pins in led.c led.h & main.c

#### HARDWARE/led.c
Line 43 RCC->AHBENR |= RCC_AHBENR_GPIOA | RCC_AHBENR_GPIOB; to RCC->AHBENR |= RCC_AHBENR_GPIOA | RCC_AHBENR_GPIOD;
45: GPIOA->CRH &= ~(GPIO_CNF_MODE_MASK << GPIO_CRH_CNF_MODE_15_Pos); to GPIOA->CRH &= ~(GPIO_CNF_MODE_MASK << GPIO_CRH_CNF_MODE_11_Pos)
46: GPIOA->CRH |= GPIO_CNF_MODE_OUT_PP << GPIO_CRH_CNF_MODE_15_Pos; to GPIOA->CRH |= GPIO_CNF_MODE_OUT_PP << GPIO_CRH_CNF_MODE_11_Pos;
48: GPIOA->ODR |= GPIO_ODR_ODR15; to GPIOA->ODR |= GPIO_ODR_ODR11;                                     
51: GPIOB->CRL &= ~((GPIO_CNF_MODE_MASK << GPIO_CRL_CNF_MODE_3_Pos) | \ to GPIOD->CRL &= ~((GPIO_CNF_MODE_MASK << GPIO_CRL_CNF_MODE_2_Pos) | \
52: (GPIO_CNF_MODE_MASK << GPIO_CRL_CNF_MODE_4_Pos) | \ to (GPIO_CNF_MODE_MASK << GPIO_CRL_CNF_MODE_3_Pos) );
53: (GPIO_CNF_MODE_MASK << GPIO_CRL_CNF_MODE_5_Pos) ); delete this line
54: GPIOB->CRL |=  ((GPIO_CNF_MODE_OUT_PP << GPIO_CRL_CNF_MODE_3_Pos) | \ to GPIOD->CRL |=  ((GPIO_CNF_MODE_OUT_PP << GPIO_CRL_CNF_MODE_2_Pos) |
55: (GPIO_CNF_MODE_OUT_PP << GPIO_CRL_CNF_MODE_4_Pos) | \ to (GPIO_CNF_MODE_OUT_PP << GPIO_CRL_CNF_MODE_3_Pos) );
56:(GPIO_CNF_MODE_OUT_PP << GPIO_CRL_CNF_MODE_5_Pos) ); delete this line
58: GPIOB->ODR |= GPIO_ODR_ODR3 | GPIO_ODR_ODR4 | GPIO_ODR_ODR5;  to GPIOD->ODR |= GPIO_ODR_ODR2 | GPIO_ODR_ODR3;              
63: LED4_OFF(); delete this line we only have 3 leds

#### USER/main.c
48: LED4_TOGGLE(); delete this line we only have 3 leds

#### led.h
1. Double click on the HARDWARE folder from the file prompt select file type "*.h"
2. Add the file led.h
3. Update the following lines
41: #define LED1_ON()     GPIOA->BRR=GPIO_BRR_BR15// PA15 to #define LED1_ON()     GPIOA->BRR=GPIO_BRR_BR11
42: #define LED1_OFF()    GPIOA->BSRR = GPIO_BSRR_BS15// PA15 to #define LED1_OFF()    GPIOA->BSRR = GPIO_BSRR_BS11
43: #define LED1_TOGGLE()  (GPIOA->ODR&GPIO_ODR_ODR15)?(GPIOA->BRR=GPIO_BRR_BR15):(GPIOA->BSRR = GPIO_BSRR_BS15) to #define LED1_TOGGLE()  (GPIOA->ODR&GPIO_ODR_ODR11)?(GPIOA->BRR=GPIO_BRR_BR11):(GPIOA->BSRR = GPIO_BSRR_BS11)
46: #define LED2_ON()   GPIOB->BRR=GPIO_BRR_BR3// PB3 to #define LED2_ON()   GPIOD->BRR=GPIO_BRR_BR2
47: #define LED2_OFF()  GPIOB->BSRR = GPIO_BSRR_BS3// PB3 to #define LED2_OFF()  GPIOD->BSRR = GPIO_BSRR_BS2
48: #define LED2_TOGGLE()  (GPIOB->ODR&GPIO_ODR_ODR3)?(GPIOB->BRR=GPIO_BRR_BR3):(GPIOB->BSRR = GPIO_BSRR_BS3) to #define LED2_TOGGLE()  (GPIOD->ODR&GPIO_ODR_ODR2)?(GPIOD->BRR=GPIO_BRR_BR2):(GPIOD->BSRR = GPIO_BSRR_BS2)
50: #define LED3_ON()   GPIOB->BRR=GPIO_BRR_BR4// PB4 to #define LED3_ON()   GPIOD->BRR=GPIO_BRR_BR3
51: #define LED3_OFF()  GPIOB->BSRR = GPIO_BSRR_BS4// PB4 to #define LED3_OFF()  GPIOD->BSRR = GPIO_BSRR_BS3
52: #define LED3_TOGGLE()  (GPIOB->ODR&GPIO_ODR_ODR4)?(GPIOB->BRR=GPIO_BRR_BR4):(GPIOB->BSRR = GPIO_BSRR_BS4) to #define LED3_TOGGLE()  (GPIOD->ODR&GPIO_ODR_ODR3)?(GPIOD->BRR=GPIO_BRR_BR3):(GPIOD->BSRR = GPIO_BSRR_BS3)

Remove lines 54, 55, & 56

Save the files
Build the target Menu Project Build or F7
Check for errors
Flash/Download the hex to your mcu Menu Flash Download or F8
Click on the debug menu
I get issues on startup_mm32spin06xx_s_keil.s on line 101 "LDR     R0, =__initial_sp"
![image](https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x/assets/60077676/ff3c9512-b78d-4171-bdde-90add6d877bf)

If you don't run in debugging issue you should be able to disconnect the usb connect your baord to power press the power button, and hopefully you LED daughter board lights up.

If you know why I am getting errors on like 101 and beyond please let me know.


