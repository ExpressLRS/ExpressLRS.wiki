# Building an ESP Based RX

- [Custom ESP 2.4 GHz RX](https://github.com/AlessandroAU/ExpressLRS/wiki/Building-an-Esp-Rx#Custom-ESP-2.4-GHz-RX)
- [Custom ESP 900 MHz RX](https://github.com/AlessandroAU/ExpressLRS/wiki/Building-an-Esp-Rx#Custom-ESP-900-MHz-RX)
- [Flashing ESP Based RX](https://github.com/AlessandroAU/ExpressLRS/wiki/Building-an-Esp-Rx#Building-RX)

## Custom ESP 2.4 GHz RX

<img src="https://raw.githubusercontent.com/AlessandroAU/ExpressLRS/master-dev/PCB/20x20_RX_SX1280/img/1280_top.png" width="20%" alt="2.4 GHz 20x20">

[20x20 footprint and uses 0805 size SMD components. SMD components have been positioned on the PCB in a soldering iron friendly way.](https://github.com/AlessandroAU/ExpressLRS/tree/master-dev/PCB/20x20_RX_SX1280)

<img src="https://raw.githubusercontent.com/AlessandroAU/ExpressLRS/master-dev/PCB/Nano_RX_SX1280_SMD/img/front.jpg" width="20%" alt="2.4 GHz Nano">

[The ExLRS Nano Rx is 18mm*11mm and uses the same pinout as the CRSF Nano. This allows for direct mounting to compatible flight controllers.  This PCB uses 0402 SMD components and will require a hot air rework station, plus a microscope to make life easier.](https://github.com/AlessandroAU/ExpressLRS/tree/master-dev/PCB/Nano_RX_SX1280_SMD)

# Custom ESP 900 MHz RX

<img src="https://raw.githubusercontent.com/AlessandroAU/ExpressLRS/master-dev/PCB/Mini_Rx_v0.1/img/front.jpg" width="20%" alt="Mini_Rx_v0.1">
<img src="https://github.com/AlessandroAU/ExpressLRS/raw/master-dev/PCB/20x20_RX_0805_SMD/img/populated_side_1.jpg" width="20%" alt="20x20_RX_0805_SMD">

* Uses the ESP-01F for WiFi, and an RFM95 (915/868MHz)

<img src="https://images-na.ssl-images-amazon.com/images/I/51BwxcbSjoL._AC_SL1440_.jpg" width = "20%" alt="Esp 01f">
<img src="https://static-cdn.seeedstudio.site/media/catalog/product/cache/b2267b506d4e4594666ef83a79896a9a/h/t/httpsstatics3.seeedstudio.comseeedimg2017-03fvzteeeobuehxfhafjcdu4zd.jpg" width = "20%" alt="RF">

* Requires ordering PCBs from Gerber files, a reg IC, a few passives, ESP-01F, and an RFM95

* Multiple RX PCB designs available for specific needs [available](https://github.com/AlessandroAU/ExpressLRS/tree/master-dev/PCB)

  * [20x20 RX](https://github.com/AlessandroAU/ExpressLRS/tree/master-dev/PCB/20x20_RX): Convenient for 20x20 stacks. Discrete SMD antenna for Wifi and main directly soldered to PCB.

  * [20x20 RX 0805](https://github.com/AlessandroAU/ExpressLRS/tree/master-dev/PCB/20x20_RX_0805_SMD): Convenient for 20x20 stacks and is easier to build due to bigger SMDs. PCB antenna for Wifi and u.fl connector for main.

  * [Mini RX](https://github.com/AlessandroAU/ExpressLRS/tree/master-dev/PCB/Mini_Rx_v0.1): has the smallest form factor, lightest weight and lowest cost per PCB

* If you need help soldering, check out [this video](https://www.youtube.com/watch?v=fqHleZjTaH8)

## Building RX

  * Before assembly, you should flash the ESP using an FTDI. The following covers the process for that, and the steps for building are in each individual readme for your RX of choice.

  * We assume that you are using an ESP-01F for these instructions. If you are using an ESP-12F, it is recommended to follow the tutorial [here](https://github.com/AlessandroAU/ExpressLRS/wiki/ESP-Backpack-Addon#board-esp12f), but using the appropriate RX target.

  * Connect the serial adapter to 3.3V, GND, TX, and RX
    * 🔥 3.3V NOT 5V
  * Additionally, connect TO0 to GND to activate the bootloader and enable flashing
  * Quite some serial adapters have TX and RX swapped, mislabeled, or both 😸. Please double-check!

  * Then, select the appropriate RX target, make sure your user defines are correct, and press upload in platformio.