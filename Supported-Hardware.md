# Hardware

ExpressLRS can be flashed to a range of different targets for both the transmitter module (TX) and the receiver (RX). This page describes the hardware options, and their differences. See Flashing ExpressLRS for info on how to get ExpressLRS onto these targets.

# Supported TX Modules

## FrSky R9M (2018 model)
<img src="https://www.frsky-rc.com/wp-content/uploads/2017/07/R9M1-F.jpg" width="30%">

* Uses the STM32F301, and the sx1276 with a power amp
* STLink v2 required for flashing firmware
* Firmware cannot be flashed back to FrSky after flashing ExpressLRS (one way trip)
* Supports a number of power levels, up to a max of 2W
* Only supports 115200 baud between opentx and the module, unless you do an "inverter mode", which is as simple as adding a pullup resistor
* Works out of the box, with minimal soldering required.
* Where to buy: local RC groups will be your best bet.

## TTGO LoRa v1
<img src="https://www.thethingsnetwork.org/forum/uploads/default/original/3X/b/1/b1ce3ae5f8ae7f51a38bb6969a36fc3750f58ce8.jpeg" width="30%">

* Uses the ESP32, and a TTGO 915mhz module
* No extra hardware required for flashing firmware (except a USB cable)
* Limited to 10mW power output (sub-optimal, recommend buying the v2 instead)
* Supports 400000 baud between opentx and the module without mods
* Need to 3D print a JR module [enclosure](https://github.com/AlessandroAU/ExpressLRS/tree/master-dev/STL), mount a pin header, and add a voltage reg to build a complete module:

<img src="https://github.com/AlessandroAU/ExpressLRS/raw/master-dev/img/ttgo_lora_wiring_diagram.png" width="50%"> <img src="https://github.com/AlessandroAU/ExpressLRS/blob/master-dev/img/TTGO_BOARD_2.png?raw=true" width="50%">

* Where to buy: https://www.aliexpress.com/item/4000059700341.html

## TTGO LoRa v2
<img src="https://i.ebayimg.com/images/g/Vu4AAOSwBp9aVGUR/s-l1600.jpg" width="30%">

* Uses the ESP32, and a TTGO 915mhz module
* No extra hardware required for flashing firmware (except a USB cable)
* Limited to 50mW power output
* Supports 400000 baud between opentx and the module without mods
* Need to 3D print a JR module enclosure, mount a pin header, and add a voltage reg to build a complete module:

<img src="https://github.com/AlessandroAU/ExpressLRS/raw/master-dev/img/ttgo_lora_wiring_diagram.png" width="50%">

* Where to buy: https://www.ebay.ca/itm/TTGO-LORA32-V2-0-868-915Mhz-ESP32-LoRa-OLED-0-96-Inch-SD-Card-Blue-Display/152833890220?ssPageName=STRK%3AMEBIDX%3AIT&var=452561357921&_trksid=p2057872.m2749.l2649