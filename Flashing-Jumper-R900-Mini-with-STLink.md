![Software-Banner](https://raw.githubusercontent.com/AlessandroAU/ExpressLRS/a5ba7ae0a72c8f6bc77f1fd3cffc7b8dd438e07a/img/software.png)

# Flashing Jumper R900 Mini with STLink

1. Wire `3.3v`, `GND`, `CLK` (C), and `DIO` (D) to their respective pins on the RX from the StLink.
<img src="https://github.com/ExpressLRS/ExpressLRS-hardware/blob/master/img/r900mini-rx/r900mini-side2-closeup.jpg" width = "75%">

Because those pins are so small one option is to only solder a wire on the `CLK` and `DIO` then power it with the 5v pin with an external power source. 

2. Select the `env:Jumper_RX_R900MINI_via_STLINK` target in VSCode and **Upload**.

3. After connecting RX2 and TX2 (you will need to solder on the STM32 pins, see picture) to a flight controller and setting up the receiver with the CRSF serial protocol, the `env:Jumper_RX_R900MINI_via_Passthrough` target may now be used for future uploads through [Passthrough](https://github.com/AlessandroAU/ExpressLRS/wiki/BF-Passthrough).

NB Remember that TX2 on the R900 is an output and connects to the RX pin on the FC, and RX2 on the R900 is an input and connects to the TX pin on the FC.

Done! Your receiver should now be bound to your transmitter. Go Fly! 🚁

