![Software-Banner](https://raw.githubusercontent.com/AlessandroAU/ExpressLRS/a5ba7ae0a72c8f6bc77f1fd3cffc7b8dd438e07a/img/software.png)

# Flashing Ghost TX

Flashing the Ghost RX's is currently a **1 WAY** flash once you flash ExpressLRS to the TX you **will not** be able to use them with Ghost RX's.  You will need a `StLink V2` to flash the TX

1. Wire `3.3v`, `GND`, `CLK`, and `DIO` to their respective pins on the RX from the StLink. (You can power with the stlink but in this image I am going to use my radio to power the module. 
<img src="https://i.imgur.com/58wxHZe.png" width = "80%">
<img src="https://i.imgur.com/vztruRj.png" width = "80%">

2. Select the `env:GHOST_2400_TX_via_STLINK` in VisualStudio target and **Upload**.

Step 1: Change branch to develop

Step 2: Click on default 

Step 3: Search for GHOST_2400_TX_stlink and select it

Step 4: Click on the explorer (ctrl-shift-e) 

Step 5: Select user_defines.txt

Step 6: Remove the `#` before `-DRegulatory_Domain_ISM_2400` (This tells the program to use that line)

Step 7: Click PlatformIO: Upload

<img src="https://i.imgur.com/qm72qWB.png" width = "100%">


Done! Your transmitter should now be bound to your transmitter. Go Fly! 🚁

## Two antennas? Which one is which? 
Currently ExpressLRS is only using one antenna for TX and one for RX. 
<img src="https://i.imgur.com/rOnznmY.png" width = "80%">