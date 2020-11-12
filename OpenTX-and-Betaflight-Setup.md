# OpenTX & Betaflight Setup

## OpenTX

### CRSF Protocol

ExpressLRS uses the CRSF serial protocol to communicate between the transmitter and the TX module. To set this up, enter into your model settings, and on the "Model Setup" tab, enable your "External RF" and select "CRSF" as the protocol:

![](https://oscarliang.com/ctt/uploads/2018/03/setup-tbs-crossfire-tx-rx-micro-nano-taranis-betaflight-fc-internal-external-rf-mode.jpg)
![](https://oscarliang.com/ctt/uploads/2019/12/JUMPER-T16-EXTERNAL-RF-MODE-PROTOCOL-TBS-CROSSFIRE-CRSF.jpg)

### Serial Baud Rate

On some transmitters, the baud rate for comms between the opentx and the ExpressLRS module can be changed. The two rates available are 115200 and 400000. ExpressLRS supports both rates (auto switches to the correct rate on power-up), however, we have found that on the R9M modules, the inverter IC's that are used are not capable of reliably handling 400k baud. If you're using an R9M, select 115200 baud in OpenTX, or do the resistor mod described on the [Supported Hardware](https://github.com/AlessandroAU/ExpressLRS/wiki/Supported-Off-The-Shelf-Hardware) page.

## ADC Filter

The ADC filter is enabled by default in OpenTX and is known to cause issues with RC Command data. This can result in "jagged" RC command responses in black box logs, caused by sequential RC packets that have the same command value (which were "smoothed" by the ADC filter).
We recommend turning the ADC filter OFF in [OpenTX](https://www.youtube.com/watch?v=ESr2H_EZ89Q)

![](https://fpvfrenzy.com/wp-content/uploads/2017/11/baud-rate.jpg)

### LUA Script

Copy the [ExLRS Lua Script](https://github.com/AlessandroAU/ExpressLRS/tree/master-dev/src/lua) onto the radio's SD Card in the Scripts/Telemetry folder. It is then installed on the radio and can be run for telemetry and packet data. [Lua Bug Fixed](https://github.com/AlessandroAU/ExpressLRS/commit/80f5c21e2e0e21252f16e3ef777184e687904606)

![](https://cdn.discordapp.com/attachments/738450139693449258/738561062374211625/6E7C3B50-5C58-4690-BC6F-3C9D45C35E42_1_105_c.jpeg)

Also for faster access to the LUA script you can copy the `ELRS.lua` file onto the `Scripts/Tools` folder on your SD Card and Long Press the "SYS" button (for T16 or similar Radios) or the "Menu" button (for Taranis X9D or similar Radios) to access the Tools Menu where you can find ELRS script ready to run with only one click.


![](https://drive.google.com/uc?export=download&id=1Ni0-DXC8E8-iMwA2qQ9zIFUFWmQGkFZN)


![](https://drive.google.com/uc?export=download&id=1F2znc-2ISbtNQpIX_OOZN17QqJAKeGBz)


![](https://cdn.discordapp.com/attachments/738450139693449258/773821440675545098/20201105_072819.jpg)


## Betaflight

### Serial Setup

As with any serial-based receiver, you need to attach the TX/RX pads to a UART on your flight controller, then enable the corresponding UART as a serial receiver in Betaflight:

![](https://icantfly.xyz/wp-content/uploads/2019/01/image-58.png)

### Protocol

Similar to in OpenTX, we use the CRSF protocol to communicate between the ExpressLRS receiver and Betaflight, so on the "Configuration" tab, you need to select "Serial-based receiver" on the "Receiver" panel, and select "CRSF" as the protocol. Telemetry is optional here, as we only send a limited subset of values back to the TX in ExpressLRS.

![](https://icantfly.xyz/wp-content/uploads/2019/01/image-59.png)

### Modes

By default, ExpressLRS uses one-bit switches for the AUX channels. This means a three-position switch will only send two positions (fully off, or 1000, and fully on, or 2000) to Betaflight on the AUX channels. Set your modes appropriately if you are using one-bit switches, or enable one of the other switch modes in ExpressLRS. There are options that enable 3-pos switches if desired.
![](https://oscarliang.com/ctt/uploads/2018/09/betaflight-configurator-modes-tab-empty.jpg)

### RSSI and Link Quality

To get RSSI and Link Quality displayed in the OSD, set RSSI Channel to "Disabled" in the Receiver tab of Betaflight Configurator. On the OSD menu, use the "Link Quality" and "RSSI **dBm value**" elements.

### Blackbox

Blackbox is handy for evaluating the performance of the RF link for a flight. Set your BB to debug mode `RC_SMOOTHING_RATE`, which will capture the rate that Betaflight is receiving RC Packets from the RX.

### Feedforward tweaks

Initial suggestions for tuning FF for the higher packet rates that ExpressLRS uses. Set these in the BF CLI:
These values need validation so try at your own risk unless you know what you're doing

racer: 

```
set ff_interpolate_sp = ON
set ff_boost = 0
set ff_smooth_factor = 0
```

General freestyle etc:

```
set ff_interpolate_sp = ON
set ff_boost = 0
set ff_smooth_factor = 37
```

The above assumes the use of the 'crsfshot' external module sync in OpenTX which isn't generally available yet. If you don't have crsfshot then consider using average_2 or average_3 for ff_interpolate_sp.

### Congrats! You now can go fly with ExpressLRS! Tell us how it feels in the discord.

[Binding Instructions](https://github.com/AlessandroAU/ExpressLRS/wiki/Binding)