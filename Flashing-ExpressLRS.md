Once you have set up your [toolchain](https://github.com/AlessandroAU/ExpressLRS/wiki/Downloading-and-setting-up-the-toolchain-(VSCode-and-PlatformIO)), you're ready to flash ExpressLRS to some [hardware](https://github.com/AlessandroAU/ExpressLRS/wiki/Supported-Hardware).

# Flashing R9M and R9MM via FTDI (USB to Serial adapter)
See [this page](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9MM-R9MINI-using-FTDI-adapter) for instructions for flashing ExpressLRS to R9 hardware if you don't have an STLinkv2.

# Flashing R9M and R9MM via STLinkv2
Before flashing any FrSky r9 hardware you may need to disable 'Read out Protection'.  To do this download the [ST-LINK Utility (STSW-LINK004)](https://www.st.com/en/development-tools/stsw-link004.html) and follow this quick [how to video](https://youtu.be/SEYQ1HpRmk0).

## FrSky R9M (2018 model)

1. Remove the top cover, unscrew the antenna SMA, and remove the PCB from the base enclosure
2. Solder 4x patch wires to these 4 pads:

<img src="https://raw.githubusercontent.com/AlessandroAU/ExpressLRS/master-dev/img/FrSky%20R9M%20(2018%20model)%20st%20link%20connection.png" width="100%">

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

<img src="https://raw.githubusercontent.com/AlessandroAU/ExpressLRS/master-dev/img/FrSky%20R9M%20(2018%20model)%20PIO%20target%20selection.png" width="50%">

7. If the upload was successful, you should see the success message in the terminal output, and the R9M should play the startup tones.
#### Inverter mod to enable 400k baud
8. At this point, you can use the R9M with your transmitter at 115200 baud. To allow 400000 baud in OpenTX, you need to add a pullup resistor to the inverter for S-Port. Connect a 500R to 1K resistor between 3.3V and the inverter pin as per the picture:
  * The X9D only does 400k and does not allow lowering the buad rate to 115200. **The inverter mod is mandatory**.
  * The QX7 can be switched between 400k and 115200 buad rates in the OpenTX hardware menu.  Express will work fine on 115200, but if you use 400k the inverter mod is required on the r9m AND on the [QX7](https://blog.seidel-philipp.de/fixed-inverter-mod-for-tbs-crossfire-and-frsky-qx7/).

<img src="https://raw.githubusercontent.com/AlessandroAU/ExpressLRS/master-dev/img/FrSky%20R9M%20(2018%20model)%20resistor%20mod.png" width="100%">

## FrSky R9 Lite

1. Remove cover from module

2. Disconnect the cable from the larger circuit board, but leave the board in the case and leave antenna connected

3. Connect wires to STLink as shown

![](https://github.com/AlessandroAU/ExpressLRS/blob/de61d9f59d5b606ccd5b92ceb5f666d33646c938/img/stlink_connection_r9m_lite.JPG?raw=true)

4. Plug STLink into computer and open ExpressLRS repo in vscode

5. In the platformio toolbar, expand the folder in the tree for "env:R9M_TX_Frsky_R9M_2018_LITE_via_STLINK", and click "Upload"

6. If the upload was successful, you should see the success message in the terminal output as shown here

![](https://github.com/AlessandroAU/ExpressLRS/blob/de61d9f59d5b606ccd5b92ceb5f666d33646c938/img/flash_success_r9m_lite_stlink.PNG)

## TTGO LoRa v1 and v2


## Custom made ESP32 PCB + RFM95 or E19


## FrSky R9 Mini, or R9MM

1. Connect your STLink v2 to the 4 small pads GND, DIO (Data), CLK (Clock), 3.3V:

<img src="https://raw.githubusercontent.com/AlessandroAU/ExpressLRS/master-dev/Doc/r9mm_mini_pinout.png" width="50%">

2. Select the `R9MM_R9MINI_RX_STM32F301_STLINK` target and `Upload`.

3. After connecting Rx (A10) and Tx (A9) to a flight controller and setting up the receiver with the CRSF serial protocol, the `R9MM_R9MINI_RX_STM32F301_BetaflightPassthrough` target may now be used for future uploads through Betaflight.



## Custom made ESP8266 RX
