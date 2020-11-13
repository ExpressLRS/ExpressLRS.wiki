# Flashing R9M TX

Here is a 2min demo showing the steps below https://youtu.be/DG3f-lnNlms

An updated build of Opentx will be required to flash the .elrs file https://github.com/AlessandroAU/ExpressLRS/tree/master-dev/OpenTX

Compile ExpressLRS using `platformio` and copy `\src\.pio\build\Frsky_TX_R9M_via_STLINK\firmware.elrs` along with [`r9m_elrs_bl.frk`](https://github.com/AlessandroAU/ExpressLRS/blob/master-dev/src/bootloader/r9m_elrs_bl.frk) onto the SD card.  **OPEN LINK AND THEN PRESS DOWNLOAD**

Flash `r9m_elrs_bl.frk` to your module, then flash `firmware.elrs`.  You should now hear the ELRS startup tones and you are finished.

Unless you have a QX7 or other Radio which allows a selectable baud-rate of `115200` you **WILL** need to do the resistor mod to enable `400k` baud on the [R9M 2018](https://github.com/AlessandroAU/ExpressLRS/wiki/Inverter-Mod-for-R9M-2018)