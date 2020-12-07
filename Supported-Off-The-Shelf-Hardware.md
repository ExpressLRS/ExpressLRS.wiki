![Hardware-Banner](https://raw.githubusercontent.com/AlessandroAU/ExpressLRS/master-dev/img/hardware.png)
# Off-The-Shelf Hardware

ExpressLRS can be flashed to a range of different targets for both the transmitter module (TX) and the receiver (RX). This page describes the hardware options and their differences. See [Flashing ExpressLRS](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-ExpressLRS) for info on how to get ExpressLRS onto these targets.

## Contents
- [2.4GHz](https://github.com/AlessandroAU/ExpressLRS/wiki/Supported-Off-The-Shelf-Hardware#2.4GHz)
- [900MHz](https://github.com/AlessandroAU/ExpressLRS/wiki/Supported-Off-The-Shelf-Hardware#900MHz)

# 2.4GHz
## TX
Currently only DIY
## RX
| Name | Reverseable Flashing? | STLink | FTDI | OpenTX |
| --- | --- | --- | --- | --- |
| Ghost Atto  | :x: | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-Ghost-Rx) | :x: | :heavy_minus_sign: |
| Ghost Zepto | :x: | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-Ghost-Rx) | :x: | :heavy_minus_sign: |

# 900Mhz
## TX
| Name | Reverseable Flashing? | Required Mods to make Module | Power limit | USB | STLink | FTDI | OpenTX | Recommended way of flashing |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TTGO LoRa v1 | :heavy_minus_sign: | Enclosure, Pin Header & Voltage Reg | 10mW | :heavy_check_mark: | :x: | :x: | | USB |
| TTGO LoRa v2 | :heavy_minus_sign: | Enclosure, Pin Header & Voltage Reg | 50mW | :heavy_check_mark: | :x: | :x: | | USB |
| FrSky R9M (2018) | :heavy_check_mark: | [Inverter mod on module](https://github.com/AlessandroAU/ExpressLRS/wiki/Inverter-Mod-for-R9M-2018) and maybe on [Transmitter](https://github.com/AlessandroAU/ExpressLRS/wiki/Inverter-Mod-for-R9M-2018#transmitter-notes) | 1W* | :x: | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-TX-with-STLink#r9m) | :heavy_check_mark: | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9M-TX) | OpenTX |
| FrSky R9M (2019) | :heavy_check_mark: | Possibly inverter mod on [Transmitter](https://github.com/AlessandroAU/ExpressLRS/wiki/Inverter-Mod-for-R9M-2018#transmitter-notes) | 1W* | :x: | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-TX-with-STLink#r9m) | :heavy_check_mark: | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9M-TX) | OpenTX |
| FrSky R9M Lite | :heavy_check_mark: | | 50mW** | :x: | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-TX-with-STLink#r9m-lite) | | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9M-TX) | OpenTX |

\* For > 250mW [Fan mod](https://github.com/AlessandroAU/ExpressLRS/wiki/R9M-Fan-Mod-Cover) is heavily recommended  
\** FrSky is running the rf chip out of specification at 100mW, so it's being limited to 50mW in ELRS

## RX
Additonally all RX support updating the firmware after having flashed the expressLRS bootloader.
| Name | Reverseable Flashing? | STLink | FTDI | OpenTX |
| --- | --- | --- | --- | --- |
| FrSky R9 Mini | | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9MM-R9MINI-using-STLink-v2) | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9MM-R9MINI-using-FTDI-adapter) | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9MM-R9MINI-with-TX) |
| FrSky R9MM | | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9MM-R9MINI-using-STLink-v2) | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9MM-R9MINI-using-FTDI-adapter) | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9MM-R9MINI-with-TX) |
| FrSky R9slim PLUS | | :heavy_check_mark: | | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9slim-PLUS-(2-Antennas)-with-TX) |
| FrSky R9slim PLUS OTA | | :heavy_check_mark: | | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9slim-PLUS-(2-Antennas)-with-TX) |
| FrSky R9mx | | | | [:heavy_check_mark::link:](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9mx-with-TX) |

# Page is currently being reworked. Below is the old one.
***

## Supported TX Modules

### FrSky R9M (2018 & 2019 models | on any radio that supports OpenTX (ACCST, ACCESS, etc...))
<img src="https://cdn.discordapp.com/attachments/738450139693449258/771835957346566144/image0.jpg" width="40%">

* Uses the STM32F301, and the sx1276 with a power amp

* STLink v2 AND openTX flashing

* The firmware CAN be flashed back as the new firmware no longer overwrites the bootloader but just adds a second one

* Supports a number of power levels, up to a max of 1W

