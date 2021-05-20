![Software-Banner](https://raw.githubusercontent.com/AlessandroAU/ExpressLRS/a5ba7ae0a72c8f6bc77f1fd3cffc7b8dd438e07a/img/software.png)

# Flashing R9 Slim Plus using OpenTX

If you have an `OpenTX` Transmitter with a `SmartPort`, you can now flash your receivers bootloader thank's to Cruwaller's updated bootloader 🔥

## Flashing Bootloader

1. **Copy** the correct bootloader to your memory card.
    - If you have an **ACCST** Slim+ download and copy [r9slim_plus_elrs_bl.frk](https://github.com/ExpressLRS/ExpressLRS/blob/master/src/bootloader/r9slim_plus_elrs_bl.frk?raw=true) to your memory card.
    - Otherwise if you have an **OTA/Access** Slim+ download and copy [r9slim_plus_ota_elrs_bl.frk](https://github.com/ExpressLRS/ExpressLRS/blob/master/src/bootloader/r9slim_plus_ota_elrs_bl.frk?raw=true) to your memory card.
2. **Wire** the receiver to the `SmartPort` as shown in the image below (🟠   - `S.Port`) 
<img src="https://github.com/ExpressLRS/ExpressLRS-Hardware/blob/master/img/wiki-from-discord/r9slim-to-tx.jpeg" width="40%">

3. **Flash** the `.frk` via the `S.port` flashing option in `OpenTX` ⚡ 
4. **Unplug** receiver ✂️ 

## Flashing ExpressLRS

1. **Wire** the receiver to the flight controller as shown :atom: 
<img src="https://github.com/ExpressLRS/ExpressLRS-Hardware/blob/master/img/wiki-from-discord/r9slim%20wiring.jpeg" width="40%">

2. **Configure** serial port for `Crossfire` using the configurator "like usually" ⚔️ 
3. **Disconnect** the configurator and **unplug** the FC 🟥 
4. **Upload** firmware using the `env:Frsky_RX_R9SLIMPLUS_via_BetaflightPassthrough` Target in `platformio` ⬆️ 
    - If RX is powered by USB **Press Button** while plugging in the FC, then Upload
    - If RX is powered by LiPo: **Plug** the flight controller, then Upload, then when PIO says `Attempting to reboot into bootloader`, plug in Battery 🔌

## Troubleshooting
If you absolutely cannot get passthrough to work  
1. Confirm you wiring - TX to RX, RX to TX
2. Confirm your betaflight setup. Correct port, CRSF, serialrx_inverted = OFF, serialrx_half_duplex = OFF (do "get serial" in CLI)
3. Confirm you have the correct bootloader for your accst/access varient of receiver flashed.
4. **ATOMIC OPTION**.... Use [ST-LINK method](https://github.com/ExpressLRS/ExpressLRS/wiki/Flashing-R9MM-R9MINI-using-STLink-v2). This will remove your Frsky bootloader. This means you will not be able to flash frsky firmware back to the rx.

## Antenna Wiring
This receiver supports diversity when built with the `-DUSE_DIVERSITY` option. Without that option, **only** the `right antenna` works with ELRS❗ 

<img src="https://github.com/ExpressLRS/ExpressLRS-Hardware/blob/master/img/wiki-from-discord/r9slim%20antenna.jpeg" width="40%">

## Updating
Updating is simple, just upload the latest firmware using the `env:Frsky_RX_R9SLIMPLUS_via_BetaflightPassthrough` target in `platformio` 

**Done!** Your receiver should now be bound to your transmitter. Go Fly! 🚁 