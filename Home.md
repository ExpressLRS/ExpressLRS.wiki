![Comic Sans](https://github.com/AlessandroAU/ExpressLRS/blob/a52464c7095d6dde1e0224589ebb9bfebf745def/img/wiki.png)

# Welcome to the `ExpressLRS` wiki!

### :hatching_chick: [Get started quickly!](https://github.com/ExpressLRS/ExpressLRS/wiki/Configurator-Setup)

# [FAQ](https://expresslrs.org/faq)

# [Website](https://expresslrs.org)

## Tech Facts

`ExpressLRS` is an **open-source** remote control link!

* Based on `SX127x`/`SX1280` hardware combined with an `ESP8285`, `ESP32` or `STM32` for the receiver (RX) and transmitter (TX) respectively.
* Multi-Band Support for **868/915 MHz and 2.4 GHz** - possibly more in the future.
* Can be flashed onto **existing hardware** (`Frsky R9M`) or **custom PCBs** can be made.
* Runs at up to 250hz (or down to 50hz) updates per second (transmission rate) depending on your preference of **range or low latency**:
  * At 868/915 MHz a packet rate of **up to 200 Hz** is supported. Stick latency can be low as 6.5ms as seen on firmware with `crsfshot` (aka `OpenTX 2.3.12` mixer scheduler) support. 🧠 
  * At **2.4 GHz** up to 500 Hz is supported (`OpenTX 2.3.12` or above). 
* Full telemetry/MSP support is available as optional feature

## Build Status

We do [continuous integration](https://github.com/AlessandroAU/ExpressLRS/actions) and according quality assurance as far as possible.

![Build Status](https://github.com/AlessandroAU/ExpressLRS/workflows/Build%20ExpressLRS/badge.svg)
![Release](https://img.shields.io/github/v/release/AlessandroAu/ExpressLRS?include_prereleases)
![License](https://img.shields.io/github/license/AlessandroAU/ExpressLRS)
![Stars](https://img.shields.io/github/stars/AlessandroAU/ExpressLRS)

## Community 

You are welcome to 

 * Join the development community on [Discord](https://discord.gg/dS6ReFY) :family_man_girl_boy:
 * Post on the [**rcgroups** forum](https://www.rcgroups.com/forums/showthread.php?3437865-ExpressLRS-DIY-LoRa-based-race-optimized-RC-link-system) 📰 **(relatively inactive, the discord is much better)**

## Supported Hardware

Development is ongoing but the following hardware is currently compatible

### 900 MHz Hardware:

- **TX**
    - [FrSky R9M (2018)](https://www.frsky-rc.com/product/r9m/) (Full Support, requires resistor mod)
    - [FrSky R9M (2019)](https://www.frsky-rc.com/product/r9m-2019/) (Full Support, no mod required)
    - [FrSky R9M Lite](https://www.frsky-rc.com/product/r9m-lite/) (Full Support, power limited)
    - [TTGO LoRa V1/V2](http://www.lilygo.cn/products.aspx?TypeId=50003&fid=t3:50003:3) (Full Support, V2 recommended w/50 mW power limit)
    - [Namimno Voyager 900 TX](http://www.namimno.com/product.html) (Full Support off the shelf)
    - [HappyModel ES915TX](http://www.happymodel.cn/index.php/2021/02/19/expresslrs-module-es915tx-long-range-915mhz-transmitter-and-es915rx-receiver/) (Full Support off the shelf)
    - DIY Module (Full Support, 50mW limit, limited documentation)
- **RX**
    - [FrSky R9mm](https://www.frsky-rc.com/product/r9-mm-ota/) (Full Support, OTA version can be used)
    - [FrSky R9 Mini](https://www.frsky-rc.com/product/r9-mini-ota/) (Full Support, OTA version can be used)
    - [FrSky R9mx](https://www.frsky-rc.com/product/r9-mx/) (Full Support)
    - [FrSky R9 Slim+](https://www.frsky-rc.com/product/r9-slim-ota/) (Full Support, OTA version can be used, supports diversity RX)
    - [Jumper R900 mini](https://www.jumper-b2b.com/jumper-r900-mini-receiver-900mhz-long-range-rx-p0083.html) (Full Support, only flashable via STLink, Bad Stock antenna)
    - [DIY mini RX](https://github.com/ExpressLRS/ExpressLRS-Hardware/tree/master/PCB/900MHz/RX_Mini_v1.1) (Full Support, supports Wi-Fi Updates)
    - [DIY 20x20 RX](https://github.com/ExpressLRS/ExpressLRS-Hardware/tree/master/PCB/900MHz/RX_20x20_0805_SMD) (Full Support, supports Wi-Fi Updates)
     - [HappyModel ES915RX](http://www.happymodel.cn/index.php/2021/02/19/expresslrs-module-es915tx-long-range-915mhz-transmitter-and-es915rx-receiver/) (Full Support off the shelf)
    - [Namimno Voyager 900 RX](http://www.namimno.com/product.html) (Full Support off the shelf)

### 2.4 GHz Hardware:

- **TX**
    - [DIY JR Bay](https://github.com/ExpressLRS/ExpressLRS-Hardware/tree/master/PCB/2400MHz/TX_SX1280) (Full Support, 27dBm, supports Wi-Fi Updates)
    - [DIY Slim TX](https://github.com/ExpressLRS/ExpressLRS-Hardware/tree/master/PCB/2400MHz/TX_SX1280_Slim) (Full Support, 27dBm, supports Wi-Fi Updates, fits Slim Bay)
    - [DIY Slimmer TX](https://github.com/ExpressLRS/ExpressLRS-Hardware/tree/master/PCB/2400MHz/TX_SX1280_Slimmer) (Full Support, 27dBm, supports Wi-Fi Updates, fits Slim Bay)
    - [GHOST TX](https://www.immersionrc.com/fpv-products/ghost/) (Beta Support, 250 mW output power)
    - [SIYI FM30 TX](https://github.com/ExpressLRS/ExpressLRS/wiki/SIYI-FM30-TX-and-FR-Mini-RX-Hardare) (Full Support, 100 mW output power, Only STLink Flashing, update by USB)
- **RX**
    - [GHOST Atto](https://www.immersionrc.com/fpv-products/ghost/) (Full Support, Only STLink Flashing)
    - [GHOST Zepto](https://www.immersionrc.com/fpv-products/ghost/) (Full Support, Only STLink Flashing)
    - [DIY 20x20 RX](https://github.com/ExpressLRS/ExpressLRS-Hardware/tree/master/PCB/2400MHz/RX_20x20) (Full Support, easy to build. Wi-Fi Updating)
    - [DIY Nano RX](https://github.com/ExpressLRS/ExpressLRS-Hardware/tree/master/PCB/2400MHz/RX_Nano) (Full Support, CRSF Nano Footprint, Wi-Fi Updating)
    - [DIY Nano CCG RX](https://github.com/ExpressLRS/ExpressLRS-Hardware/tree/master/PCB/2400MHz/RX_CCG_Nano) (Full Support, CRSF Nano Pinout, STM32 Based)
    - [DIY Nano Ceramic RX](https://github.com/ExpressLRS/ExpressLRS-Hardware/tree/master/PCB/2400MHz/RX_Nano_Ceramic) (Full Support, CRSF Nano Footprint, Wi-Fi Updating, Built in antenna)
    - [SIYI FRmini RX](https://github.com/ExpressLRS/ExpressLRS/wiki/SIYI-FM30-TX-and-FR-Mini-RX-Hardare) (Full Support, Only STLink Flashing, update by Passtrough)

🐰 Please [join the discord](https://github.com/AlessandroAU/ExpressLRS/wiki#community) to extend hardware support.

## Contributing

We would love [**you** to help](https://github.com/AlessandroAU/ExpressLRS/wiki#community) - please join the development fun. Thank you! :purple_heart:

## Support

Like our work? Feel free to donate to help support the project. 

[![Donate](https://img.shields.io/badge/Donate-PayPal-253B80.svg)](https://www.paypal.com/donate?hosted_button_id=FLHGG9DAFYQZU)


## Legal

👮 The use and operation of this type of device may require a license and some countries may forbid its use.
It is entirely up to the end-user to __ensure compliance with local regulations__.
This is experimental software and hardware without any guarantee of stability or reliability.
The software is not licensed and should be used with user discretion.