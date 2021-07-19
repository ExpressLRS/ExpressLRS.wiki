![Setup-Banner](https://raw.githubusercontent.com/ExpressLRS/ExpressLRS-hardware/master/img/quick-start.png)
# OpenTX & FlightController Setup
## OpenTX
- [OpenTX-2.3.12](https://www.open-tx.org/2021/06/14/opentx-2.3.12) or newer now have CRSFShot/Mixer Sync/Sync Pulses. Alternatively you can still use the  [ExpressLRS builds](https://github.com/ExpressLRS/ExpressLRS/tree/250-500-race-modes/OpenTX).
- [Protocol](https://github.com/AlessandroAU/ExpressLRS/wiki/OpenTX-and-Betaflight-Setup#crsf-protocol)
- [Serial Baud-Rate](https://github.com/AlessandroAU/ExpressLRS/wiki/OpenTX-and-Betaflight-Setup#serial-baud-rate)
- [ADC Filter](https://github.com/AlessandroAU/ExpressLRS/wiki/OpenTX-and-Betaflight-Setup#adc-filter)
- [Lua Script](https://github.com/AlessandroAU/ExpressLRS/wiki/OpenTX-and-Betaflight-Setup#lua-script)
- [X9D+ Issues](https://github.com/ExpressLRS/ExpressLRS/wiki/X9D-(Plus)-Troubleshooting)

## Betaflight
- [Serial Setup](https://github.com/AlessandroAU/ExpressLRS/wiki/OpenTX-and-Betaflight-Setup#serial-setup)
- [Protocol](https://github.com/AlessandroAU/ExpressLRS/wiki/OpenTX-and-Betaflight-Setup#protocol)
- [Modes](https://github.com/AlessandroAU/ExpressLRS/wiki/OpenTX-and-Betaflight-Setup#modes)
- [RSSI and LQ](https://github.com/AlessandroAU/ExpressLRS/wiki/OpenTX-and-Betaflight-Setup#rssi-and-link-quality)
- [Blackbox](https://github.com/AlessandroAU/ExpressLRS/wiki/OpenTX-and-Betaflight-Setup#blackbox)
- [Feed Forward](https://github.com/AlessandroAU/ExpressLRS/wiki/OpenTX-and-Betaflight-Setup#feedforward-tweaks)

## Ardupilot
- [Serial Setup](https://github.com/AlessandroAU/ExpressLRS/wiki/OpenTX-and-Betaflight-Setup#ardupilot-serial-setup)
- [Flight Modes](https://github.com/AlessandroAU/ExpressLRS/wiki/OpenTX-and-Betaflight-Setup#ardupilot-flightmodes)
- [RSSI and LQ](https://github.com/AlessandroAU/ExpressLRS/wiki/OpenTX-and-Betaflight-Setup#ardupilot-rssi-and-link-quality)

### CRSF Protocol

ExpressLRS uses the CRSF serial protocol to communicate between the transmitter and the TX module. To set this up, enter into your model settings, and on the "Model Setup" tab, enable your "External RF" and select "CRSF" as the protocol:

**NOTE: If using 2.4ghz ELRS, internal module must be turned off.**

If the unused internal module is left on alongside the external module, the LUA script will typically report 0:143 for the packet rate. Disable the internal module and it should behave normally.

![](https://oscarliang.com/ctt/uploads/2018/03/setup-tbs-crossfire-tx-rx-micro-nano-taranis-betaflight-fc-internal-external-rf-mode.jpg)
![](https://oscarliang.com/ctt/uploads/2019/12/JUMPER-T16-EXTERNAL-RF-MODE-PROTOCOL-TBS-CROSSFIRE-CRSF.jpg)

### Serial Baud Rate

On some transmitters, the baud rate for comms between the opentx and the ExpressLRS module can be changed. The two rates available are 115200 and 400000. ExpressLRS supports both rates (auto switches to the correct rate on power-up), however, we have found that on the R9M modules, the inverter IC's that are used are not capable of reliably handling 400k baud. If you're using an R9M, select 115200 baud in OpenTX, or do the resistor mod described on the [Supported Hardware](https://github.com/AlessandroAU/ExpressLRS/wiki/Supported-Hardware) page.

## ADC Filter

The ADC filter is enabled by default in OpenTX and is known to cause issues with RC Command data. This can result in "jagged" RC command responses in black box logs, caused by sequential RC packets that have the same command value (which were "smoothed" by the ADC filter).
We recommend turning the ADC filter OFF in [OpenTX](https://www.youtube.com/watch?v=ESr2H_EZ89Q)

![](https://fpvfrenzy.com/wp-content/uploads/2017/11/baud-rate.jpg)

### Lua Script

For faster access to the Lua script, save the `ELRS.lua` File from this link: [ExLRS Lua Script](https://github.com/ExpressLRS/ExpressLRS/blob/master/src/lua/ELRS.lua?raw=true) onto the radio's SD Card in the `Scripts/Tools` folder and Long Press the "SYS" button (for T16 or similar Radios) or the "Menu" button (for Taranis X9D or similar Radios) to access the Tools Menu where you can find ELRS script ready to run with only one click.

NB If you're prompted with `Syntax Error`, make sure you downloaded the raw file, and not html. The file is also available in your local clone, it's located at `src/lua/ELRS.lua`.

An easier way to aquire the latest LUA script is to start the Configurator and select any TX target. A link becomes available to be clicked and opens a Windows Explorer screen with the option to "Save as" on a preferred location or on the SD Card in the "Scripts/Tools" folder. 

![](https://github.com/ExpressLRS/ExpressLRS-Hardware/blob/master/img/wiki-from-discord/lua1.jpeg)
![](https://github.com/ExpressLRS/ExpressLRS-Hardware/blob/master/img/wiki-from-discord/lua2)

Also the Lua script was recently updated with an important feature, top right it shows an indicator 0:200 which tells you how many bad UART packets and how many packets/second it's getting from the radio. It can be used to confirm the communication between the Radio and the R9M module is working properly. 

0:200 means : 0 bad packets and 200 good packets (per second). 

The value should match the selected air rate (200 for 200Hz, 50 for 50Hz, etc..)

If it doesn't and is stuck at 250 that means crsfshot isn't working.

![](https://github.com/ExpressLRS/ExpressLRS-Hardware/blob/master/img/wiki-from-discord/lua3)

If the display shows "Connecting" and shows in the top bar "??? 0:0" then there is no connection between the ELRS module and the TX.
Problem can be:
1] check the wires/connection pins between the ELRS module and the TX
2] a low power/voltage supplied to the ELRS module
3] the "Boot" switch is still activated when a UART upgrade has been performed previously

## Betaflight

### Serial Setup

As with any serial-based receiver, you need to attach the TX/RX pads to a UART on your flight controller, then enable the corresponding UART as a serial receiver in Betaflight:

![](https://icantfly.xyz/wp-content/uploads/2019/01/image-58.png)

### Protocol

Similar to in OpenTX, we use the CRSF protocol to communicate between the ExpressLRS receiver and Betaflight, so on the "Configuration" tab, you need to select "Serial-based receiver" on the "Receiver" panel, and select "CRSF" as the protocol. Telemetry is optional here and will reduce your stick update rate due to those transmit slots being used for telemetry.

![](https://icantfly.xyz/wp-content/uploads/2019/01/image-59.png)

### Modes

By default, ExpressLRS uses one-bit switches for the AUX channels. This means a three-position switch will only send two positions (fully off, or 1000, and fully on, or 2000) to Betaflight on the AUX channels. Set your modes appropriately if you are using one-bit switches, or enable HYBRID_SWITCHES_8 for expanded position options. [Switch Modes](Switch-Modes)
![](https://oscarliang.com/ctt/uploads/2018/09/betaflight-configurator-modes-tab-empty.jpg)

### RSSI and Link Quality

To get RSSI and Link Quality displayed in the OSD, set RSSI Channel to "Disabled" in the Receiver tab of the Betaflight Configurator, and RSSI_ADC 
 should be disabled on the Configuration tab. Both of these are the default. On the OSD menu, use the "Link Quality" and "RSSI **dBm value**" elements (not "RSSI Value").

If you wish to enable the rssi dbm warning, you'll have to change the alarm level using `set osd_rssi_dbm_alarm = -100` in CLI. A sensible value is 5-10 higher than the sensitivity shown in the ELRS.lua for the packet rate (e.g. 250Hz=-108, so -103 to -98 for the alarm). If using DJI Goggles, you're required to use "RSSI Value" as the OSD element. Therefore you have to decide between LQ or RSSI, by selecting either AUX11 (LQ) or AUX12 (RSSI) as RSSI Channel on the Receiver tab. More information about signal metrics is found in [Signal Health: LQI and RSSI Explained](https://github.com/ExpressLRS/ExpressLRS/wiki/Signal-Health:-LQI-and-RSSI-Explained).

### Blackbox

Blackbox is handy for evaluating the performance of the RF link for a flight. Set your BB to debug mode `RC_SMOOTHING_RATE`, which will capture the rate that Betaflight is receiving RC Packets from the RX.

### Telemetry

Initially ExpressLRS had very limited telemetry support but with Version 1 RC 1 this changed and full support telemetry was added as optional feature.
The default setting only includes the link status message that includes the RSSI and Link quality.

To receive all messages the feature telemetry has to be enabled: [Documentation](https://github.com/ExpressLRS/ExpressLRS/wiki/user-defines#telemetry).
It's possible to flash your TX module with telemetry support enabled and use it with a RX that does not have telemetry enabled.
So you can flash certain receives with telemetry support and others without it and use it with the same TX module.

The RX transmits a subset of telemetry it receives from the flight controller. Disabling certain messages only works if the flight controller
firmware does support it. For Betaflight this is possible with the telemetry_disabled_* cli settings:
```
# Disable Attitude telemetry item
set telemetry_disabled_pitch = ON
set telemetry_disabled_roll = ON
set telemetry_disabled_heading = ON
# Disable Battery telemetry item
set telemetry_disabled_voltage = ON
set telemetry_disabled_current = ON
set telemetry_disabled_fuel = ON
# Disable GPS telemetry item
set telemetry_disabled_altitude = ON
set telemetry_disabled_lat_long = ON
set telemetry_disabled_ground_speed = ON
set telemetry_disabled_heading = ON
# Disable Flight Mode telemetry item (BF >4.2.9)
set telemetry_disabled_mode = ON 
```

Since telemetry messages are sent with low priority it takes some time to transmit the data. The telemetry rate in the lua settings script controls how often a telemetry message should be sent. So a ratio of 1:2 means that every second message is a telemetry message, so the telemetry data is transferred very fast. A ratio 1:64 means that only one of 64 messages is a telemetry message and so the transfer happens much slower.

The refresh rate also impacts the transfer speed. 50 Hz is slower compared to 200 Hz. So if you need fast a fast telemetry update rate
choose high refresh rate, and a ratio that favors telemetry messages e.g. 200 Hz and 1:16 usually works good. For detailed information on telemetry bandwidth at different rates and ratios, see [Telemetry Bandwidth](Telemetry-Bandwidth).

To finish the telemetry setup open the telemetry page on your transmitter and select "Discover new sensors" and wait for the list to fill.
You will notice that there is a * sign for each row. This star indicates that this telemetry sensor was just updated. 
If you see a row that does not change, and the name of the row is in square brackets it means that this sensor was not updated for some time.

The first values (including RSSI and link quality) should always be updated (flashing stars). If this does not happen multiple times per second 
the transmitter will issue a "telemetry warning". To prevent this warning use the setting TLM_REPORT_INTERVAL_MS.

It should look like this (and if it does not there is something wrong with your setup):

![Link data update speed](https://github.com/ExpressLRS/ExpressLRS-Hardware/blob/master/img/wiki-from-discord/link.gif)

The remaining values are updated at a different rate (depending on refresh rate and tlm ratio). So if you use 50 Hz and 1:64 it will happen really slow, and the update takes multiple seconds for each sensor:

![Slow update rate](https://github.com/ExpressLRS/ExpressLRS-Hardware/blob/master/img/wiki-from-discord/slow.gif)

If you use 200Hz and 1:2 tlm ratio the stars will not even blink because the update happens so fast:

![Fast update rate](https://github.com/ExpressLRS/ExpressLRS-Hardware/blob/master/img/wiki-from-discord/fast.gif)

### MSP

To configure betaflight from your transmitter it's possible to use the betaflight lua scripts. 
This requires the telemetry feature enabled for the RX+TX. If the telemetry page of OpenTx does not show regular updates for all sensors the LUA script will also not work.

Mavlink is not supported and currently not planed to be added.

To get a responsive UI configure ExpressLRS for fast data transfer so make sure to use something like 200Hz/250Hz with 1:2 tlm and 
a serial baud rate of 400000.
The initial VTX tables download does take long - but is cached after that. 

If you get a "retrying" message while saving changes it means that the lua script did not receive a response fast enough. But the change usually still goes through so try reloading the page to check if the change was saved. With the recommended settings this does not happen but with slower settings it could happen.


## Ardupilot

### Ardupilot Serial Setup

As with any serial-based receiver, you need to attach the TX/RX pads to a UART on your flight controller, then enable the corresponding UART as a serial receiver in Ardupilot.
in mission planner, you will need to go to the ```config tab -> parameter tree```
```
SERIALx_PROT = 23 (RCIN)
RSSI_TYPE = 3 (ReceiverProtocol)
```

once you have set the parameter above, restart the flight controller by plugging both USB cable off and battery off, and put connect them again. ardupilot should automatically run with ELRS, but if it fails, set the other parameter as below:
```
SERIALx_PROT = 23 (RCIN)
SERIALx_BAUD = 115
RC_PROT = 9 (CRSF)
RSSI_TYPE = 3 (ReceiverProtocol)
```

### Ardupilot Flightmodes
Ardupilot default flightmodes channel is channel 8, but ELRS 8 position channel is on channel 12. you will need to set your handset to use channel 12 as flightmodes and set ardupilot parameter:
```
FLTMODE_CH=12
```

### Ardupilot RSSI and Link Quality
to show RSSI (in %) set:
```
RSSI_TYPE = 3 (ReceiverProtocol)
```
but if you prefer to see the LQ instead of RSSI, you need to set:
```
RSSI_TYPE = 2 (RC Channel PWM value)
RSSI_CHANNEL = 15 (channel 15 is LQ)
```
and if you prefer to see all Rfmode, LQ, and RSSI dBm simultaneously, you will need a custom firmware of ardupilot that has a small snippet to show RFmode, LQ, and RSSI. you can get your ardupilot .hex files for the custom firmware here:
https://github.com/StonedDawg/ardupilot/tree/4.1devrssi/release

click on the FC firmware you need, and then right click on the ```download``` button and ```save link as```.
and set:
```
RSSI_TYPE = 3 (ReceiverProtocol)
```
this custom firmware will show the ```OSD RSSI ELEMENT``` as XX.YYY.ZZZ (RFmode.LQ.RSSI in dbm). it will also bypass the ardupilot crossfire serial number check, that causes a notication message to keep popping up (CRSF: RFmode is x, rate is xx).

### Congrats! You now can go fly with ExpressLRS! Tell us how it feels in the discord.

[Binding Instructions](https://github.com/AlessandroAU/ExpressLRS/wiki/Binding)