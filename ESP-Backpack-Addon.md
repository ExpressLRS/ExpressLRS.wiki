# ESP Backpack

Addon for R9M modules to allow

* Logging to Browser and via Websocket
* Flashing ESP Backpack (self)
* Flashing R9M TX
* Possibly more.. wireless trainer mode? Please contribute 🥇 

This is a convenience feature for development purposes and "power users" - soldering can be tricky - please be careful.

## Parts

- USB to Serial Dongle (aka FTDI Stick)
- R9M (flashed with ExpressLRS)
- any ESP 8266/8285 based chip with a wifi antenna should work
  - ESP01F for quick install (internal resistors ease initial flashing)
  - ESP12F for internal wifi antenna (but more complex circuit required for initial flashing)
- thin silicone wire, or coated copper solids

## Flashing

The platformio sub-project is in [`src/ESPbackpack`](https://github.com/AlessandroAU/ExpressLRS/tree/master-dev/src/ESPbackpack), please change into it first.

Connect the serial adapter to `3.3V`, `GND`, `TX` and `RX`.
Additionally, connect `TO0` to `GND` to activate the bootloader and enable flashing.

```shell
pio run -e ESP_BACKPACK_ESP8266 -t upload
```

or optionally specify the serial adapter to be used

```shell
pio run -e ESP_BACKPACK_ESP8266 -t upload --upload-port /dev/cu.SLAB_USBtoUART
```

Please replace the target symbol if using 8285 boards.

## Connecting to R9M Module

You have to solder wires connecting `UART1`, `nreset`, and `boot0` pins. 

![solder map](https://cdn.discordapp.com/attachments/733424557636976692/736369710240890940/unknown.png)
![alessandros version](https://media.discordapp.net/attachments/596350022191415320/735303077036294184/IMG_20200620_0408312.jpg)

## Connect via WiFi

**WORK IN PROGRESS**

![web frontend](https://cdn.discordapp.com/attachments/733424557636976692/736343201153024091/unknown.png)