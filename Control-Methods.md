# Remote Dummy
#define REMOTE_DUMMY // will spin forward and backward with no remote control
# Remote UART
#define REMOTE_UART // uart serial protocol with 19200 baud as Arduino Nano SoftwareSerial can not do 115200
# Remote UART Bus
#define REMOTE_UARTBUS // ESP32 as master and multiple boards as multiple slaves ESP.tx-Hovers.rx and ESP.rx-Hovers.tx UartBus UartBus needs diodes
# Remote CRSF
#define REMOTE_CRSF // https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x/issues/26