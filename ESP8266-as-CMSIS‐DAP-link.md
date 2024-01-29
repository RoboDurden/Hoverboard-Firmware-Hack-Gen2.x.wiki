*If you do not have a STlink-v2 clone and are not willing to spend $1 and 1 month for buying one from China then this is the correct place to look for!*

### Intro

@windowsair have made a awesome project that turns your esp32/esp8266 which you will need anyways to control the hoverboard into a CMSIS-DAP to flash firmware on hoverboard for the first time, after the firmware is installed you can use your esp32 to control it.

### How to

1. **Download esphome flasher to upload the firmware to esp.**
    > If you have experience of installing bin file on esp then you can skip this step.
    1. Download the [flasher](https://github.com/esphome/esphome-flasher/releases/tag/1.4.0) for your OS.
    1. Run it and select the correct serial port of your esp.
1. **Download [wireless-esp8266-dap](https://github.com/windowsair/wireless-esp8266-dap/releases) and flash `wireless_esp_dap_full.bin` to your esp.**
1. **Change your home wifi SSID to `DAP` and password of `12345678`, case matters, the esp will try to connect to it now.**
    > If you are using a laptop, enable wifi hotspot with same credentials as above.
1. **Open a terminal and type `ping dap.local`and memorize the ip address of the esp.**
1. **Connect the esp to target like below:**
    SWD | ESP
    -- | --
    SWCLK | GPIO14
    SWDIO | GPIO13
    VCC | 3V3
    GND | GND
1. **Now the esp is ready to go, please choose a way to connect the esp to KEIL for flashing.**
    - [Easy way](https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x/wiki/Using-ElaphureLink-with-ESP%E2%80%90DAP)
    - [Hard way](https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x/wiki/Using-USPIP-with-ESP%E2%80%90DAP)