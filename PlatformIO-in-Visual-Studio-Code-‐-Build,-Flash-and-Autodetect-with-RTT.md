Use a dirt cheap ST Link V2 with SHORT cables.

# Preparations
Find 4 holes in series (unequipped header) next to the big chip.
One should be marked differently. This is 3.3v. Find GND with a multimeter.
Good luck with dio and clk. Try it out. (Please edit this if you know how to figure it out)
Solder a 2.54mm breakaway header to connect the pins from top.
Connect the ST Link V2 with SHORT cables to the board.
Use the Charger that came with the hoverboard.

# Install Visual Studio Code (I did this all on Linux Mint, should be the same on Windows)

Install PlatformIO as an extension.

Install the suggested packages that pop up in the right corner of vs code.

# Clone the repository or download the code.

File - open folder, chose "HoverBoardGigaDevice" (it contains platformio.ini)
Trust this folder. Then there appears the PlatformIO icon on the right side. Click on it.
Chose your MCU. (do this twice, it will close itself at first)

Now there is an option to build and upload the code.
If you want to change the code, click on the top left corner on the sheets icon to explore the files.

enable //#define REMOTE_AUTODETECT in config.h

enable //#define RTT_REMOTE

watch the tutorials how to autodetect.
I like this one, with timestamp, directly to the Terminal with RTT:
https://youtu.be/X7bpMX8tCE8?t=90

Click the icon of platformIO again on the left side of vs code.

# RTT

Open Custom folder.
Click RTT Start. Wait until there is no output on the terminal.
Click RTT Console. This will connect to the autodetect terminal.

If RTT isn't working, try this or ask Chatgpt.
maybe openocd isn't found in the directory. Change the path to the correct one.
File add_RTT_task.py

```
Import("env")

env.AddCustomTarget(
    "RTT Start",
    None,
    "$PROJECT_PACKAGES_DIR/tool-openocd-gd32/bin/openocd"
    " -f interface/stlink.cfg"
    " -f target/stm32f1x.cfg"
    " -c \"adapter speed 100\""
    " -c init"
    " -c \"rtt setup 0x20000000 0x10000 \\\"SEGGER RTT\\\"\""
    " -c \"rtt polling_interval 100\""
    " -c \"rtt start\""
    " -c \"rtt server start 9090 0\""
)
```

If something went wrong and it isn't responding try to close (kill terminal, the trash bin icon in the terminal) both rtt terminals.
If there is no output of RTT Console, try to hit q. Maybe it is waiting but the output was send to nowhere.

