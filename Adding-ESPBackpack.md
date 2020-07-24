# Adding ESP Backpack
The ESP Backpack uses an ESP8266 or ESP8285 (esp-01f or esp-12f) to enable ExpressLRS flashing and updates over wifi. This is a convenience feature for easier updating but is a relatively challenging mod (4 wires onto chip), so soldering skill should be high to attempt. 

## Parts
-R9M (flashed with ExpressLRS)
-Wire (preferably 30AWG [0.227 mm? - I'm American and wish we used metric lol])
-ESP-01f or ESP-12f (any ESP 8266/8285 based chip with a wifi antenna should work)

## Software Prep
Begin by flashing the chip. To do this, use platformio to flash `src/ESPBackpack`. Use a USB Serial converted connected to 3.3V, GND, TX and RX. When powering on, connect TO0 to ground to activate the bootloader of the ESP board. 

## Soldering
You must solder wires from the R9m's UART1, nreset, and boot0 pins. 

<img src="https://media.discordapp.net/attachments/596350022191415320/735303077036294184/IMG_20200620_0408312.jpg?width=1092&height=1456"  width="250"/>

3.3V (?) can be pulled from the AMS1117's large pin, `x` can be pulled from R21, `y` can be pulled from from R26, and I can't trace the rest.

Flashing can be done using platformio, with the target `x`
