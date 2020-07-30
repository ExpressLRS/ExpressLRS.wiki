# Hardware

ExpressLRS can be flashed to a range of different targets for both the transmitter module (TX) and the receiver (RX). This page describes the hardware options, and their differences. See [Flashing ExpressLRS](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-ExpressLRS) for info on how to get ExpressLRS onto these targets.

# Supported TX Modules

## FrSky R9M (2018 & 2019 model)
<img src="https://www.frsky-rc.com/wp-content/uploads/2017/07/R9M1-F.jpg" width="30%">

* Uses the STM32F301, and the sx1276 with a power amp
* STLink v2 required for flashing firmware
* Firmware cannot be flashed back to FrSky after flashing ExpressLRS (one way trip)
* Supports a number of power levels, up to a max of 2W
* Only supports 115200 baud between opentx and the module, [unless you do an "inverter mod", which is as simple as adding a pullup resistor.](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-ExpressLRS#inverter-mod-to-enable-400k-baud)
  * The X9D only does 400k and does not allow lowering the buad rate to 115200. **The inverter mod is mandatory**.
  * The QX7 can be switched between 400k and 115200 buad rates in the OpenTX hardware menu.  Express will work fine on 115200, but if you use 400k the inverter mod is required on the r9m AND on the [QX7](https://blog.seidel-philipp.de/fixed-inverter-mod-for-tbs-crossfire-and-frsky-qx7/).
* Works out of the box, with minimal soldering required.
* Where to buy: local RC groups will be your best bet.
* 2019 Version is not "officially" tested but has been used by multiple people with good results.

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

## Custom made ESP32 PCB + RFM95 or E19
<img src="https://github.com/AlessandroAU/ExpressLRS/raw/master-dev/img/IMG_20181025_210516.jpg" width="30%">

* Uses the ESP32, and a RFM95 module (for 50mW) or an E19 module (for ~250mW)
* Requires ordering PCBs from gerbers, a voltage reg, a few passives, some connectors, an ESP32, and an RFM95
* RFM95 limited to 50mW power output, E19 limited to ~250mW
* Supports 400000 baud between opentx and the module without mods
* Needs to be hand built from scratch:

<img src="https://github.com/AlessandroAU/ExpressLRS/raw/master-dev/img/module_inhousing.jpg" width="50%">

# Supported RX Modules

## FrSky R9 Mini, or R9MM
<img src="https://oscarliang.com/ctt/uploads/2018/10/r9mm-mini-rx-receiver-difference-closeup-silkscreen.jpg" width="80%">

* Uses the STM32F301, and the sx1276
* STLink v2 required for flashing firmware
* Firmware cannot be flashed back to FrSky after flashing ExpressLRS (one way trip)
* Smallest ExpressLRS compatible RX
* Works out of the box, with minimal soldering required, however the pads for flashing can be difficult to solder to.
* Where to buy: local RC groups will be your best bet.

Example wiring to FC, uses ch3 and ch4 on the r9mm to connect to FC's rx and tx:
![](https://cdn.discordapp.com/attachments/596350022191415320/716345659871068160/received_2602162796671070.png)

## Custom made ESP8266 RX
<img src="https://raw.githubusercontent.com/AlessandroAU/ExpressLRS/master-dev/PCB/Mini_Rx_v0.1/img/front.jpg" width="50%" alt="Mini_Rx_v0.1">
<img src="https://github.com/AlessandroAU/ExpressLRS/raw/master-dev/PCB/20x20_RX_0805_SMD/img/populated_side_1.jpg" width="30%" alt="20x20_RX_0805_SMD">

* Uses the ESP-01F for WiFi, and a RFM95 (915/868MHz) or SX1280 (2.4GHz) modules.
* Requires ordering PCBs from gerbers, a reg IC, a few passives, ESP-01F, and an RFM95
* Needs to be hand built from scratch
* Multiple RX PCB designs [available](https://github.com/AlessandroAU/ExpressLRS/tree/master-dev/PCB)
  * [20x20_RX](https://github.com/AlessandroAU/ExpressLRS/tree/master-dev/PCB/20x20_RX): Convenient for 20x20 stacks. Discrete SMD antenna for Wifi and main directly soldered to PCB.
  * [20x20_RX_0805_SMD](https://github.com/AlessandroAU/ExpressLRS/tree/master-dev/PCB/20x20_RX_0805_SMD): Convenient for 20x20 stacks and is easier to build due to bigger SMDs. PCB antenna for Wifi and u.fl connector for main.
  * [20x20_RX_SX1280](https://github.com/AlessandroAU/ExpressLRS/tree/master-dev/PCB/20x20_RX_SX1280): For 2.4ghz system. 20x20 mount and SX1280 transceiver module.
  * [Mini_Rx_v0.1](https://github.com/AlessandroAU/ExpressLRS/tree/master-dev/PCB/Mini_Rx_v0.1): has the smallest form factor, lightest weight and lowest cost per pcb (more [info and pics](https://github.com/AlessandroAU/ExpressLRS))
