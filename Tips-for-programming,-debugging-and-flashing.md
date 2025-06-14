# Navigating in the Keil IDE
* F12 is great to jump to the declaration/definition of a function or variable
* Ctrl+Shift+F does the opposite: search for all occurrences in the project file.

# StmStudio to visualize global variables at runtime
* free download: https://www.st.com/en/development-tools/stm-studio-stm32.html
* compile with debug info
![grafik](https://github.com/user-attachments/assets/8ee7d53f-55e5-483b-94f1-17e0b7433106)
* import .axf file and choose your global(!) variables to monitor
![grafik](https://github.com/user-attachments/assets/0adc8c2a-450b-458e-8eb9-b5755bf54c21)
* choose Maximum Acquisition rate
![grafik](https://github.com/user-attachments/assets/ed9601fb-9d91-4680-8f0b-d33dc4e08b73)
* select and send imported variables to the realtime viewer
![grafik](https://github.com/user-attachments/assets/d6f4d122-2585-41e3-8470-efecf5aee226)
* Graph- and Table-display both have great value
![grafik](https://github.com/user-attachments/assets/c8335f92-859c-4988-8d1b-27d23f5bde07)
* to monitor local variables, simply make them global
![grafik](https://github.com/user-attachments/assets/2d09e998-4063-42bc-a31a-cdd462bcc1ae)

# flashing problems
* on Windows, auto-flash.bat still works great when Keil F8 will not: Turn off board, start auto-flash.bat, turn on board !
