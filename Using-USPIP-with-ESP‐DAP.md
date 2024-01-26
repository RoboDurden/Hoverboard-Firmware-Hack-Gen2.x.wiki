placeholder

you have chosen the hard route, so please hold on tight, as things gonna get complicated soon


0.preperation(WINDOWS ONLY)

open a command prompt AS ADMINISTRATOR

type `bcdedit /set nointegritychecks on`

type `bcdedit /set testsigning off`

restart your pc


1.get USBIP

if you are on windows: download prebuilt USBIP for windows [here](https://github.com/cezanne/usbip-win/releases)

if you are on linux: usbip is built in the linux core, you can skip this step

if you are on mac: no one cares abt you


2.attatch device

windows:

open a command prompt at the folder where you extracted the usbip, then type `./usbip.exe attach -r [your_IP] -b 1-1`

linux:

`sudo usbip attach -r [your_IP] -b 1-1`

you should see a message `succesfully attached to port 0` and get a new device in device manager

![image](https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x/assets/142502122/ef5b4aaa-92dc-4429-b3f8-03ac8b25149b)

3.go to targetOptions/debug and choose CMSIS-DAP debugger

4.go to settings, you should see a CMSIS-DAP v2 connected, debug port SWD, clock 10mhz

![image](https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x/assets/142502122/b42cf5c9-fe48-4f7d-9043-2b41aa480125)

5.you are ready to start uploading and debugging!