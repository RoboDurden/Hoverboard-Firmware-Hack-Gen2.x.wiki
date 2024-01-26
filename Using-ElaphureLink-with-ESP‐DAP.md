you have taken the easy route

ofcourse it comes at some cost: elaphurelink is for keil only, thus is not able to unlock a locked mcu.

1. download elaphurelink [here](https://github.com/windowsair/elaphureLink/releases)

2.run `elaphureLink.Wpf.exe`

3.change the device address to the ip you saved before

4.press install driver, change the location to where you installed keil(its `C:/Keil_v5` for me), then press yes

5.restart your keil and then go to targetOptions/debug and choose elaphurelink debugger

![image](https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x/assets/142502122/2f94f21a-ed90-4a15-a6a4-8b44d7b407e3)

6.press settings and see if your esp is being detected automaticly

select debug port SWD, clock 10MHZ, and you must not close elaphurelink.exe

![image](https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x/assets/142502122/b42cf5c9-fe48-4f7d-9043-2b41aa480125)

7.finished! now you can start uploading firmware/debugging

