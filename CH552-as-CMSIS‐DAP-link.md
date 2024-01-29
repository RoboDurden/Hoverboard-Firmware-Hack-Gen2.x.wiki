if you have a spare CH552 board laying around it is very good for DAPLINK as it is HID compliant so no driver is required and it work with every software

1. Download [WCH ISP Tool](https://www.wch.cn/downloads/file/196.html) and install it. The installation process will include the bootloader driver.

2. Download [DAPlink firmware](https://github.com/wagiminator/CH552-DAPLink/blob/main/software/daplink.bin)

3. Open the wchispstudio, select CH55x/CH552/download method USB, for object file 1 choose the previous downloaded bin file and check it like below.

![image](https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x/assets/142502122/65924f45-dc27-43be-8f87-ada926e7113d)

4. Hold the boot button of the dev board, plug in the ch552 to pc, then release the button after you see a device in the dev list option.

5. Quickly download the firmware before the download mode time out, afterward a usb HID device and a usb to serial will appear in device manager

6. Connect the ch552 to target using the below pins.

SWD | CH552 
-- | --
SWDIO | P1.5
SWCLK | P1.6
NRST | P1.7
TVCC | 3V3
GND | GND

7. All done!





