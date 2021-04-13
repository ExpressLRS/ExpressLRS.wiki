![Software-Banner](https://raw.githubusercontent.com/AlessandroAU/ExpressLRS/a5ba7ae0a72c8f6bc77f1fd3cffc7b8dd438e07a/img/software.png)
# Flashing R9mm/mini using OpenTX

If you have an `OpenTX` Transmitter with a `SmartPort`, you can now flash your receivers bootloader thank's to Cruwaller's updated bootloader 🔥

## Flashing Bootloader

1. **Copy** [`r9mm_elrs_bl.frk`](https://github.com/AlessandroAU/ExpressLRS/blob/master/src/bootloader/r9mm_elrs_bl.frk) to your memory card 👭 **NOTE: OPEN LINK AND THEN PRESS DOWNLOAD** (Improper download results in a broken file that will not allow flashing elrs even after flashing the bootloader reported ok. The fix is to download a good bootloader file and flash again.) 
(**NOTE**: If you have the issue where red+green leds are illuminated constantly you might have a bad buttton on the RX, use this file instead which has the button disabled: https://discordapp.com/channels/596350022191415318/596350022191415320/777565041921884210)
2. **Wire** the receiver to the `SmartPort` as shown in the image below (⚫  - `GND`, 🔴  - `5V`, 🟡  - `S.Port`) 
<img src="https://cdn.discordapp.com/attachments/738450139693449258/773630998822780948/image0.jpg" width="40%">

3. **Flash** the `.frk` via the `S.port` flashing option in `OpenTX` ⚡ 
4. **Unplug** receiver ✂️ 

## Flashing ExpressLRS

1. **Wire** the receiver to the flight controller as shown, please add `+` and `-` for the power, remove SBUS/s.port wires from RX and FC if installed :atom: 
<img src="https://media.discordapp.net/attachments/738450139693449258/771835630426128444/image0.png" width="40%">

### IMPORTANT! If you previously were using F.port you will have modified the serial inversion settings, these must be set back to default before flashing will work!. Go to betalight cli, type **serialrx_inverted = OFF**, press enter, then **serialrx_halfduplex = OFF**, then type **save** and enter once more.

2. **Configure** serial port for `Crossfire` using the configurator "like usual" ⚔️ 
3. **Disconnect** the configurator and **unplug** the FC 🟥 
4. **Upload** firmware using the `env:Frsky_RX_R9MM_R9MINI_via_BetaflightPassthrough` Target in `platformio` ⬆️ 
    - If RX is powered by USB **Press Button** while plugging in the FC, then Upload
    - If RX is powered by LiPo: **Plug** the flight controller, then Upload, then when PIO says `Attempting to reboot into bootloader`, plug in Battery 🔌


## Troubleshooting
If you absolutely cannot get passthrough to work  
1. Confirm you wiring - TX to RX, RX to TX
2. Confirm your betaflight setup. Correct port, CRSF, serial_inverted = OFF, half_duplex = OFF (do "get serial" in CLI)
3. Confirm you have correct bootloader and that you downloaded it correctly, read note at top about downloading.  
4. **ATOMIC OPTION**.... Use [ST-LINK method](https://github.com/ExpressLRS/ExpressLRS/wiki/Flashing-R9MM-R9MINI-using-STLink-v2). This will remove your Frsky bootloader. This means you will not be able to flash frsky firmware back to the rx.


## Updating
Updating is simple, just upload the latest firmware using the `env:Frsky_RX_R9MM_R9MINI_via_BetaflightPassthrough` target in `platformio`.  
**No button pressing or lipo plugging after hitting upload necessary.**

**Done!** Your receiver should now be bound to your transmitter. Go Fly! 🚁 