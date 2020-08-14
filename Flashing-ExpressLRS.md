# How to Flash ExpressLRS

Once you have set up your [toolchain](https://github.com/AlessandroAU/ExpressLRS/wiki/Downloading-and-setting-up-the-toolchain-(VSCode-and-PlatformIO)) and installed a [git client](https://github.com/AlessandroAU/ExpressLRS/wiki/Installing-a-Git-Client) you're ready to flash ExpressLRS to some [hardware](https://github.com/AlessandroAU/ExpressLRS/wiki/Supported-Hardware).

## Building Targets using PIO

1. When you first launch vscode, you should see the platformio home page in a tab. Select the "Open Project" button, and navigate to the ExpressLRS repo directory, then into the src folder (i.e. `/ExpressLRS/src/`), then press the Open button.

2. Edit the file `/ExpressLRS/src/user_defines.txt` to define user-specific variables.

3. In the toolbar on the left, click the **PlatformIO** icon, which will show the list of tasks.

4. Under **PROJECT TASKS**, click the **Build** row. This will run the build (compile) for all supported targets.

5. After a few minutes, you should see the passing build results in the terminal panel.

## FrSky R9M

<details><summary>Click to Open!</summary>

Before flashing, disable 'Readout Protection'.  To do this download the [ST-LINK Utility](https://www.st.com/en/development-tools/stsw-link004.html) and follow this quick [how to video](https://youtu.be/SEYQ1HpRmk0).
   
1. Remove the top cover, unscrew the antenna SMA, and remove the PCB from the base enclosure

2. Solder patch wires to these 4 pads:

<img src="https://raw.githubusercontent.com/AlessandroAU/ExpressLRS/master-dev/img/FrSky%20R9M%20(2018%20model)%20st%20link%20connection.png" width="70%">

3. Connect your STLink v2 to the 4 wires as follows:

| STLink | R9M |
|--------|-----|
| 3.3V   | +   |
| Clock  | C   |
| Data   | D   |
| GND    | -   |

4. To be safe, **attach an antenna** prior to powering up

5. Plug your STLink into your computer (install drivers if required)

6. In the platformio toolbar, expand the folder in the tree for `env:FrSky_TX_R9M_via_STLINK`, and click **Upload**

<img src="https://cdn.discordapp.com/attachments/738450139693449258/743892628256587781/Screen_Shot_2020-08-14_at_11.03.37_AM.png" width="30%">

7. If the upload was successful, you should see the success message in the terminal output, and the R9M will play the startup tones.

#### Inverter mod to enable 400k baud **2018 Version ONLY**

8. At this point, you can use the R9M with your transmitter at 115200 baud. To allow 400000 baud in OpenTX, you need to add a pullup resistor to the inverter for S-Port. Connect a 500R to 1K resistor between 3.3V and the inverter pin as per the picture:

      * The X9D **only** does 400k and **does not** allow lowering the baud rate to 115200

      * The QX7 can be switched between 400k and 115200 baud rates in the OpenTX hardware menu.  ELRS will work fine on 115200, but if you use 400k the inverter mod is required on the R9M AND on the [QX7](https://blog.seidel-philipp.de/fixed-inverter-mod-for-tbs-crossfire-and-frsky-qx7/).

<img src="https://raw.githubusercontent.com/AlessandroAU/ExpressLRS/master-dev/img/FrSky%20R9M%20(2018%20model)%20resistor%20mod.png" width="100%">

</details>

## FrSky R9 Lite

<details><summary> Click to Open! </summary>

Before flashing, disable 'Readout Protection'.  To do this download the [ST-LINK Utility](https://www.st.com/en/development-tools/stsw-link004.html) and follow this quick [how to video](https://youtu.be/SEYQ1HpRmk0).

1. Remove the cover from module

2. Disconnect the cable from the larger circuit board, but leave the board in the case and leave antenna connected

3. Connect wires to STLink as shown

![](https://github.com/AlessandroAU/ExpressLRS/blob/de61d9f59d5b606ccd5b92ceb5f666d33646c938/img/stlink_connection_r9m_lite.JPG?raw=true)

4. Plug STLink into your computer and open ExpressLRS repo in vscode

5. In the platformio toolbar, expand the folder in the tree for `env:R9M_TX_Frsky_R9M_LITE_via_STLINK`, and click **Upload**

6. If the upload was successful, you should see the success message in the terminal output as shown here:

![](https://github.com/AlessandroAU/ExpressLRS/blob/de61d9f59d5b606ccd5b92ceb5f666d33646c938/img/flash_success_r9m_lite_stlink.PNG)

</details>

## FrSky R9 Mini, or R9MM

<details><summary> Click to Open! </summary>

Follow [THIS](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9MM-R9MINI-using-FTDI-adapter) if you don't have an STLinkv2

Before flashing, disable 'Readout Protection'.  To do this download the [ST-LINK Utility](https://www.st.com/en/development-tools/stsw-link004.html) and follow this quick [how to video](https://youtu.be/SEYQ1HpRmk0).

1. Connect your STLink v2 to the 4 small pads GND, DIO (Data), CLK (Clock), 3.3V:

<img src="https://raw.githubusercontent.com/AlessandroAU/ExpressLRS/master-dev/Doc/r9mm_mini_pinout.png" width="50%">

2. Select the `env:FrSky_RX_R9MM_R9MINI_via_STLINK` target and `Upload`.

3. After connecting RX (A10) and TX (A9) to a flight controller and setting up the receiver with the CRSF serial protocol, the `env:FrSky` target may now be used for future uploads through [Passthrough](https://github.com/AlessandroAU/ExpressLRS/wiki/BF-Passthrough).

</details>

### Congratulations! You should now have all of your hardware flashed with ExpressLRS!

[Finally, it's time to set it up for your Radio and FC](https://github.com/AlessandroAU/ExpressLRS/wiki/OpenTX-and-Betaflight-Setup)