# Remote Dummy
#define REMOTE_DUMMY // will spin forward and backward with no remote control
# Remote UART
#define REMOTE_UART // uart serial protocol with 19200 baud as Arduino Nano SoftwareSerial can not do 115200
# Remote UART Bus
#define REMOTE_UARTBUS // ESP32 as master and multiple boards as multiple slaves ESP.tx-Hovers.rx and ESP.rx-Hovers.tx UartBus UartBus needs diodes

* You only need to connect one ESP/UART device, the picture is intended to show 2 options.

![hover_uartbus_wiring](https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x/assets/142502122/a0c75fc2-c356-406b-b9a0-546e640213a4)

# Remote CRSF
#define REMOTE_CRSF // https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x/issues/26