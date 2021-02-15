![Comic Sans](https://github.com/AlessandroAU/ExpressLRS/blob/a52464c7095d6dde1e0224589ebb9bfebf745def/img/wiki.png)

🚯 This wiki is currently a **work in progress**!

### AS OF January 6th 2021, ELRS has a prerelease version - [RC2](https://github.com/AlessandroAU/ExpressLRS/releases/tag/0.1.3-RC2). THIS IS THE RECOMMENDED VERSION

# Welcome to the `ExpressLRS` wiki!

### :hatching_chick:`TLDR?` [Get started quickly!](https://github.com/AlessandroAU/ExpressLRS/wiki/Toolchain-and-Git-Setup)

# [FAQ](https://github.com/AlessandroAU/ExpressLRS/wiki/FAQ)

## Tech Facts

`ExpressLRS` is an **open-source** remote control link!

* Based on `SX127x`/`SX1280` hardware combined with an `ESP8285`, `ESP32` or `STM32` for the receiver (RX) and transmitter (TX) respectively.
* Multi-Band Support for **868/915 MHz and 2.4 GHz** - possibly more in the future.
* Can be flashed onto **existing hardware** (`Frsky R9M`) or **custom PCBs** can be made.
* Runs at up to 250hz (or down to 50hz) updates per second (transmission rate) depending on your preference of **range or low latency**:
  * At 868/915 MHz a packet rate of **up to 200 Hz** is supported. Stick latency can be low as 6.5ms as seen on firmware with `crsfshot` (aka `OpenTX 2.4` mixer scheduling) support. 🧠 
  * At **2.4 GHz** up to 500 Hz is supported (only on 2.3.10). 🚤 
  * Due to the optimized packet structure **only basic telemetry** that gives up/downlink information is currently supported. Basic telemetry currently includes: RQLY, TQLY, RSSI x2, SNR x2, and VBAT⚠️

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

**Frsky Hardware**
| **RX/TX** | **Hardware**    | **Status**          | **Notes**                                    |
| --------- | --------------- | ------------------- | -------------------------------------------- |
| TX        | 2018 R9M        | Fully Supported     | Requires resistor mod for lowest latency     |
| TX        | 2019 R9M        | Fully Supported     | Resistor mod not required                    |
| TX        | R9M Lite        | Fully Supported     | Limited to 50mW                              |
| TX        | R9M Lite Pro    | In Development      |                                              |
| RX        | R9MM            | Fully Supported     |                                              |
| RX        | R9MX            | Fully Supported     |                                              |
| RX        | R9mini          | Fully Supported     |                                              |
| RX        | R9slimplus      | Fully Supported     |                                              |
| RX        | R9slimplusOTA   | Fully Supported     |                                              |

**Jumper Hardware**
| **RX/TX** | **Hardware**    | **Status**          | **Notes**                                                         |
| --------- | --------------- | ------------------- | ----------------------------------------------------------------- |
| RX        | R900 mini       | Fully Supported     | Can only be flashed via stlink,  BAD included antenna             |

**ImmersionRC Ghost Hardware**
| **RX/TX** | **Hardware**    | **Status**          | **Notes**                                    |
| --------- | --------------- | ------------------- | -------------------------------------------- |
| RX        | Ghost Atto      | Fully Supported     | Can only be flashed via stlink               |
| RX        | Ghost Zepto     | Fully Supported     | Can only be flashed via stlink               |

**DIY 2.4GHz Hardware**
| **RX/TX** | **Hardware**                       | **Status**          | **Notes**                                    |
| --------- | ---------------                    | ------------------- | -------------------------------------------- |
| TX        | ESP32 Module (E28 SX1280)          | Fully Supported     | Flashable via USB, 250mW max                 |
| TX        | ESP32 Module (F27 SX1280)          | In Testing          | Flashable via USB, 250mW max                 |
| TX        | ESP32 Module (Bare SX1280)         | Fully Supported     | Flashable via USB, 20mW max                  |
| RX        | 20x20mm RX                         | Fully Supported     | Supports WIFI Updating                       |
| RX        | Nano RX                            | Fully Supported     | Supports WIFI Updating                       |
| RX        | CCG Nano RX                        | Fully Supported     | No WIFI, STM32 Based                         |

**DIY 900MHz Hardware**
| **RX/TX** | **Hardware**                           | **Status**          | **Notes**                                    |
| --------- | ---------------                        | ------------------- | -------------------------------------------- |
| TX        | DIY Module (RFM95 Module)              | Fully Supported     | Flashable via USB, 50mW max                  |
| TX        | DIY Module (E19 Module)                | Fully Supported     | No longer recommended                        |
| TX        | TTGO V1 Dev Board                      | Fully Supported     | No longer recommended                        |
| TX        | TTGO V2 Dev Board                      | Fully Supported     | Supports WIFI Updating, 50mW max             |
| RX        | DIY mini RX                            | Fully Supported     | Supports WIFI Updating                       |
| RX        | DIY 20x20 RX                           | Fully Supported     | Supports WIFI Updating                       |

🐰 Please [join the discord](https://github.com/AlessandroAU/ExpressLRS/wiki#community) to extend hardware support.

## Software Installation/Quick Start

1. [Toolchain Setup](https://github.com/AlessandroAU/ExpressLRS/wiki/Toolchain-and-Git-Setup) :robot:
2. [Flashing ExpressLRS](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-ExpressLRS) 🧑‍✈️ 
3. [Transmitter and Flight Controller Setup](https://github.com/AlessandroAU/ExpressLRS/wiki/OpenTX-and-Betaflight-Setup) :seat:
4. [Binding](https://github.com/AlessandroAU/ExpressLRS/wiki/Binding) [🛫](https://github.com/AlessandroAU/ExpressLRS/wiki/_Binding-Phrases)

## Custom Hardware 

### Transmitters

- [TTGO LoRa Version 1 and 2](https://github.com/AlessandroAU/ExpressLRS/wiki/Supported-Off-The-Shelf-Hardware#ttgo-lora-v1) 📶 
- [DIY TX](Building-an-Esp-based-Tx) :artificial_satellite: 

### Recievers

- [DIY RX](Building-an-Esp-Rx) :satellite:

### Advanced

- [Adding an ESP Backpack](https://github.com/AlessandroAU/ExpressLRS/wiki/ESP-Backpack-Addon) :tent:

## Videos

We have some [📼 to share](https://github.com/AlessandroAU/ExpressLRS/wiki/ExpressLRS-Videos) showing various milestones achievements and range testing - [please have a look](https://github.com/AlessandroAU/ExpressLRS/wiki/ExpressLRS-Videos)! :eye:

## Contributing

We would love [**you** to help](https://github.com/AlessandroAU/ExpressLRS/wiki#community) - please join the development fun. Thank you! :purple_heart:

## Support

Like our work? Feel free to donate to help support the project. 

[![Donate](https://img.shields.io/badge/Donate-PayPal-green.svg)](https://www.paypal.com/donate?hosted_button_id=FLHGG9DAFYQZU)


## Legal

👮 The use and operation of this type of device may require a license and some countries may forbid its use.
It is entirely up to the end-user to __ensure compliance with local regulations__.
This is experimental software and hardware without any guarantee of stability or reliability.
The software is not licensed and should be used with user discretion.