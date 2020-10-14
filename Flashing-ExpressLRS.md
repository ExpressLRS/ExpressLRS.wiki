# How to Flash ExpressLRS?

Once you had the time of your life by

 * 🧰 setting up the [toolchain](https://github.com/AlessandroAU/ExpressLRS/wiki/Downloading-and-setting-up-the-toolchain-(VSCode-and-PlatformIO)) and
 * :octocat: installing a [git client](https://github.com/AlessandroAU/ExpressLRS/wiki/Installing-a-Git-Client)

you are **ready** to ⚡ ExpressLRS to supported [hardware](https://github.com/AlessandroAU/ExpressLRS/wiki/Supported-Hardware).

## By Building Targets using PlatformIO!

1. 📂 When you first launch `Visual Studio Code`, you should see the `PlatformIO Home Page` in a tab.
Click the `Open Project` button. Navigate to the `ExpressLRS` repo directory. Navigate into the `src` folder (i.e. `./ExpressLRS/src/`). Finally, press the `Open` button.
2. ✏️ Edit the file [`./src/user_defines.txt`](https://github.com/AlessandroAU/ExpressLRS/blob/master-dev/src/user_defines.txt) [**to define user-specific variables**](https://github.com/AlessandroAU/ExpressLRS/wiki/user-defines). 😈 Please make sure you did edit the file according to __your__ needs! 
3. 📊 In the toolbar on the left, click the `PlatformIO` icon, which will show the list of tasks. Now, select `Project Tasks` followed by a click on the `Build` row. This will run the build (compilation) for all supported targets. Alternatively, you can build single targets on your selection. After a few minutes or hours depending on the jank-level of your 🖥️ you should see the passing build results in the `Terminal` Panel.
4. 🙃 If something went wrong - please check the `Terminal`, too. It will contain at least a hint on what the issue is. Please ask the [community](https://github.com/AlessandroAU/ExpressLRS/wiki#community) for further help🧑‍🔧!

## Void of Warranty 

👾👾👾 You are __voiding any warranty__ in regards to the vendor of the product you are flashing. We will try to help you out if something goes bad but this is **AT YOUR OWN RISK**! Don't fret, this is worth it! ⭐ 

## Target: FrSky R9M

### Flashing an unflashed R9M 🙈 

For now, you still need to compile a copy of ExpressLRS.  Eventually, there will be a release binary to download.

Unless you have a QX7 or other Radio which allows a selectable baud-rate of 115200 you WILL need to do the resistor mod to enable 400k baud on the R9M https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-ExpressLRS#inverter-mod-to-enable-400k-baud-2018-version-only

Here is a 2min demo showing the steps below https://youtu.be/DG3f-lnNlms

An updated build of Opentx will be required to flash the .elrs file https://github.com/AlessandroAU/ExpressLRS/tree/master-dev/OpenTX

Compile a copy of ExpressLRS and copy `AlessandroAU\ExpressLRS\src\.pio\build\Frsky_TX_R9M_via_STLINK\firmware.elrs` along with https://github.com/AlessandroAU/ExpressLRS/blob/master-dev/src/bootloader/r9m_elrs_bl.frk onto the SD card.

Flash `r9m_elrs_bl.frk` to your module, then flash `firmware.elrs`.  You should now hear the ELRS startup tones and you are finished.

### Flashing with STLink 💻 

If you're the type of person that prefers a youtube video rather than written instructions, please see: https://www.youtube.com/watch?v=OyChwqE3Q0I otherwise, follow the instructions below.

Before flashing please disable 'Readout Protection'.  To do this download the [ST-LINK Utility](https://www.st.com/en/development-tools/stsw-link004.html) and follow this quick [how to video](https://youtu.be/SEYQ1HpRmk0).
   
1. Remove the top cover, unscrew the antenna SMA, remove the PCB from the base enclosure.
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

8. At this point, you can use the R9M with your transmitter at 115200 baud. To allow 400000 baud in OpenTX, you need to add a pullup resistor to the inverter for S-Port: 
      * Connect a **500 Ohm resistor** between the 3.3V and inverter pin as per the picture
      * The X9D **only** does 400k and **does not** allow lowering the baud rate to 115200
      * The QX7 can be switched between 400k and 115200 baud rates in the OpenTX hardware menu.  ELRS will work fine on 115200, but if you use 400k the inverter mod is required on the R9M AND on the [QX7](https://blog.seidel-philipp.de/fixed-inverter-mod-for-tbs-crossfire-and-frsky-qx7/).

<img src="https://raw.githubusercontent.com/AlessandroAU/ExpressLRS/master-dev/img/FrSky%20R9M%20(2018%20model)%20resistor%20mod.png" width="100%">

## Target: FrSky R9 Lite

Before flashing, disable 'Readout Protection'.  To do this download the [ST-LINK Utility](https://www.st.com/en/development-tools/stsw-link004.html) and follow this quick [how to video](https://youtu.be/SEYQ1HpRmk0).

1. Remove the cover from module
2. Disconnect the cable from the larger circuit board, but leave the board in the case and leave antenna connected
3. Connect wires to STLink as shown
![](https://github.com/AlessandroAU/ExpressLRS/blob/de61d9f59d5b606ccd5b92ceb5f666d33646c938/img/stlink_connection_r9m_lite.JPG?raw=true)

4. Plug STLink into your computer and open ExpressLRS repo in vscode
5. In the platformio toolbar, expand the folder in the tree for `env:R9M_TX_Frsky_R9M_LITE_via_STLINK`, and click **Upload**
6. If the upload was successful, you should see the success message in the terminal output as shown here:
![](https://github.com/AlessandroAU/ExpressLRS/blob/de61d9f59d5b606ccd5b92ceb5f666d33646c938/img/flash_success_r9m_lite_stlink.PNG)

## Target: FrSky R9 Mini, or R9MM

Follow [THIS](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9MM-R9MINI-using-FTDI-adapter) if you don't have a STLinkv2

Before flashing, disable 'Readout Protection'.  To do this download the [ST-LINK Utility](https://www.st.com/en/development-tools/stsw-link004.html) and follow this quick [how to video](https://youtu.be/SEYQ1HpRmk0).

1. Connect your STLink v2 to the 4 small pads GND, DIO (Data), CLK (Clock), 3.3V:
<img src="https://raw.githubusercontent.com/AlessandroAU/ExpressLRS/master-dev/Doc/r9mm_mini_pinout.png" width="50%">

2. Select the `env:FrSky_RX_R9MM_R9MINI_via_STLINK` target and `Upload`.
3. After connecting RX (A10) and TX (A9) to a flight controller and setting up the receiver with the CRSF serial protocol, the `env:FrSky` target may now be used for future uploads through [Passthrough](https://github.com/AlessandroAU/ExpressLRS/wiki/BF-Passthrough).

## ✅ Congratulations! You are getting close!

🤜 [Next Up: Setup Radio and FC](https://github.com/AlessandroAU/ExpressLRS/wiki/OpenTX-and-Betaflight-Setup)