# rpBoard
![alt text](Images/Render-F.png)
## ***A devboard powered by a rp2040 with 4 neopixel LEDs to tinker with!***
This is a devboard thet runs on a rp2040 from Raspberry pi and has a 2x2 neopixel led matrix.
![alt text](Images/Render-F.png)

![alt text](Images/Render-B.png)

## Features
- rp2040 microcontroller, dual-core ARM Cortex-M0+
- USB-c port for easy usability
- Winbond W25Q16JVZPIQ 16 mbit flash
- 2x2 neopixel(WS2812B) led matrix for tinkering and to show status
-  MCP1700T 3.3v voltage regulator
- Spider-man silkscreen art on the back
## ***PCB Design & Assembly***
![alt text](Images/PCB-F&B.png)  

This is a 2 layer PCB.  

**PCB FILES HERE:** [Link](https://github.com/hridaykrishna2007-a11y/rp-Board/tree/main/PCB)

## ***Schematics***  
![alt text](Images/Schematics.png)  

## ***PCB Design***
***Front routing:***

![alt text](Images/F.Cu.png)

***Back routing:***  

![alt text](Images/B.Cu.png)

## Why it was made?
This Project was made for Forge YSWS in Hack Club ( THANK YOU HACK CLUB <3 )

## HOW TO BUILD THIS PROJECT:  
Easy Peasy.
- Order the parts from the BOM and get the pcb fabricated too!
- Solder the components on the pcb and keep the orientations in mind (or you are cooked).
- Check the solder connections to prevent the board or the rp2040 microcontroller from going POOF.
- upload your code (or the sample one in this same repo) using usb cable and arduino ide.
- ITS READYYYYYYYYYYYYYYYYYYYYYY!

## HOW TO UPLOAD CODE:
- Open arduino ide
- paste the below json url in the additional boards manager URLs field.
- https://github.com/earlephilhower/arduino-pico/releases/download/global/package_rp2040_index.json
- install the pico board package and select the board (Raspberry Pi RP2040 boards)
- Connect the board to power using a usb type c cable.
- go to bootsel mode by pluggging in the cable while pressing the bootsel button
- upload the sample code provided to the board.


## CREDITS:
- Kicad
- Devboard tutorials on hack club
- datasheets of the respective components.