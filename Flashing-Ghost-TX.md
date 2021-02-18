![Software-Banner](https://raw.githubusercontent.com/AlessandroAU/ExpressLRS/a5ba7ae0a72c8f6bc77f1fd3cffc7b8dd438e07a/img/software.png)

# Flashing Ghost TX

Flashing the Ghost RX's is currently a **1 WAY** flash once you flash ExpressLRS to the TX you **will not** be able to use them with Ghost RX's (running stock firmware, they **will work** [running ELRS](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-Ghost-Rx)).  You will need a `StLink V2` to flash the TX

1. Wire `3.3v`, `GND`, `CLK`, and `DIO` to their respective pins on the RX from the StLink. (You can power with the StLink but in this image I am going to use my radio to power the module. 
<img src="https://i.imgur.com/58wxHZe.png" width = "60%">
<img src="https://i.imgur.com/vztruRj.png" width = "60%">

2. Change branch to `origin/develop`

3. Select the `env:GHOST_2400_TX_via_STLINK` in VisualStudio target and **Upload**.

Done! Your transmitter should now be bound to your transmitter. Go Fly! 🚁

## How to Video:

<iframe width="560" height="315" src="https://www.youtube.com/embed/fHxx2Cc3Hz0" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

## Two antennas? Which one is which? 
Currently ExpressLRS is only using one antenna for TX and one for RX. 
<img src="https://i.imgur.com/rOnznmY.png" width = "80%">