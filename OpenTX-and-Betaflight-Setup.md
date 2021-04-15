![Setup-Banner](https://raw.githubusercontent.com/AlessandroAU/ExpressLRS/master-dev/img/quick-start.png)
# OpenTX & Betaflight Setup
## OpenTX
- [OpenTX-ELRS-Build](https://github.com/ExpressLRS/ExpressLRS/tree/master/OpenTX) Use ELRS OpenTX build (as of Apr 8, 2021) 
- [Protocol](https://github.com/AlessandroAU/ExpressLRS/wiki/OpenTX-and-Betaflight-Setup#crsf-protocol)
- [Serial Baud-Rate](https://github.com/AlessandroAU/ExpressLRS/wiki/OpenTX-and-Betaflight-Setup#serial-baud-rate)
- [ADC Filter](https://github.com/AlessandroAU/ExpressLRS/wiki/OpenTX-and-Betaflight-Setup#adc-filter)
- [LUA Script](https://github.com/AlessandroAU/ExpressLRS/wiki/OpenTX-and-Betaflight-Setup#lua-script)

## Betaflight
- [Serial Setup](https://github.com/AlessandroAU/ExpressLRS/wiki/OpenTX-and-Betaflight-Setup#serial-setup)
- [Protocol](https://github.com/AlessandroAU/ExpressLRS/wiki/OpenTX-and-Betaflight-Setup#protocol)
- [Modes](https://github.com/AlessandroAU/ExpressLRS/wiki/OpenTX-and-Betaflight-Setup#modes)
- [RSSI and LQ](https://github.com/AlessandroAU/ExpressLRS/wiki/OpenTX-and-Betaflight-Setup#rssi-and-link-quality)
- [Blackbox](https://github.com/AlessandroAU/ExpressLRS/wiki/OpenTX-and-Betaflight-Setup#blackbox)
- [Feed Forward](https://github.com/AlessandroAU/ExpressLRS/wiki/OpenTX-and-Betaflight-Setup#feedforward-tweaks)

### CRSF Protocol

ExpressLRS uses the CRSF serial protocol to communicate between the transmitter and the TX module. To set this up, enter into your model settings, and on the "Model Setup" tab, enable your "External RF" and select "CRSF" as the protocol:

**NOTE: If using 2.4ghz ELRS, internal module must be turned off.**

![](https://oscarliang.com/ctt/uploads/2018/03/setup-tbs-crossfire-tx-rx-micro-nano-taranis-betaflight-fc-internal-external-rf-mode.jpg)
![](https://oscarliang.com/ctt/uploads/2019/12/JUMPER-T16-EXTERNAL-RF-MODE-PROTOCOL-TBS-CROSSFIRE-CRSF.jpg)

NOTE: If using 2.4ghz ELRS, internal module must be turned off.

### Serial Baud Rate

On some transmitters, the baud rate for comms between the opentx and the ExpressLRS module can be changed. The two rates available are 115200 and 400000. ExpressLRS supports both rates (auto switches to the correct rate on power-up), however, we have found that on the R9M modules, the inverter IC's that are used are not capable of reliably handling 400k baud. If you're using an R9M, select 115200 baud in OpenTX, or do the resistor mod described on the [Supported Hardware](https://github.com/AlessandroAU/ExpressLRS/wiki/Supported-Hardware) page.

## ADC Filter

The ADC filter is enabled by default in OpenTX and is known to cause issues with RC Command data. This can result in "jagged" RC command responses in black box logs, caused by sequential RC packets that have the same command value (which were "smoothed" by the ADC filter).
We recommend turning the ADC filter OFF in [OpenTX](https://www.youtube.com/watch?v=ESr2H_EZ89Q)

![](https://fpvfrenzy.com/wp-content/uploads/2017/11/baud-rate.jpg)

### Lua Script

For faster access to the Lua script, save the `ELRS.lua` File from this link: [ExLRS Lua Script](https://github.com/AlessandroAU/ExpressLRS/raw/master/src/lua/ELRS.lua) onto the radio's SD Card in the `Scripts/Tools` folder and Long Press the "SYS" button (for T16 or similar Radios) or the "Menu" button (for Taranis X9D or similar Radios) to access the Tools Menu where you can find ELRS script ready to run with only one click.

NB If you're prompted with `Syntax Error`, make sure you downloaded the raw file, and not html. The file is also available in your local clone, it's located at `src/lua/ELRS.lua`.

![](https://cdn.discordapp.com/attachments/738450139693449258/773821440675545098/20201105_072819.jpg)
![](https://db3pap001files.storage.live.com/y4maADvoLjY55HkyG5csrY0w7qcwcoI5Yk7MSgo2kbUO05vWNnDAB2GfFh7oEFEVfpuTmIzkI5BZ4z2Bv-MKhEBCPSHT2ZGBJ3uZhy8wZ39fGGu9SnlEui35Wo-vtt2eWkitei8NMEdMI5LVvJ7IntEUggiiuNX_q7iFlMv81AadVMSnCSfEhBkJ9AWlWBDS0eh?width=1024&height=498&cropmode=none
)

Also the Lua script was recently updated with an important feature, top right it shows an indicator 0:200 which tells you how many bad UART packets and how many packets/second it's getting from the radio. It can be used to confirm the communication between the Radio and the R9M module is working properly. 

0:200 means : 0 bad packets and 200 good packets (per second). 

The value should match the selected air rate (200 for 200Hz, 50 for 50Hz, etc..)

If it doesn't and is stuck at 250 that means crsfshot isn't working.

![](https://db3pap001files.storage.live.com/y4mRcOuzmzQxVR7YVNPVpnCf10KZNO-Jo_dEb8QJiMW5yGK-fJfU1Oa8huxBTLDqqMs3EIJav6HEQliExqKQsm0pbdyailxMDBZVAhnwUWS51j6fWK98p-1iHvMRIH5FxdVWP1rioH8nTI2SNMqykTBzHCaDwsDNVzEZuk0nXwvVEWiELDycAnHAstYYS3lblAx?width=1024&height=498&cropmode=none)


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

To get RSSI and Link Quality displayed in the OSD, set RSSI Channel to "Disabled" in the Receiver tab of the Betaflight Configurator. On the OSD menu, use the "Link Quality" and "RSSI **dBm value**" elements. (**Don't rely on "RSSI".** It being an arbitrarily scaled version of "RSSI dBm value", makes it difficult to compare.)

If you wish to enable the rssi dbm warning, you'll have to change the alarm level using `set osd_rssi_dbm_alarm = -100` in CLI, to give it a senseable use. Around -100 is the earliest you should start worrying. Sensitivity depends on rate, but starts at -105.

- `Link Quality` displays the mode and the received packages out of the last 100 expected. (`5:99` is Mode 5 (200hz) and 99/100 packages were received.
- `RSSI dBm` refers to measure of power level that the RX is receiving measured in dBm. The closer to 0, the better. (Typical values would be around `-30` on the bench, dropping during flight).

Incase you're using DJI Goggles, you're required to use "RSSI" as OSD element. Therefore you have to decide between LQ or RSSI, by selecting either AUX11 (LQ) or AUX12 (RSSI) as RSSI Source.

### Blackbox

Blackbox is handy for evaluating the performance of the RF link for a flight. Set your BB to debug mode `RC_SMOOTHING_RATE`, which will capture the rate that Betaflight is receiving RC Packets from the RX.

### Congrats! You now can go fly with ExpressLRS! Tell us how it feels in the discord.

[Binding Instructions](https://github.com/AlessandroAU/ExpressLRS/wiki/Binding)