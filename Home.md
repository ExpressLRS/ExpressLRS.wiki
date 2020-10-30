![Comic Sans](https://cdn.discordapp.com/attachments/596350022191415320/738226291458965524/alessandro.png)

🚯 This wiki is currently a **work in progress**!

# Welcome to the `ExpressLRS` wiki!

### :hatching_chick:`TLDR?` [Get started quickly!](https://github.com/AlessandroAU/ExpressLRS/wiki/Toolchain-Setup)

# [FAQ](https://github.com/AlessandroAU/ExpressLRS/wiki/FAQ)

## Tech Facts

`ExpressLRS` is an **open-source** remote control link!

* Based on `SX127x`/`SX1280` hardware combined with an `ESP8285`, `ESP32` or `STM32` for receiver (RX) and transmitter (TX) respectively.
* Multi-Band Support for **868/915 MHz and 2.4 GHz** - possibly more in the future.
* Can be flashed onto **existing hardware** (`Frsky R9M`) or **custom PCBs** can be made.
* Runs at up to 250hz (or down to 50hz) updates per second (transmission rate) depending on your preference of **range or low latency**:
  * At 868/915 MHz a packet rate of **up to 200 Hz** is supported. Stick latency can be low as 6.5ms as seen on firmware with `crsfshot` (aka `OpenTX 2.4` mixer scheduling) support. 🧠 
  * At **2.4 GHz** up to 250 Hz is supported (with plans to extend this to 500 Hz once `OpenTX` has the support added). 🚤 
  * Due to the optimized packet structure **only basic telemetry** that gives up/downlink information is currently supported. ⚠️

## Build Status

We do [continuous integration](https://github.com/AlessandroAU/ExpressLRS/actions) and according quality assurance as far as possible.

![Build Status](https://github.com/AlessandroAU/ExpressLRS/workflows/Build%20ExpressLRS/badge.svg)

## Community 

You are welcome to 

 * Join the development community on [Discord](https://discord.gg/dS6ReFY) :family_man_girl_boy:
 * Post on the [**rcgroups** forum](https://www.rcgroups.com/forums/showthread.php?3437865-ExpressLRS-DIY-LoRa-based-race-optimized-RC-link-system) 📰 **(relatively inactive, the discord is much better)**

## Compatible "Off-The-Shelf" Hardware

ℹ️ Development is ongoing but we are ready to support:

| Brand | Type | Name      | Notes |
| ----- | ---- | --------- | ----- |
| FrSky | TX   | R9M       | 2018 and 2019 versions, up to 2W (serious cooling needed, not recommended as its easy to fry the module at this high power output) ⚠️ |
| FrSky | TX   | R9M Lite  | output power in accordance to chip specification 50mW |
| TTGO  | TX   | LoRa v1   | __not__ recommended due to lower than specification power output ~10mW |
| TTGO  | TX   | LoRa v2   | power output 50mW |
| FrSky | RX   | R9mm      |       |
| FrSky | RX   | R9mini    |       |
| FrSky | RX   | R9mx      |       |

:information_desk_person: Please check our wiki page on [hardware support](https://github.com/AlessandroAU/ExpressLRS/wiki/Supported-Off-The-Shelf-Hardware)!

## Work-In-Progress Hardware

:warning: Support is preliminary - **not** ready for flight:

| Brand | Type | Name                   |
| ----- | ---- | ---------------------- |
| FrSky | TX   | R9M Lite __Pro__       |

🐰 Please [join the discord](https://github.com/AlessandroAU/ExpressLRS/wiki#community) to extend hardware support.

## Software Installation/Quick Start

1. [Toolchain Setup](https://github.com/AlessandroAU/ExpressLRS/wiki/Toolchain-Setup) :robot:
2. [Installing a Git Client and Cloning](https://github.com/AlessandroAU/ExpressLRS/wiki/Installing-a-Git-Client) :fork_and_knife:
3. [Flashing ExpressLRS](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-ExpressLRS) 🧑‍✈️ 
4. [Transmitter and Flight Controller Setup](https://github.com/AlessandroAU/ExpressLRS/wiki/OpenTX-and-Betaflight-Setup) :seat:
5. [Binding](https://github.com/AlessandroAU/ExpressLRS/wiki/Binding) [🛫](https://github.com/AlessandroAU/ExpressLRS/wiki/_Binding-Phrases)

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

## Legal

👮 The use and operation of this type of device may require a license and some countries may forbid its use. It is entirely up to the end-user to ensure compliance with local regulations. This is experimental software/hardware and there is no guarantee of stability or reliability. The software is not licensed and should be used with user discretion.