![Other-Banner](https://raw.githubusercontent.com/ExpressLRS/ExpressLRS-hardware/master/img/other.png)

# **NOTE: This will overwrite your frsky bootloader. You will not be able to flash back to frsky firmware.**

1. Disable 'Readout Protection'. To do this download the [ST-LINK Utility](https://www.st.com/en/development-tools/stsw-link004.html) and follow this quick [how to video](https://youtu.be/SEYQ1HpRmk0). Or alternatively under linux you can use [openocd](https://github.com/ExpressLRS/ExpressLRS/wiki/Using-openocd-to-disable-Readout-Protection-on-an-R9M-or-an-R9MM).

2. Connect your STLink v2 to the 4 small pads GND, DIO (Data), CLK (Clock), 3.3V:
<img src="https://raw.githubusercontent.com/ExpressLRS/ExpressLRS-Hardware/master/Doc/r9mm_mini_pinout.png" width="50%">

3. Select the `env:FrSky_RX_R9MM_R9MINI_via_STLINK` in **Configurator** target and `Build & Flash`.
4. After connecting RX (A10) and TX (A9) to a flight controller and setting up the receiver with the CRSF serial protocol, the `env:FrSky` target may now be used for future uploads through [Passthrough](https://github.com/AlessandroAU/ExpressLRS/wiki/BF-Passthrough).