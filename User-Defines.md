![Software-Banner](https://github.com/ExpressLRS/ExpressLRS/blob/master/img/software.png)
# User Defines Explained
With more features being added consistently, [`./src/user_defines.txt`](https://github.com/AlessandroAU/ExpressLRS/blob/master-dev/src/user_defines.txt) has gotten complicated 🤷‍♂️. So we will break it down! 🔨 

## Defines 101
- To enable/disable anything in the user defines, simply add or remove a `#` in front of anything that has a `-D`.
- We recommend reading this page **in its entirety** before first flashing ⚡ to have a better sense of the options.

## Binding Phrase
```
-DMY_BINDING_PHRASE="default ExpressLRS binding phrase"
```
This step is simple but **important**. Both the TX and RX NEED to have the same binding phrase or **ExpressLRS WILL NOT WORK**. Set something memorable, and limit to alphanumeric phrases conforming to the Latin alphabet. 📜
<sub><sup>This phrase gets md5 hashed and gets built into the binary you will be flashing.</sup></sub>

## Regulatory Domain
```
#-DRegulatory_Domain_AU_915
#-DRegulatory_Domain_EU_868
#-DRegulatory_Domain_AU_433
#-DRegulatory_Domain_EU_433
#-DRegulatory_Domain_FCC_915
#-DRegulatory_Domain_ISM_2400
```
This is a relatively simple one - enable whatever regulatory domain you are in. `EU 868` 🇪🇺  is compliant to the frequency but **is not** LBT compliant 👂 . Every other band is near compliant 👿  but may not be fully compliant for your regulatory domain. 

## Telemetry

```
#-DENABLE_TELEMETRY
```
Enable advanced telemetry support. This option must be enabled on both **TX** and **RX**. The following telemetry messages are supported:

* GPS
* BATTERY_SENSOR
* ATTITUDE
* DEVICE_INFO
* FLIGHT_MODE

**Note #1**: Increase the telemetry rate with the
ExpressLRS lua script. Increase the rate until the sensor lost
warnings go away. It is normal to set it up to 1:16 with 200 Hz
refresh rate.

**Note #2**: It must be enabled together with **HYBRID_SWITCHES_8**.

```
#-DTLM_REPORT_INTERVAL_MS=320LU
```
It makes the TX module send the telemetry data to the OpenTX every 320 ms by default. This stops the telemetry lost warnings when running a high telemetry ratio, or low rates like 50hz.
     
Default value is **320LU**. If you want to change that you have to suffix your milliseconds value with **LU**. For example, in order to specify 100 ms telemetry update rate you have to enter it like this: **100LU**.

Typically, you want to keep **320LU** value for OpenTX based radios, and **100LU** for ErskyTx ones.

## Switches
```
#-DHYBRID_SWITCHES_8
```
The switch mode MUST match on the transmitter and all receivers that you use with it. Do not mix switch modes. Older versions of the firmware (prior to November 30th 2020) didn't check to make sure the transmitter and receiver are using the same mode, so the switch positions could be misinterpreted leading to unexpected behaviour, possibly including unintentional arming. Current versions include a check that should prevent receivers and transmitters with different switch settings from establishing a link, but it is still recommended to pick one switch mode and use it for all your transmitters and receivers.

There are 2 available choices here. 
1. The default choice is to have 4 `1bit` switches (which corresponds to 2 position switches). 🥈 

2. The other option is `DHYBRID_SWITCHES_8` where the first switch is treated as a **low-latency switch to be used for arm/disarm** 🏃 . It is sent with every packet. For the remaining `7 switches` the first `3 bits` are the switch ID, followed by `2 bits` for the switch value. Switches that have changed **are given priority**, otherwise each switch value is sent in a round-robin 🐦. All switches are encoded for `3 position` support. All analog channels 🤖 are reduced to `10 bit resolution` to free up space in the RC packet for switches. For all use cases besides *absolute speed* **we recommend using hybrid switches over sequential or 1-bit switches**. The only "downside" ⬇️  is the reduced channel resolution, but that turns out to not be important because _Betaflight only interprets channels as 10bit_, so no resolution is actually lost.


## Output Power Limit (R9M only)
There has been some reports of the R9M modules showing instability at >250mw with stock cooling. This in part because the ELRS uses a higher duty cycle for transmission compared to stock firmware. By default the power is limited to 250mw you can unlock up to 1000mw by enabling the following option. Do this at your own risk if you make no cooling modifications. 

````
#-DR9M_UNLOCK_HIGHER_POWER 
````
We published [R9M Fan Mod Cover](https://github.com/AlessandroAU/ExpressLRS/wiki/R9M-Fan-Mod-Cover), a custom 3d printed backplate with room for a fan and extra cooling to allow for maximum power (1-2W depending on the mod).
 
<img src="https://raw.githubusercontent.com/AlessandroAU/ExpressLRS/master-dev/STL/R9M-Fan-Mod-Case/view-top.png" data-canonical-src="https://raw.githubusercontent.com/AlessandroAU/ExpressLRS/master-dev/STL/R9M-Fan-Mod-Case/view-top.png" width="20%" height="auto" /><img src="https://raw.githubusercontent.com/AlessandroAU/ExpressLRS/master-dev/STL/R9M-Fan-Mod-Case/view-bottom.png" data-canonical-src="https://raw.githubusercontent.com/AlessandroAU/ExpressLRS/master-dev/STL/R9M-Fan-Mod-Case/view-bottompng" width="20%" height="auto" />

## Performance Options
```
-DFAST_SYNC
```
Experimental Option that adds faster initial syncing. Merged in [Pull 243](https://github.com/AlessandroAU/ExpressLRS/pull/243)
```
#-DNO_SYNC_ON_ARM
#-DARM_CHANNEL=AUX1
```
**no sync on arm** doesn't transmit sync packets while armed. If you are using a different channel than the default you **need** to edit 🔥 (or you may not be able to gain sync safely - default is listed in `#DARM_CHANNEL` as AUX1 which is Channel 5). This is useful for racing as there is less time & packets wasted 🗑️ on sending sync packets. **HOWEVER** if you are doing serious long range ⛰️, keep this commented because in the case of a sustained failsafe, link can not be regained while armed.

NB This feature assumes that a low value of the arm switch is disarmed, and a high value is armed. If you have the arm switch reversed it will not work correctly and the link won't be established. For this reason it may be best not to enable no sync on arm when you are first setting up ExpressLRS as it can be a source of confusion.
 
Merged in [Pull 165](https://github.com/AlessandroAU/ExpressLRS/pull/165)

```
-DFEATURE_OPENTX_SYNC
#-DFEATURE_OPENTX_SYNC_AUTOTUNE
```
These features enable **lower latency** 🏃‍♂️ and **offset** from the OpenTX radio to the TX. The first lowers latency and should be kept enabled. The second is more experimental and can lower the offset from the radio by tuning it as close as possible to `0`. Merged in [Pull 160](https://github.com/AlessandroAU/ExpressLRS/pull/160). Both require [OpenTX `2.3` Nightly builds](https://www.open-tx.org/downloads) starting from the N473 build or above. It also will be supported in OpenTX 2.4 and above. In order to install it, you will have to use OpenTX companion application. As an alternative, the ExpressLRS team has released their [OpenTX version](https://github.com/ExpressLRS/ExpressLRS/tree/master/OpenTX) with the required changes.

```
#-DLOCK_ON_FIRST_CONNECTION
#-DLOCK_ON_50HZ
```
RF Mode Locking - Default mode is for the RX to cycle through the available RF modes with 5s pauses going from highest to lowest mode and finding which mode the Tx transmitting. `LOCK_ON_FIRST_CONNECTION` allows the RX to cycle, but once a connection has been established once the Rx will no longer cycle through the RF modes (until it receives a power reset).
`LOCK_ON_50HZ` locks the RX at `50Hz` mode from the powerup. (Only recommended for longrange, and partly redundant with previous feature.) Merged in [Pull 143](https://github.com/AlessandroAU/ExpressLRS/pull/143)

## Compatability Options
```
-DUART_INVERTED
```
This **only works** with `ESP` based TXes (will not work with modules without built-in inversion/uninversion), but enables compatibility with radios that output inverted CRSF, such as the FrSky QX7, TBS Tango 2, RadioMaster TX16S. You want to keep this enabled in most of the cases. If your radio is T8SG V2 or you use Deviation firmware turn this setting off.
```
-DUSE_UART2
```
This enables integration with Jye's **[FENIX rx5805 pro-diversity module](https://github.com/JyeSmith/FENIX-rx5808-pro-diversity)** 👷 

```
#-DUSE_R9MM_R9MINI_SBUS
```
This is useful for `F4 FCs` which do not have an uninverted uart option 🔼. This is only one way, so you lose the telemetry downlink to your radio as well as passthrough flashing. This will output out of the default `S.BUS` 🚌 pin on your `R9MM/R9Mini`. `set serialrx_inverted = ON` may also be needed within Betaflight 🐝 for compatibility

## Other Options

```
-DAUTO_WIFI_ON_BOOT
```
This will automatically turn the wifi 📶 on for **any module** that has an `ESP8285` on it if no connection is found after ~10 seconds from boot. This enables pushing firmware updates to the RX by connecting to its wifi network and visiting `http://10.0.0.1`.

```
#-DJUST_BEEP_ONCE
#-DMY_STARTUP_MELODY="<music string>|<bpm>|<semitone offset>"
```
For TXes like the R9M, this sets if the TX only beeps one-time **versus** playing a startup song. Currently, it is set to play the startup song 🎼 , but if you don't prefer it, uncomment this to turn it off. ✖️
 
For all your customization needs, use `DMY_STARTUP_MELODY` to define your own startup melody using the BlHeli32 syntax. The parameters `music string` and `bpm` are required, whereas `semitone offset` is optional to transpose the entire melody up or down by the defined amount of semitones.
Example BlHeli32 melodies are available on [Rox Wolfs youtube channel](https://www.youtube.com/playlist?list=PL_O0XT_1mZinetucKyuBUvkju8P7DEg-v), some experimentation may be required though. :musical_note:
 
To write your own melody, **[this (Sheet Music 101)](https://github.com/nseidle/AxelF_DoorBell/wiki/How-to-convert-sheet-music-into-an-Arduino-Sketch)** and **[this (BLHeli Piano)](https://dra6n.github.io/blhelikeyboard.github.io/)** are useful resources.

```
-DUSE_ESP8266_BACKPACK
```
This enables communication with the **[ESP Backpack](https://github.com/AlessandroAU/ExpressLRS/wiki/ESP-Backpack-Addon)** for over-the-air updates (`env:FrSky_TX_R9M_via_WiFi`) 🖥️ and debugging via WebSocket 🔍. Uncommented by default, does not need to be changed.

```
#-DUSE-500HZ
```
This enables 500Hz mode for 2.4 GHz RXes and TXes. It requires [OpenTX `2.3` Nightly builds](https://www.open-tx.org/downloads) starting from the N473 build or above. It also will be supported in OpenTX 2.4 and above. In order to install it, you will have to use OpenTX companion application. As an alternative, the ExpressLRS team has released their [OpenTX version](https://github.com/ExpressLRS/ExpressLRS/tree/master/OpenTX) with the required changes.


