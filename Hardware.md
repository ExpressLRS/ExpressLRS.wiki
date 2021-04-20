![Hardware-Banner](https://raw.githubusercontent.com/AlessandroAU/ExpressLRS/master-dev/img/hardware.png)
# Supported Hardware

ExpressLRS can be flashed to a range of different targets for both the transmitter module (TX) and the receiver (RX). This page describes the hardware options and their differences. See [Flashing ExpressLRS](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-ExpressLRS) for info on how to get ExpressLRS onto these targets. 

For reference, :heavy_check_mark: means **full support**, :heavy_minus_sign: means **supported**, but **not documented**, and :x: means **unsupported**. All prices are in United State Dollars unless otherwise noted. `Rev.?` means reversible, written in shorthand for space.

## Contents
- [FrSky Hardware](https://github.com/ExpressLRS/ExpressLRS/wiki/Hardware/FrSky)
-

## FrSky
FrSky is the original off the shelf hardware that was supported, and now there is great support for quite a significant range of R9 hardware

### TX
| Name | Price | Rev.? | Required Mods | Power limit | Flashing | Updating |
| --- | --- | --- | --- | --- | --- | --- |
| [FrSky R9M (2018)](https://www.frsky-rc.com/product/r9m/) | N/A | :heavy_check_mark: | [Inverter mod on module](https://github.com/AlessandroAU/ExpressLRS/wiki/Inverter-Mod-for-R9M-2018) and maybe on [Transmitter](https://github.com/AlessandroAU/ExpressLRS/wiki/Inverter-Mod-for-R9M-2018#transmitter-notes) | 1W* | [OpenTX](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9M-TX) | [OpenTX](https://github.com/AlessandroAU/ExpressLRS/wiki/Updating-R9M-TX) |
| [FrSky R9M (2019)](https://www.frsky-rc.com/product/r9m-2019/) | $48 | :heavy_check_mark: | Possibly inverter mod on [Transmitter](https://github.com/AlessandroAU/ExpressLRS/wiki/Inverter-Mod-for-R9M-2018#transmitter-notes) | 1W* | [OpenTX](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9M-TX) | [OpenTX](https://github.com/AlessandroAU/ExpressLRS/wiki/Updating-R9M-TX) |
| [FrSky R9M Lite](https://www.frsky-rc.com/product/r9m-lite/) | $45 | :heavy_check_mark: | None! | 50mW** | [OpenTX](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9M-TX) | [OpenTX](https://github.com/AlessandroAU/ExpressLRS/wiki/Updating-R9M-TX) |

\* For > 250mW [Fan mod](https://github.com/AlessandroAU/ExpressLRS/wiki/R9M-Fan-Mod-Cover) is heavily recommended  
\** FrSky is running the RF chip out of specification at 100mW, so it's being limited to 50mW in ELRS

### RX
| Name | Price | Rev.? | Flashing | Updating |
| --- | --- | --- | --- | --- |
| [FrSky R9 Mini](https://www.frsky-rc.com/product/r9-mini-ota/)* | $20 | :heavy_check_mark: | [TX Flashing](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9MM-R9MINI-with-TX) | [BF Passthrough](https://github.com/ExpressLRS/ExpressLRS/wiki/BF-Passthrough)
| [FrSky R9mm](https://www.frsky-rc.com/product/r9-mm-ota/)* | $20 | :heavy_check_mark: | [TX Flashing](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9MM-R9MINI-with-TX) | [BF Passthrough](https://github.com/ExpressLRS/ExpressLRS/wiki/BF-Passthrough)
| [FrSky R9 Slim+](https://www.frsky-rc.com/product/r9-slim-ota/)* | $25 | :heavy_check_mark: | [TX Flashing](https://github.com/ExpressLRS/ExpressLRS/wiki/Flashing-R9mx-with-TX) | [BF Passthrough](https://github.com/ExpressLRS/ExpressLRS/wiki/BF-Passthrough)
| [FrSky R9mx](https://www.frsky-rc.com/product/r9-mx/) | $20 | :heavy_check_mark: | [TX Flashing](https://github.com/ExpressLRS/ExpressLRS/wiki/Flashing-R9slim-PLUS-(2-Antennas)-with-TX) | [BF Passthrough](https://github.com/ExpressLRS/ExpressLRS/wiki/BF-Passthrough)

\* OTA and non-OTA versions are both supported


## 2.4GHz
### TX
| Name | Price | Rev.? | Required Mods | Power limit | Wifi | STLink | FTDI | OTX |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [Ghost TX](https://www.immersionrc.com/fpv-products/ghost/)** | $80 | :x: | None! | 250 mW | :x: | [:heavy_check_mark::link:](https://github.com/ExpressLRS/ExpressLRS/wiki/Flashing-Ghost-TX) | :x: | :x: |
| [DIY JR](https://github.com/AlessandroAU/ExpressLRS/tree/master/PCB/2400MHz/TX_SX1280) | ~$45 | :heavy_minus_sign: | Just Build It! | 250 mW   | [:heavy_check_mark::link:](https://github.com/ExpressLRS/ExpressLRS/wiki/WIFI-Updating)* | :x: | [:heavy_check_mark::link:](https://github.com/ExpressLRS/ExpressLRS/wiki/Flashing-DIY-TXes-via-USB) | :x: |
| [DIY Slim](https://github.com/AlessandroAU/ExpressLRS/tree/master/PCB/2400MHz/TX_SX1280_Slim) | ~$45 | :heavy_minus_sign: | Just Build It! |  250 mW | [:heavy_check_mark::link:](https://github.com/ExpressLRS/ExpressLRS/wiki/WIFI-Updating)* | :x: | [:heavy_check_mark::link:](https://github.com/ExpressLRS/ExpressLRS/wiki/Flashing-DIY-TXes-via-USB) | :x: |
| [DIY Slimmer](https://github.com/AlessandroAU/ExpressLRS/tree/master/PCB/2400MHz/TX_SX1280_Slimmer) | ~$45 | :heavy_minus_sign: | Just Build It! | 250 mW | [:heavy_check_mark::link:](https://github.com/ExpressLRS/ExpressLRS/wiki/WIFI-Updating)* | :x: | [:heavy_check_mark::link:](https://github.com/ExpressLRS/ExpressLRS/wiki/Flashing-DIY-TXes-via-USB) | :x: |
| SIYI FM30** | $40 | :x: | None | 100mW | :x: | :heavy_check_mark: | :x: | USB |
| HappyModel ES24TX** | $30 | :heavy_minus_sign: | None | 250mW | :heavy_check_mark: | :x: | :x: | :heavy_check_mark: |

\* Feature available after the first flash                                                  
\** Currently only on the [`origin/develop`](https://github.com/AlessandroAU/ExpressLRS/tree/develop) branch 

### RX
| Name | Price | Rev.? | STLink | FTDI | OTX | 
| --- | --- | --- | --- | --- | --- |
| [Ghost Atto](https://www.immersionrc.com/fpv-products/ghost/)  | $30 | :x: | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-Ghost-Rx) | :x: | :x: |
| [Ghost Zepto](https://www.immersionrc.com/fpv-products/ghost/) |  $30 | :x: | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-Ghost-Rx) | :x: | :x: |
| [Nano RX](https://github.com/AlessandroAU/ExpressLRS/tree/master/PCB/2400MHz/RX_Nano)| ~$25 | :heavy_minus_sign: | :x: | [:heavy_check_mark::link:](https://github.com/ExpressLRS/ExpressLRS/wiki/Building-an-Esp-Rx#flashing-custom-rx) | :x: |
| [Nano Ceramic RX](https://github.com/AlessandroAU/ExpressLRS/tree/master/PCB/2400MHz/RX_Nano_Ceramic)| ~$30 | :heavy_minus_sign: | :x: | [:heavy_check_mark::link:](https://github.com/ExpressLRS/ExpressLRS/wiki/Building-an-Esp-Rx#flashing-custom-rx) | :x: |
| SIYI FM30 mini** | $23 | :x: | :heavy_check_mark: | :x: | Betaflight | 
| HappyModel PP1** | $15-$20 | :heavy_minus_sign: | :x: | :x: | Betaflight |
| HappyModel EP1, EP2** | $13-$17 | :heavy_minus_sign: | :x: | :x: | wifi |

\** Currently only on the [`origin/develop`](https://github.com/AlessandroAU/ExpressLRS/tree/develop) branch 

## 900Mhz
### TX
| Name | Price | Rev.? | Required Mods | Power limit | USB | STLink | FTDI | OTX |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [TTGO LoRa v1](http://www.lilygo.cn/products.aspx?TypeId=50003&fid=t3:50003:3) | ~$30 | :heavy_minus_sign: | Enclosure, Pin Header & Voltage Reg | 10mW | :heavy_check_mark: | :x: | :x: | :x: |
| [TTGO LoRa v2](http://www.lilygo.cn/products.aspx?TypeId=50003&fid=t3:50003:3) | ~$40 | :heavy_minus_sign: | Enclosure, Pin Header & Voltage Reg | 50mW | :heavy_check_mark: | :x: | :x: | :x: |
| [FrSky R9M (2018)](https://www.frsky-rc.com/product/r9m/) | N/A | :heavy_check_mark: | [Inverter mod on module](https://github.com/AlessandroAU/ExpressLRS/wiki/Inverter-Mod-for-R9M-2018) and maybe on [Transmitter](https://github.com/AlessandroAU/ExpressLRS/wiki/Inverter-Mod-for-R9M-2018#transmitter-notes) | 1W* | :x: | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-TX-with-STLink#r9m) | :heavy_minus_sign: | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9M-TX) |
| [FrSky R9M (2019)](https://www.frsky-rc.com/product/r9m-2019/) | $48 | :heavy_check_mark: | Possibly inverter mod on [Transmitter](https://github.com/AlessandroAU/ExpressLRS/wiki/Inverter-Mod-for-R9M-2018#transmitter-notes) | 1W* | :x: | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-TX-with-STLink#r9m) | :heavy_minus_sign: | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9M-TX) |
| [FrSky R9M Lite](https://www.frsky-rc.com/product/r9m-lite/) | $45 | :heavy_check_mark: | None! | 50mW** | :x: | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-TX-with-STLink#r9m-lite) | :heavy_minus_sign: | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9M-TX) |
| HappyModel ES915TX** | $30 | :heavy_minus_sign: | None | 1W* | :x: | :x: | :x: | :heavy_check_mark: |

\* For > 250mW [Fan mod](https://github.com/AlessandroAU/ExpressLRS/wiki/R9M-Fan-Mod-Cover) is heavily recommended  
\** FrSky is running the rf chip out of specification at 100mW, so it's being limited to 50mW in ELRS

### RX
| Name | Price | Rev.? | STLink | FTDI | OpenTX |
| --- | --- | --- | --- | --- | --- |
| [FrSky R9 Mini](https://www.frsky-rc.com/product/r9-mini-ota/)* | $20 | :heavy_check_mark: | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9MM-R9MINI-using-STLink-v2) | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9MM-R9MINI-using-FTDI-adapter) | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9MM-R9MINI-with-TX) |
| [FrSky R9mm](https://www.frsky-rc.com/product/r9-mm-ota/)* | $20 | :heavy_check_mark: | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9MM-R9MINI-using-STLink-v2) | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9MM-R9MINI-using-FTDI-adapter) | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9MM-R9MINI-with-TX) |
| [FrSky R9 Slim+](https://www.frsky-rc.com/product/r9-slim-ota/)* | $25 | :heavy_check_mark: | :heavy_minus_sign: | :heavy_minus_sign: | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9slim-PLUS-(2-Antennas)-with-TX) |
| [FrSky R9mx](https://www.frsky-rc.com/product/r9-mx/) | $20 | :heavy_check_mark: |:heavy_minus_sign: | :heavy_minus_sign: | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9mx-with-TX) |
| [Jumper R900 mini](https://www.jumper-b2b.com/jumper-r900-mini-receiver-900mhz-long-range-rx-p0083.html) | $15 | :x: | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-Jumper-R900-Mini-with-STLink)| :heavy_minus_sign: | :x: |
| HappyModel ES915RX** | $25? | :heavy_minus_sign: | :x: | :x: | Betaflight |
 
\* OTA and non-OTA versions are both supported
\** Currently only on the [`origin/develop`](https://github.com/AlessandroAU/ExpressLRS/tree/develop) branch 

