![Software-Banner](https://raw.githubusercontent.com/ExpressLRS/ExpressLRS/a5ba7ae0a72c8f6bc77f1fd3cffc7b8dd438e07a/img/software.png)

# Flashing R9M TXes

**[Here](https://youtu.be/DG3f-lnNlms)** is a 2min demo showing the steps below. 💻 

This works for both the `R9M` and `R9 Lite` TX modules

## OpenTX
[OpenTX 2.3.12](https://www.open-tx.org/2021/06/14/opentx-2.3.12) or newer is required to flash the .elrs file. This version also contains support for crsfshot which is also needed. [FAQ: Why do I need to update OpenTX](https://github.com/ExpressLRS/ExpressLRS/wiki/FAQ#why-do-i-need-to-update-opentx)

## Files
You need 2 files on your Radio's SD card to flash, both should be in the `/FIRMWARE/` directory ⬆️ 
* Copy [`r9m_elrs_bl.frk`](https://github.com/ExpressLRS/ExpressLRS/blob/master/src/bootloader/r9m_elrs_bl.frk?raw=true) onto the SD card.
* Build a `firmware.elrs` using a `via_stock_BL` target to onto the SD card. Two options to create this file
  * Use the [Configurator](https://github.com/ExpressLRS/ExpressLRS-Configurator) to build, and copy the resulting file to the SD card
  * Compile ExpressLRS with VSCode ([Flashing ELRS](https://github.com/ExpressLRS/ExpressLRS/wiki/Flashing-ExpressLRS#building-targets-using-platformio)) and copy `YOURFOLDER\ExpressLRS\src\.pio\build\[target]\firmware.elrs` to the SD card

## Flashing
* Flash `r9m_elrs_bl.frk` to your TX module
  * Navigate in OpenTX to the TOOLS menu (hold MENU)
  * Page to the SD-HC CARD page, then the FIRMWARE folder
  * Flash the frk file by holding OK and selecting "Flash external module"
* Flash `firmware.elrs` to your TX module
  * Same procedure as above except hold OK and select "Flash external ELRS"
  * To update, only this second step/file is required from now on
* You should now hear the ELRS startup tones and you are finished. 🚁 

Unless you have a QX7 or other Radio which allows a selectable baud-rate of `115200` you **WILL** need to do the resistor mod to enable `400k` baud on the [R9M 2018](https://github.com/ExpressLRS/ExpressLRS/wiki/Inverter-Mod-for-R9M-2018)

## ✅ Done! R9M Flashed
🤜 [Now it's time to flash your RX](https://github.com/ExpressLRS/ExpressLRS/wiki/Flashing-ExpressLRS#frsky-rxes)