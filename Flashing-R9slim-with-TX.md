# Flashing RXs using a Transmitter

If you have an `OpenTX` Transmitter with a `SmartPort`, you can now flash your receivers bootloader thank's to Cruwaller's updated bootloader 🔥

## Flashing Bootloader

1. **Copy** [`r9slimPlus_elrs_bl.frk`](https://github.com/AlessandroAU/ExpressLRS/blob/master-dev/src/bootloader/r9slimPlus_elrs_bl.frk) to your memory card 👭 
2. **Wire** the receiver to the `SmartPort` as shown in the image below (🟠   - `S.Port`) 
<img src="https://media.discordapp.net/attachments/738450139693449258/775804526971977758/image0.jpg?width=1092&height=1456" width="40%">

3. **Flash** the `.frk` via the `S.port` flashing option in `OpenTX` ⚡ 
4. **Unplug** receiver ✂️ 

## Flashing ExpressLRS

1. **Wire** the receiver to the flight controller as shown :atom: 
<img src="https://media.discordapp.net/attachments/738450139693449258/775492927568216094/20201110_004928.jpg" width="40%">

2. **Configure** serial port for `Crossfire` using the configurator "like usually" ⚔️ 
3. **Hold the button** on the receiver when plugging the flight controller into the `USB` port 🔌
4. **Disconnect** the configurator, but leave it open (press the `Disconnect` button) 🟥 
5. **Upload** firmware using the `env:Frsky_RX_R9SLIMPLUS_via_BetaflightPassthrough` Target in `platformio` ⬆️  

## Antenna Wiring
Currently, **only** the `right antenna` works with ELRS❗ 

<img src="https://media.discordapp.net/attachments/738450139693449258/775492960204488725/20201110_003213.jpg" width="40%">

## Updating
Updating is simple, just upload the latest firmware using the `env:Frsky_RX_R9SLIMPLUS_via_BetaflightPassthrough` target in `platformio` 

**Done!** Your receiver should now be bound to your transmitter. Go Fly! 🚁 