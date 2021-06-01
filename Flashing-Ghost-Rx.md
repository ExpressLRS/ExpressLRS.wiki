![Software-Banner](https://raw.githubusercontent.com/AlessandroAU/ExpressLRS/a5ba7ae0a72c8f6bc77f1fd3cffc7b8dd438e07a/img/software.png)

# Flashing Ghost Atto/Zepto RX's

Flashing the Ghost RX's is currently a **1 WAY** flash once you flash ExpressLRS to these RX's you **will not** be able to use them with Ghost TX.  You will need a `StLink V2` to flash the RX's

1. Wire `3.3v`, `GND`, `CLK`, and `DIO` to their respective pins on the RX from the StLink.
<img src="https://github.com/ExpressLRS/ExpressLRS-Hardware/raw/master/img/GHST_ATTO_V1.1_PINOUT.png" width = "30%">

2. Select the `env:GHOST_ATTO_2400_via_STLINK` in VisualStudio target and **Upload**.
3. After connecting RX and TX to a flight controller and setting up the receiver with the CRSF serial protocol, the `env:GHOST_ATTO_2400_via_Passthrough` target may now be used for future uploads through [Passthrough](https://github.com/AlessandroAU/ExpressLRS/wiki/BF-Passthrough).

Done! Your receiver should now be bound to your transmitter. Go Fly! 🚁



