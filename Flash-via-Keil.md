# Download Keil
# Install Keil
After downloading the 1GB of the latest Keil version and following the instructions to obtain the community license https://www.keil.arm.com/mdk-community/ , you no longer have the 32kB limit. 32F103 (target 2) autodetect will need more than 32 kB..
## Adding Board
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
## Setup Debugging/SWD Device
8. Once open press Alt+F7 to open the "options for Target" menu
9. On the Target tab update the Arm Compiler to "Use default compiler version 6"
![Screenshot 2024-01-25 6 50 33 PM](https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x/assets/60077676/b22a18e8-a915-475a-a94d-19d42d4d4a8f)
10. On the output tab make sure "Create HEX file", click "Select Folder for Objects.." if you want to change the folder where the HEX file will be saved, and change the name of the file from "MBOUT" in the Name of Executable field if you want
    * You will need the HEX file if you choose to flash with PYocd
11. On the Debug tab you will select your SWD programmer
12. Click Settings and make sure you have a device in the SW Device section
![Screenshot 2024-01-25 6 51 13 PM](https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x/assets/60077676/84860d83-5004-4c45-9ec7-b2f72eb8bfa1)
## Opening Project
## Compile Project
Hit F7 :-)
## Flashing
Hit F8 :-)
## Debugging


