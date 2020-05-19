Once you have set up your [toolchain](https://github.com/AlessandroAU/ExpressLRS/wiki/Downloading-and-setting-up-the-toolchain-(VSCode-and-PlatformIO)), your ready to flash ExpressLRS to some [hardware](https://github.com/AlessandroAU/ExpressLRS/wiki/Supported-Hardware).

## FrSky R9M (2018 model)

1. Remove the top cover, unscrew the antenna SMA, and remove the PCB from the base enclosure
2. Solder 4x patch wires to these 4 pads:
<img src="https://raw.githubusercontent.com/AlessandroAU/ExpressLRS/master-dev/img/FrSky%20R9M%20(2018%20model)%20st%20link%20connection.png" width="30%">

3. Connect your STLink v2 to the 4 wires as follows:

| STLink | R9M |
|--------|-----|
| 3.3V   | +   |
| Clock  | C   |
| Data   | D   |
| GND    | -   |

4. To be safe, attach an antenna prior to powering up
5. Plug your STLink into your computer (install drivers if required), and open the ExpressLRS repo in vscode
6. In the platformio toolbar, expand the folder in the tree for "env:R9M_TX_2018_STM32F301", and click "Upload"


https://raw.githubusercontent.com/AlessandroAU/ExpressLRS/master-dev/img/FrSky%20R9M%20(2018%20model)%20PIO%20target%20selection.png
7. If the upload was successful, you should see the success message in the terminal output, and the R9M should play the startup tones.
8. At this point, you can use the R9M with your transmitter at 115200 baud. To allow 400000 baud in OpenTX, you need to add a pullup resistor to the inverter for S-Port. Connect a 500R to 1K resistor between 3.3V and the inverter pin as per the picture:
**TODO add image of pullup to repo and link here**

## TTGO LoRa v1 and v2


## Custom made ESP32 PCB + RFM95 or E19


## FrSky R9 Mini, or R9MM


## Custom made ESP8266 RX
