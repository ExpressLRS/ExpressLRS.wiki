![Other-Banner](https://raw.githubusercontent.com/AlessandroAU/ExpressLRS/master-dev/img/other.png)

# Flashing Ghost Atto/Zepto RX's

Flashing the Ghost RX's is currently a **1 WAY** flash once you flash ExpressLRS to these RX's you **will not** be able to use them with Ghost TX.  You will need a `StLink V2` to flash the RX's

1. Wire `3.3v`, `GND`, `CLK`, and `DIO` to their respective pins on the RX from the StLink.
<img src="https://github.com/AlessandroAU/ExpressLRS/raw/master-dev/img/GHST_ATTO_V1.1_PINOUT.png" width = "30%">
2. Select the `Select the env:GHOST_ATTO_2400_via_STLINK` in VisualStudio target and Upload.
3. After connecting RX (A10) and TX (A9) to a flight controller and setting up the receiver with the CRSF serial protocol, the `env:FrSky` target may now be used for future uploads through [Passthrough](https://github.com/AlessandroAU/ExpressLRS/wiki/BF-Passthrough).

After you've followed the directions above and have setup user_defines.txt you should be able to click upload via stlink using the ghost atto target.


