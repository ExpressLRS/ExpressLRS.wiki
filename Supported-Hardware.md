![Hardware-Banner](https://raw.githubusercontent.com/ExpressLRS/ExpressLRS-hardware/master/img/hardware.png)
# Off-The-Shelf Hardware

ExpressLRS can be flashed to a range of different targets for both the transmitter module (TX) and the receiver (RX). This page describes the hardware options and their differences. See [Flashing ExpressLRS](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-ExpressLRS) for info on how to get ExpressLRS onto these targets. 

For reference,  
:heavy_check_mark: **Full support**  
:heavy_minus_sign:  **Supported**,but **not documented**  
:x:  **Unsupported**.  
:link: **Link** to specific wiki flashing page.  
`Rev.?` Denotes reversible, written in shorthand for space.  
All prices are in United State Dollars unless otherwise noted. 

## 2.4GHz
### TX
| Name | Price | Rev.? | Required Mods | Power limit | Wi-Fi | STLink | FTDI | OTX | Target |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [Ghost TX](https://www.immersionrc.com/fpv-products/ghost/) | $80 | :x: | None! | 250 mW | :x: | [:heavy_check_mark::link:](https://github.com/ExpressLRS/ExpressLRS/wiki/Flashing-Ghost-TX) | :x: | :heavy_check_mark: |
| [DIY JR](https://github.com/ExpressLRS/ExpressLRS-Hardware/tree/master/PCB/2400MHz/TX_SX1280) | ~$45 | :heavy_minus_sign: | Just Build It! | 250 mW   | [:heavy_check_mark::link:](https://github.com/ExpressLRS/ExpressLRS/wiki/Wi%E2%80%90Fi-Updating)* | :x: | [:heavy_check_mark::link:](https://github.com/ExpressLRS/ExpressLRS/wiki/Flashing-DIY-TXes-via-USB) | :x: | `DIY_2400_TX_ESP32_SX1280_E28_via_UART` |
| [DIY Slim](https://github.com/ExpressLRS/ExpressLRS-Hardware/tree/master/PCB/2400MHz/TX_SX1280_Slim) | ~$45 | :heavy_minus_sign: | Just Build It! |  250 mW | [:heavy_check_mark::link:](https://github.com/ExpressLRS/ExpressLRS/wiki/Wi%E2%80%90Fi-Updating)* | :x: | [:heavy_check_mark::link:](https://github.com/ExpressLRS/ExpressLRS/wiki/Flashing-DIY-TXes-via-USB) | :x: | `DIY_2400_TX_ESP32_SX1280_E28_via_UART` |
| [DIY Slimmer](https://github.com/ExpressLRS/ExpressLRS-Hardware/tree/master/PCB/2400MHz/TX_SX1280_Slimmer) | ~$45 | :heavy_minus_sign: | Just Build It! | 250 mW | [:heavy_check_mark::link:](https://github.com/ExpressLRS/ExpressLRS/wiki/Wi%E2%80%90Fi-Updating)* | :x: | [:heavy_check_mark::link:](https://github.com/ExpressLRS/ExpressLRS/wiki/Flashing-DIY-TXes-via-USB) | :x: |  `DIY_2400_TX_ESP32_SX1280_E28_via_UART` |
| [SIYI FM30](http://siyi.biz/cn/datalink/Module/overview/) | $40 | :x: | None | 100mW (150mW coming in 1.1) | :x: | [:heavy_check_mark::link:](https://github.com/ExpressLRS/ExpressLRS/wiki/SIYI-FM30-TX-and-FR-Mini-RX-Hardare) | :x: | *USB |  `FM30_TX_via_STLINK` |
| [HappyModel ES24TX](http://www.happymodel.cn/index.php/2021/04/12/happymodel-2-4g-expresslrs-elrs-micro-tx-module-es24tx/) | $30 | :heavy_minus_sign: | None | 250mW | :heavy_check_mark: | :x: | :x: | :heavy_check_mark: |

\* Feature available after the first flash                                                  

### RX
| Name | Price | Rev.? | STLink | FTDI | OTX |  Target |
| --- | --- | --- | --- | --- | --- | --- |
| [Ghost Atto](https://www.immersionrc.com/fpv-products/ghost/)  | $30 | :x: | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-Ghost-Rx) | :x: | Passthrough** | `GHOST_ATTO_2400_RX_via_X`|
| [Ghost Zepto](https://www.immersionrc.com/fpv-products/ghost/) |  $30 | :x: | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-Ghost-Rx) | :x: | Passthrough** |`GHOST_ATTO_2400_RX_via_X`|
| [Nano RX](https://github.com/ExpressLRS/ExpressLRS-Hardware/tree/master/PCB/2400MHz/RX_Nano)| ~$25 | :heavy_minus_sign: | :x: | [:heavy_check_mark::link:](https://github.com/ExpressLRS/ExpressLRS/wiki/Building-an-Esp-Rx#flashing-custom-rx) | :x: | `DIY_2400_RX_ESP8285_SX1280_via_X` |
| [Nano Ceramic RX](https://github.com/ExpressLRS/ExpressLRS-Hardware/tree/master/PCB/2400MHz/RX_Nano_Ceramic)| ~$30 | :heavy_minus_sign: | :x: | [:heavy_check_mark::link:](https://github.com/ExpressLRS/ExpressLRS/wiki/Building-an-Esp-Rx#flashing-custom-rx) | :x: | `DIY_2400_RX_ESP8285_SX1280_via_X` |
| SIYI FR Mini | $23 | :x: | [:heavy_check_mark::link:](https://github.com/ExpressLRS/ExpressLRS/wiki/SIYI-FM30-TX-and-FR-Mini-RX-Hardare) | :x: | * Passthrough **| `FM30_RX_MINI_via_STLINK` |
| HappyModel PP1 | $15-$20 | :heavy_minus_sign: | :x: | :x: | Passthrough** | `HappyModel_PP_2400_RX_via_X` |
| HappyModel EP1, EP2 | $13-$17 | :heavy_minus_sign: | :x: | :x: | Wi-Fi | `HappyModel_EP_2400_RX_via_X` |

\* Feature available after the first flash

\**Passthrough can be achieved if your Flight Controller is equipped with Betaflight or Inav firmware.

### F/C  
- [HappyModel AIO 2.4](https://github.com/ExpressLRS/ExpressLRS/wiki/ElrsF2-2G4-HappyModel-aio)

## 900Mhz
### TX
| Name | Price | Rev.? | Required Mods | Power limit | USB | STLink | FTDI | OTX | Target |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [TTGO LoRa v1](http://www.lilygo.cn/products.aspx?TypeId=50003&fid=t3:50003:3) | ~$30 | :heavy_minus_sign: | Enclosure, Pin Header & Voltage Reg | 10mW | :heavy_check_mark: | :x: | :x: | :x: |
| [TTGO LoRa v2](http://www.lilygo.cn/products.aspx?TypeId=50003&fid=t3:50003:3) | ~$40 | :heavy_minus_sign: | Enclosure, Pin Header & Voltage Reg | 50mW | :heavy_check_mark: | :x: | :x: | :x: |
| [FrSky R9M (2018)](https://www.frsky-rc.com/product/r9m/) | N/A | :heavy_check_mark: | [Inverter mod on module](https://github.com/AlessandroAU/ExpressLRS/wiki/Inverter-Mod-for-R9M-2018) and maybe on [Transmitter](https://github.com/AlessandroAU/ExpressLRS/wiki/Inverter-Mod-for-R9M-2018#transmitter-notes) | 1W* | :x: | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-TX-with-STLink#r9m) | :heavy_minus_sign: | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9M-TX) |
| [FrSky R9M (2019)](https://www.frsky-rc.com/product/r9m-2019/) | $48 | :heavy_check_mark: | Possibly inverter mod on [Transmitter](https://github.com/AlessandroAU/ExpressLRS/wiki/Inverter-Mod-for-R9M-2018#transmitter-notes) | 1W* | :x: | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-TX-with-STLink#r9m) | :heavy_minus_sign: | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9M-TX) |
| [FrSky R9M Lite](https://www.frsky-rc.com/product/r9m-lite/) | $45 | :heavy_check_mark: | None! | 50mW** | :x: | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-TX-with-STLink#r9m-lite) | :heavy_minus_sign: | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9M-TX) |
| [FrSky R9M Lite Pro](https://www.frsky-rc.com/product/r9m-lite-pro/) | $60 | :heavy_check_mark: | None! | 1W | :x: | :heavy_check_mark: | :x: | :x: |
| HappyModel ES915TX | $30 | :heavy_minus_sign: | None | 1W* | :x: | :x: | :x: | :heavy_check_mark: |

\* For > 250mW [Fan mod](https://github.com/AlessandroAU/ExpressLRS/wiki/R9M-Fan-Mod-Cover) is heavily recommended  
\** FrSky is running the rf chip out of specification at 100mW, so it's being limited to 50mW in ELRS

### RX
| Name | Price | Rev.? | STLink | FTDI | OpenTX | Target |
| --- | --- | --- | --- | --- | --- | --- |
| [FrSky R9 Mini](https://www.frsky-rc.com/product/r9-mini-ota/)* | $20 | :heavy_check_mark: | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9MM-R9MINI-using-STLink-v2) | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9MM-R9MINI-using-FTDI-adapter) | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9MM-R9MINI-with-TX) |
| [FrSky R9mm](https://www.frsky-rc.com/product/r9-mm-ota/)* | $20 | :heavy_check_mark: | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9MM-R9MINI-using-STLink-v2) | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9MM-R9MINI-using-FTDI-adapter) | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9MM-R9MINI-with-TX) |
| [FrSky R9 Slim](https://www.frsky-rc.com/product/r9-slim/) | $25 | :x: | :heavy_check_mark: | :heavy_minus_sign: | :heavy_check_mark: | `Frsky_RX_R9SLIM_via_STLINK`
| [FrSky R9 Slim+](https://www.frsky-rc.com/product/r9-slim-ota/)* | $25 | :heavy_check_mark: | :heavy_minus_sign: | :heavy_minus_sign: | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9slim-PLUS-(2-Antennas)-with-TX) |
| [FrSky R9mx](https://www.frsky-rc.com/product/r9-mx/) | $20 | :heavy_check_mark: |:heavy_minus_sign: | :heavy_minus_sign: | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9mx-with-TX) |
| [Jumper R900 mini](https://www.jumper-b2b.com/jumper-r900-mini-receiver-900mhz-long-range-rx-p0083.html) | $15 | :x: | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-Jumper-R900-Mini-with-STLink)| :heavy_minus_sign: | :x: |
| HappyModel ES915RX | $25? | :heavy_minus_sign: | :x: | :x: | Passthrough** |
 
\* OTA and non-OTA versions are both supported

\** Passthrough can be achieved if your Flight Controller is equipped with Betaflight or Inav firmware.

## Module Bay
A fantastic 3D printed JR Module Bay case was created by [Solidware](https://thangs.com/Solidware/JR-Module-Bay-ExpressLRS-No-Screws-No-Supports-16442). Use this instead of the one that comes with the HappyModel TXes.