* Inverter Mod:
  * The R9M 2018 only supports 115200 baud between OpenTX and the module, [unless you do an "inverter mod", which is as simple as adding a pullup resistor.](https://github.com/AlessandroAU/ExpressLRS/wiki/Inverter-Mod-for-R9M-2018)

  * The R9M 2019 **does not** need the inverter mod to function at 400k baud

  * [Check if you have to do a Transmitter inverter mod e.g. QX7](https://github.com/AlessandroAU/ExpressLRS/wiki/Inverter-Mod-for-R9M-2018#transmitter-notes)

* Works out of the box, with minimal soldering required.

* Where to buy: local RC groups will be your best bet.

* 2019 Version is not "officially" tested but has been used by multiple people with good results.

### TTGO LoRa v1
<img src="https://www.thethingsnetwork.org/forum/uploads/default/original/3X/b/1/b1ce3ae5f8ae7f51a38bb6969a36fc3750f58ce8.jpeg" width="30%">

* Uses the ESP32, and a TTGO 915mhz module

* No extra hardware required for flashing firmware (except a USB cable)

* Limited to 10mW power output (sub-optimal, recommend buying the v2 instead)

* Supports 400000 baud between OpenTX and the module without mods

* Need to 3D print a JR module [enclosure](https://github.com/AlessandroAU/ExpressLRS/tree/master-dev/STL), mount a pin header, and add a voltage reg to build a complete module:

<img src="https://github.com/AlessandroAU/ExpressLRS/raw/master-dev/img/ttgo_lora_wiring_diagram.png" width="50%"> <img src="https://github.com/AlessandroAU/ExpressLRS/blob/master-dev/img/TTGO_BOARD_2.png?raw=true" width="50%">

* Where to buy: https://www.aliexpress.com/item/4000059700341.html

### TTGO LoRa v2
<img src="https://i.ebayimg.com/images/g/Vu4AAOSwBp9aVGUR/s-l1600.jpg" width="30%">

* Uses the ESP32, and a TTGO 915mhz module

* No extra hardware required for flashing firmware (except a USB cable)

* Limited to 50mW power output

* Supports 400000 baud between OpenTX and the module without mods

* Need to 3D print a JR module enclosure, mount a pin header, and add a voltage reg to build a complete module:

<img src="https://github.com/AlessandroAU/ExpressLRS/raw/master-dev/img/ttgo_lora_wiring_diagram.png" width="50%">

* Where to buy: https://www.ebay.ca/itm/TTGO-LORA32-V2-0-868-915Mhz-ESP32-LoRa-OLED-0-96-Inch-SD-Card-Blue-Display/152833890220?ssPageName=STRK%3AMEBIDX%3AIT&var=452561357921&_trksid=p2057872.m2749.l2649

## Supported RX Modules

## FrSky R9 Mini, or R9MM
<img src="https://oscarliang.com/ctt/uploads/2018/10/r9mm-mini-rx-receiver-difference-closeup-silkscreen.jpg" width="40%">

* Uses the STM32F301, and the SX1276

* STLink v2 / OpenTX passthrough flashing
all: Firmware can be flashed back to FrSky after flashing ExpressLRS << *IF* OpenTX passthrough is used

* Firmware can be flashed back to FrSky after flashing ExpressLRS

* Smallest ExpressLRS compatible RX

* Works out of the box, with minimal soldering required, however, the pads for flashing can be difficult to solder to.

Example wiring to FC uses ch3 and ch4 on the r9mm to connect to FC's RX and TX:

<img src="https://cdn.discordapp.com/attachments/738450139693449258/776902235098447972/image0.png" width="50%">

[FLASHING GUIDE](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9MM-R9MINI-with-TX) **It is very important that RX goes to TX and TX goes to RX**

## FrSky R9mx
<img src="https://i3.wp.com/ae01.alicdn.com/kf/Hbcd4a4bf07cd45ac8f5162a4038cd2d0h/New-FrSky-R9-MX-Access-Protocol-Supports-OTA-Functions-Receiver-upgrade-R9MM-R9MINI-for-FPV-Racing.jpg_640x640.jpg" width="40%">

* Uses the STM32L433, and the SX1276

* STLink v2 / OpenTX passthrough flashing

* Firmware can be flashed back to FrSky after flashing ExpressLRS

* Features IPEX 1 (meaning compatible with TBS immortal T antennas)

RX and TX pads are shown in this image

<img src="https://cdn.discordapp.com/attachments/738450139693449258/776903210455138334/image0.jpg" width="50%">

[FLASHING GUIDE](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9mx-with-TX) **It is very important that RX goes to TX and TX goes to RX **

## FrSky R9slim PLUS 2 Antennas
(R9Slim v1 with one Antenna was not tested yet, if you have one and willing to test/confirm it works: please let us know on Discord)

<img src="https://cdn.discordapp.com/attachments/738450139693449258/776551470832287754/image0.jpg" width="50%">

* Uses the STM32f103, and the SX1279 (or SX1276)

* OpenTX passthrough flashing (using s-port)

* Firmware can be flashed back as we don’t overwrite the bootloader

* Currently one antenna is supported at a time (no diversity) working on improving

Here are the diagrams necessary

<img src="https://cdn.discordapp.com/attachments/738450139693449258/776552921663275058/image0.jpg" width="50%">

<img src="https://cdn.discordapp.com/attachments/738450139693449258/776552910804484106/image0.jpg" width="50%">

[FLASHING GUIDE](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9slim-PLUS-(2-Antennas)-with-TX) **It is very important that RX goes to TX and TX goes to RX**



