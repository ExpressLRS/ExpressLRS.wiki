![Software-Banner](https://raw.githubusercontent.com/AlessandroAU/ExpressLRS/a5ba7ae0a72c8f6bc77f1fd3cffc7b8dd438e07a/img/software.png)

# Flashing R9mx using OpenTX

If you have an `OpenTX` Transmitter with a `SmartPort`, you can now flash your receivers bootloader thank's to Cruwaller's updated bootloader 🔥

## Flashing Bootloader

1. **Copy** [`r9mx_elrs_bl.frk`](https://github.com/AlessandroAU/ExpressLRS/blob/master-dev/src/bootloader/r9mx_elrs_bl.frk) to your memory card 👭
*NOTE: OPEN LINK AND THEN PRESS DOWNLOAD** (Improper download results in a broken file that will not allow flashing elrs even after flashing the bootloader reported ok. The fix is to download a good bootloader file and flash again.) 
2. **Wire** the receiver to the `SmartPort` as shown in the image below (⚫  - `GND`, 🔴  - `5V`, 🟡  - `S.Port`) 
<img src="https://media.discordapp.net/attachments/738450139693449258/776221962228727849/r9mx_copy.png" width="40%">

3. **Flash** the `.frk` via the `S.port` flashing option in `OpenTX` ⚡ 
4. **Unplug** receiver ✂️ 

## Flashing ExpressLRS

1. **Wire** the receiver to the flight controller as shown, please add `+` and `-` for the power :atom: 
<img src="https://cdn.discordapp.com/attachments/738450139693449258/771846339176824872/image0.jpg" width="40%">

2. **Configure** serial port for `Crossfire` using the configurator "like usually" ⚔️ 
3. **Disconnect** the configurator and **unplug** the FC 🟥 
4. **Upload** firmware using the `env:Frsky_RX_R9MX_via_BetaflightPassthrough` Target in `platformio` ⬆️ 
    - If RX is powered by USB **Press Button** while plugging in the FC, then Upload
    - If RX is powered by LiPo: **Plug** the flight controller, then Upload, then when PIO says `Attempting to reboot into bootloader`, plug in Battery 🔌


## Updating
Updating is simple, just upload the latest firmware using the `env:Frsky_RX_R9MX_via_BetaflightPassthrough` target in `platformio`.  
**No button pressing or lipo plugging after hitting upload necessary.**

**Done!** Your receiver should now be bound to your transmitter. Go Fly! 🚁 