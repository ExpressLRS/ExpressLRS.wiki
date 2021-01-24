![Hardware-Banner](https://raw.githubusercontent.com/AlessandroAU/ExpressLRS/master-dev/img/hardware.png)
# Off-The-Shelf Hardware

ExpressLRS can be flashed to a range of different targets for both the transmitter module (TX) and the receiver (RX). This page describes the hardware options and their differences. See [Flashing ExpressLRS](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-ExpressLRS) for info on how to get ExpressLRS onto these targets. 

For reference, :heavy_check_mark: means **full support**, :heavy_minus_sign: means **supported**, but **not documented**, and :x: means **unsupported**.

# 2.4GHz
## TX
Currently **only** DIY TXes are available see [here](https://github.com/AlessandroAU/ExpressLRS/tree/master/PCB/2400MHz)
## RX
| Name | Reversable? | STLink | FTDI | OpenTX |
| --- | --- | --- | --- | --- |
| Ghost Atto  | :x: | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-Ghost-Rx) | :x: | :x: |
| Ghost Zepto | :x: | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-Ghost-Rx) | :x: | :x: |

# 900Mhz
## TX
| Name | Reverseable? | Required Mods for High Baud | Power limit | USB | STLink | FTDI | OpenTX | Recommended way of flashing |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TTGO LoRa v1 | :heavy_minus_sign: | Enclosure, Pin Header & Voltage Reg | 10mW | :heavy_check_mark: | :x: | :x: | | USB |
| TTGO LoRa v2 | :heavy_minus_sign: | Enclosure, Pin Header & Voltage Reg | 50mW | :heavy_check_mark: | :x: | :x: | | USB |
| FrSky R9M (2018) | :heavy_check_mark: | [Inverter mod on module](https://github.com/AlessandroAU/ExpressLRS/wiki/Inverter-Mod-for-R9M-2018) and maybe on [Transmitter](https://github.com/AlessandroAU/ExpressLRS/wiki/Inverter-Mod-for-R9M-2018#transmitter-notes) | 1W* | :x: | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-TX-with-STLink#r9m) | :heavy_check_mark: | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9M-TX) | OpenTX |
| FrSky R9M (2019) | :heavy_check_mark: | Possibly inverter mod on [Transmitter](https://github.com/AlessandroAU/ExpressLRS/wiki/Inverter-Mod-for-R9M-2018#transmitter-notes) | 1W* | :x: | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-TX-with-STLink#r9m) | :heavy_check_mark: | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9M-TX) | OpenTX |
| FrSky R9M Lite | :heavy_check_mark: | | 50mW** | :x: | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-TX-with-STLink#r9m-lite) | | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9M-TX) | OpenTX |

\* For > 250mW [Fan mod](https://github.com/AlessandroAU/ExpressLRS/wiki/R9M-Fan-Mod-Cover) is heavily recommended  
\** FrSky is running the rf chip out of specification at 100mW, so it's being limited to 50mW in ELRS

## RX
Additionally all RXes support updating the firmware after having flashed the expressLRS bootloader.
| Name | Reverseable? | STLink | FTDI | OpenTX |
| --- | --- | --- | --- | --- |
| FrSky R9 Mini | :heavy_check_mark: | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9MM-R9MINI-using-STLink-v2) | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9MM-R9MINI-using-FTDI-adapter) | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9MM-R9MINI-with-TX) |
| FrSky R9MM | :heavy_check_mark: | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9MM-R9MINI-using-STLink-v2) | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9MM-R9MINI-using-FTDI-adapter) | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9MM-R9MINI-with-TX) |
| FrSky R9slim PLUS | :heavy_check_mark: | :heavy_minus_sign: | :heavy_minus_sign: | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9slim-PLUS-(2-Antennas)-with-TX) |
| FrSky R9slim PLUS OTA | :heavy_check_mark: | :heavy_minus_sign: | :heavy_minus_sign: | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9slim-PLUS-(2-Antennas)-with-TX) |
| FrSky R9mx | :heavy_check_mark: |:heavy_minus_sign: | :heavy_minus_sign: | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9mx-with-TX) |
| Jumper R900 mini | :x: | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-Jumper-R900-Mini-with-STLink)| :heavy_minus_sign: | :x: | 
