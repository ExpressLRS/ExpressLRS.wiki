![Other-Banner](https://raw.githubusercontent.com/ExpressLRS/ExpressLRS-hardware/master/img/other.png)
Flashing R9M 2018 TX module bootloader can be done this same way using A10 A9 pins except `r9mbootloader.bin` should be used instead of `Bootloader.hex`.

First setup VScode as per the wiki, download [stm32flash](https://sourceforge.net/p/stm32flash/wiki/Home/) and copy `Bootloader.hex` into the same folder.

1 Connect your receiver to the FTDI adapter 5v, Gnd, A9 TX->RX, A10 RX->TX as shown below

![](https://github.com/l2smith2/ExpressLRS/blob/master-dev/img/r9%20ftdi/r9mm.jpeg?raw=true)

2 Connect FTDI to PC and check device manager com port, RX should be flashing red if not check connections.

3 Disconnect RX power first then apply 3.3v (usually also available from the FTDI adapter) to boot0 briefly while powering on again (no lights RX is in DFU mode)

![](https://github.com/l2smith2/ExpressLRS/blob/master-dev/img/r9%20ftdi/boot0%20pin.jpg?raw=true)

4 open stm32flash in cmd

5 running `stm32flash COM5` (case sensitive, your com port may be different) confirms ftdi working. If it says `failed to init device` your TX,RX might be swapped.

![](https://github.com/l2smith2/ExpressLRS/blob/master-dev/img/r9%20ftdi/2nd.JPG?raw=true)

6 run `stm32flash -u COM5` to disable write protect

![](https://github.com/l2smith2/ExpressLRS/blob/master-dev/img/r9%20ftdi/3rd.JPG?raw=true)

7 run `stm32flash -k COM5` to disable read protect

![](https://github.com/l2smith2/ExpressLRS/blob/master-dev/img/r9%20ftdi/4th.JPG?raw=true)

8 power cycle and boot into DFU with 3.3v on Boot0 again

9 run `stm32flash -w Bootloader.hex COM5` (flash Bootloader.hex case sensitive) file in same folder

![](https://github.com/l2smith2/ExpressLRS/blob/master-dev/img/r9%20ftdi/6th.JPG?raw=true)

10 Power cycle without Boot0, Red led should flash once.

11 Confirm bootloader flashed. Hold bind button and power cycle. Red and green led will alternate flashing = bootloader successfully flashed, all future flashing can be done via betaflight passthrough

12 Connect to flight controller spare uart A9 TX->RX, A10 RX->TX, 5V and Gnd

13 Set correct uart to serial RX then serial rx type to crossfire in betaflight configurator, save and reboot.

13 Build r9mm via betaflight in vscode, if it fails you may need to install git client.
![](https://github.com/l2smith2/ExpressLRS/blob/master-dev/img/r9%20ftdi/8th.JPG?raw=true)

14 Connect FC via USB then power while holding RX bind button to force RX bootloader dfu mode for first flash. (red green alternate flashing led)

15 Click upload in vscode should see flash and success. All future flashing will auto boot into dfu without the need for holding the bind button
![](https://github.com/l2smith2/ExpressLRS/blob/master-dev/img/r9%20ftdi/9th%20success.JPG?raw=true)

16 Power cycle, slow flashing red means no radio link. green and red solid radio is linked, TX/RX can't be too close for a good link (you will need an r9m or r9mlite flashed to test)

17 Setup your radio with flashed module and ELRS lua scipt, setup betaflight rc channel page as you would. channel 4-8 will only be 2 position switches on/off

18 Confirm in betaflight cli `tasks` rx 200hz and/or setup logging debug mode RC_SMOOTHING_RATE and arm without props or even anything but the RX and FC, mash the sticks and see if the log looks like it has smooth rc traces and a consistent low rate.

This is my first attempt at a wiki, hope this helps. Radio setup and flashing TX modules for another page.
