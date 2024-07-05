# This Guide will be divided into 2 sections (how the Flight Controller was set up with ArduPilot Firmware and how to start/use the flight controller):
***

## Introduction:

The flight controller that we will be using for this year's challenge is Lumenier's LUX H7 flight controller with the MCU of STM32 H743. The documentation for this flight controller is hard to find, hence the need for this guide. Information regarding the wiring and hardware setup for this flight controller can be found [here](https://getfpv-media.s3.amazonaws.com/wysiwyg/files/LUX-H7-User_Manual_v1.pdf).

### Materials needed for this guide:
**Hardware:** LUX H7 Flight Controller and a USB Type C DATA cable. Make sure that the cable is a data cable, for some cables are just "power" cables (that is, they will only supply the chip with power but will not enable the transfer of data from and to the flight controller. Learning that cost me 3 days of my life going around in circles).

**Software:**

1- **Mission Planner:** Mission planner is a ground control station. A ground control station is what we will use mainly to monitor and control all of the drone's activties through the flight controller. Mission planner is pretty popular amongst drone enthusiasts, so finding tutorials to show you around the app will be easy. To download the compatabile version of Mission Planner that we will use for this project, [click on this link](https://firmware.ardupilot.org/Tools/MissionPlanner/). Scroll down near the end, and click on "MissionPlanner-stable.msi".
<img width="904" alt="image" src="https://github.com/usfsoar/NSL_23-24_PayloadEECS/assets/61877996/ddd32e90-4118-4b44-8e08-cb0d9350a95f">

2- **STM32 Cube Programmer**: You will **only** need this software if you are going to make any changes to the current firmware that I have already set up on the flight controller (ArduPilot). This includes deleting the MCU's memory and firmware, installing new firmware, or installing your own custom made firmware. **Please consult any of the Junior Engineers (Omar or Pavan) or the Team Lead (Alvaro) before making any changes to the flight controller's firmware**. Follow [this link](https://www.st.com/en/development-tools/stm32cubeprog.html?dl=QC5iL6VOrA4xGqS63z7ZLQ%3D%3D%2CfrBlVO4LY3JhRMJpB8mhq8rsYHPFewubSV9FCddpbBFXvU8GEiv01Bb4gNTO0ehc%2FTYdKDU%2FBFBsvBEQYuQTa3aCPMDxnq5UhkPp7SSm%2BouTzwhS7Tt%2BsXO%2B5NsA%2BvZqvpkk0xLhbBnIA4wDEO%2BTJHY%2FTX073Xd9VuyJM3Ruw%2BImu%2B7zVO262uM%2B2Y%2BKGTUvRNHrRf%2BP7%2F5ndulIvyAZgPV8gM1xSrRU6y1vxL8W1X5yS6i3GZlLB1B8SGlxtPCGLQZEOfxfX%2BFJI5mqcqjNzvJfcjnXAiM0kmeJeVtDiI7YSsM8lZg24sLBTJGv6NR7ikSFl5FUgnIh8Oahr%2FVyw9f%2F9i50qrEo0M%2FdpVZdK9EcUWlHKOqUsNY75z8jQitA&mkt_tok=ODU2LVBWUC03MTUAAAGRRPiLONHiE88zgtgx1uQLndxezbCvcOiWK7AQFPLZM7gqmwGKjDcHzbn18EdvgZbNnr2zVoMMNGZSAuYO8Sm7gdRwylpDulefUOSLylSDKA) to download STM32 Cube Programmer.
``
## ArduPilot Firmware set-up on FC (skip this to the next section if you don't want to make any changes to the current firmware. Mostly, that's not what you want):
**This has already been done. The Flight Controller has ArduPilot up and running. This is simply for future reference.** 
The LUX H7 FC comes with a pre-installed BetaFlight FIrmware on it. The reason we choose to go with ArduPilot Firmware is for the extra features that we would like to have (like the drone self landing feature). To download the ArduPilot Firmware, you can follow [this link](https://ardupilot.org/copter/docs/common-loading-firmware-onto-chibios-only-boards.html) for instructions. The specific firmware we used can be found [here](https://firmware.ardupilot.org/Copter/) by following this path: stable/MatekH743/arducopter_with_bl.hex. 

Next, press and hold the bootloader button on the flight controller while connecting the computer to the FC through the data USB C data cable (you will find the bootloader button right next to the USB C port). Once, you've done that, the FC should light up a stable red LED light only (no other LEDs should be working). If not, disconnect the FC and make sure you repeat this process correct again. This will set the FC to DFU mode. For us to make any changes to the FC's MCU, the FC has to be in DFU mode. Otherwise, it won't work. 

After that, launch STM32 Cube Programmer on your computer and follow the STM32 instructions section provided in [this link](https://ardupilot.org/copter/docs/common-loading-firmware-onto-chibios-only-boards.html) to load the new firmware into the board.

## Connecting the FC to Mission Planner and Basic information to know your way around:

Set Baudrate to 57600 and connect the flight controller. 

**Recommended parameters:** 

You should be able to see these parameters on the Config/Full Parameter List tab after connecting the board.

> * 1- Go to the army section and set the bitmask to include the battery and GPS. if GPS is too noisy, uncheck it.

> * 2- Look for the action of what happens when RC signal is lost and set to disable (this will disable checking for RC signal, useful when you're not using an RC controller)


