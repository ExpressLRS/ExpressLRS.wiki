![Software-Banner](https://raw.githubusercontent.com/AlessandroAU/ExpressLRS/a5ba7ae0a72c8f6bc77f1fd3cffc7b8dd438e07a/img/software.png)

# Flashing R9M TXes

**[Here](https://youtu.be/DG3f-lnNlms)** is a 2min demo showing the steps below. 💻 

This works for both the `R9M` and `R9 Lite` TX modules

## OpenTX
An updated build of Opentx will be required to flash the .elrs file https://github.com/AlessandroAU/ExpressLRS/tree/master-dev/OpenTX
- Download the correct .bin for your radio
- Flash the bin to your radio using normal OpenTX updating protocols (remember to back everything up!)

## Files
You need 2 files on your Radio's `SD Card` to flash: ⬆️ 
- Compile ExpressLRS (using build steps on [Flashing ELRS](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-ExpressLRS#building-targets-using-platformio)) using `platformio` and copy `YOURFOLDER\ExpressLRS\src\.pio\build\Frsky_TX_R9M_via_stock_BL\firmware.elrs` **or** `YOURFOLDER\ExpressLRS\src\.pio\build\Frsky_TX_R9M_Lite_via_stock_BL\firmware.elrs`, depending on your module type, onto the SD card.
- Copy [`r9m_elrs_bl.frk`](https://github.com/AlessandroAU/ExpressLRS/blob/master-dev/src/bootloader/r9m_elrs_bl.frk?raw=true) onto the SD card.  **NOTE: OPEN LINK AND THEN PRESS DOWNLOAD** (Improper download results in a broken file that will not allow flashing elrs even after flashing the bootloader reported ok. The fix is to download a good bootloader file and flash again.)

## Flashing
Flash `r9m_elrs_bl.frk` to your module, then flash `firmware.elrs`.  You should now hear the ELRS startup tones and you are finished. 🚁 

Unless you have a QX7 or other Radio which allows a selectable baud-rate of `115200` you **WILL** need to do the resistor mod to enable `400k` baud on the [R9M 2018](https://github.com/AlessandroAU/ExpressLRS/wiki/Inverter-Mod-for-R9M-2018)

## ✅ Done! R9M Flashed
🤜 [Now it's time to flash your RX](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-ExpressLRS#frsky-rxes)