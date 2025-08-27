# Remote Dummy
#define REMOTE_DUMMY 
* This will spin the motor forward and backward with no remote control, and can be used to verify you have everything hooked up correctly.

# Remote UART
#define REMOTE_UART 
* This lets you use an Arduino Nano or ESP32 with UART at a 19200 baud rate to control your motor. You can also use the [Hoverboard-Firmware-Hack-Joystick-Controller](https://github.com/hoverboardhavoc/Hoverboard-Firmware-Hack-Joystick-Controller) to drive the motor from a joystick on a Mac or Linux computer (including a Raspberry Pi).

This setup works by sending commands to additional COMM pins of the master, which then relays the messages to the slave. The original 4 pin connection is used for the inter-communication.
The ESP32 (or other device) communicates on a COMM port labelled B6 and B7.

For a reference connection:
<img width="1488" height="1982" alt="image" src="https://github.com/user-attachments/assets/3cd6a16d-2a04-4292-b9e5-284c3a21bece" />


# Remote UART Bus
#define REMOTE_UARTBUS 
* Similar to Remote UART, but you can simolatinously control multiple motors with an Arduino Nano or ESP32 using the 19200 baud rate. This method requires the use of diodes on the TX line of each motherboard. This prevents the communication from the 1 hoverboard motherboard to the other, and forces the TX line to only go to the Remote UART device.

* You only need to connect one ESP/UART device, the picture is intended to show 2 hookup options.

![hover_uartbus_wiring](https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x/assets/142502122/a0c75fc2-c356-406b-b9a0-546e640213a4)

# Remote CRSF
#define REMOTE_CRSF // https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x/issues/26

# Remote ADC
#define REMOTE_ADC // https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x/issues/105
![grafik](https://github.com/user-attachments/assets/42073631-c089-4c95-8446-e1c8bfebdcd0)
- speed is PA2=TX and steer is PA3=RX of the masterslave header. 
- Get 3.3V from the flash header, ams1117 3.3V regulator.
- DO NOT use the 5V/15V pin of the masterslave header for the potentiometers !!!!!!!!!
- SLAVE board has to be connected to the additional UART header, but 5V/15V coming from the masters masterslave header
- For calibration, hold the on/off button until buzzer starts beeping.
- Then release the button and leave the joystick (the two potentiometers) in neutral position.
- When the startup melody returns for 2 seconds, push speed to max.
- After another 5 seconds + 2 seconds melody: push speed to min. Then steer to max. Finally steer to min.
