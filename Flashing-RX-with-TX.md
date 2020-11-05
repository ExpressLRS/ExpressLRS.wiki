# Flashing RXs with a TX

If you have an `OpenTX` Transmitter, you can now flash your RX's bootloader thank's to Cruwaller's updated bootloader 🔥

## Flashing Bootloader

1. Copy [`r9mm_elrs_bl.frk`](https://github.com/AlessandroAU/ExpressLRS/blob/master-dev/src/bootloader/r9mm_elrs_bl.frk) to your TX's SD Card 👭 
2. Wire the R9mm to the handset using `S.Port` as shown in the image below (⚫  - `GND`, 🔴  - `5V`, 🟡  - `S.Port`) 
<img src="https://cdn.discordapp.com/attachments/738450139693449258/773630998822780948/image0.jpg" width="40%">

3. Flash the `.frk` using `S.port` flashing on the TX ⚡ 
4. Unplug RX from the Transmitter ✂️ 

## Flashing ELRS

1. Connect RX to FC using "ELRS CRSF wiring"
<img src="https://media.discordapp.net/attachments/738450139693449258/771835630426128444/image0.png" width="40%">

2. Configure serial port, CRSF and **disable Telemetry** for now ⚠️ 

**Then EITHER**

3. Hold the RX button when plugging the FC into the USB 🔌 
4. Upload ELRS using the `env:FrSky_r9mm_via_Betaflight_Passthrough Target` in PIO (Make sure you are disconnected from configurator!) ⬆️  

**OR (Telemetry can be Enabled)**

3. Plugin FC (but **DON'T** power RX) ✊ 
4. Upload ELRS using the `env:FrSky_r9mm_via_Betaflight_Passthrough` Target in PIO (Make sure you are disconnected from configurator!) ⚡ 
5. When PIO asks for Bootloader, power on RX (do not press button) 🔛  
<img src="https://media.discordapp.net/attachments/738450139693449258/773627401929883710/09-upload-wait.png" width ="40%">

**Done!** Your RX should now be bound to your TX. Go Fly! 🚁 