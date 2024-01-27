if you do not have a STlink-v2 clone and are not willing to spend $1 and 1 month for buying one from china this is the correct place to look for

@windowsair have made a awesome project that turns your esp32/esp8266 which you will need anyways to control the hoverboard into a CMSIS-DAP to flash firmware on hoverboard for the first time,after the firmware is installed you can use your esp32 to control it

1.download esphome flasher to upload the firmware to esp

if you have experience of installing bin file on esp then you can skip this step

download the flasher for your OS [here](https://github.com/esphome/esphome-flasher/releases/tag/1.4.0)

run it and select the correct serial port of your esp

2.download [wireless-esp8266-dap](https://github.com/windowsair/wireless-esp8266-dap/releases) and flash the wireless_esp_dap_full.bin to your esp

3.change your home wifi SSID to `DAP` and password of `12345678`, case matters, the esp will try to connect to it now.

or if you are using a laptop: enable wifi hotspot with same credentials as above

4.open a terminal and type `ping dap.local`and memorize the ip address of the esp

5.connect the esp to target like below

SWD | ESP
-- | --
SWCLK | GPIO14
SWDIO | GPIO13
VCC | 3V3
GND | GND


now the esp is ready to go, please choose a way to connect the esp to KEIL for flashing

[hard way](https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x/wiki/Using-USPIP-with-ESP%E2%80%90DAP)

[easy way](https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x/wiki/Using-ElaphureLink-with-ESP%E2%80%90DAP)