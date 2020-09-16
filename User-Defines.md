# User Defines Explained
With more features being added consistently, [`./src/user_defines.txt`](https://github.com/AlessandroAU/ExpressLRS/blob/master-dev/src/user_defines.txt) has gotten complicated 🤷‍♂️. So we will break it down! 🔨 

## Step 1
```
### Enable one of these regulatory domains by removing a leading '#' ###

#-DRegulatory_Domain_AU_915
#-DRegulatory_Domain_EU_868
#-DRegulatory_Domain_AU_433
#-DRegulatory_Domain_EU_433
#-DRegulatory_Domain_FCC_915

### Bands for SX1280 (2400MHz) ###
#-DRegulatory_Domain_ISM_2400
```
This is a relatively simple one - enable whatever regulatory domain you are in. `EU 868` 🇪🇺  is compliant to the frequency but **is not** LBT compliant 👂 . Every other band is near compliant 👿  but may not be fully compliant for your regulatory domain. 

## Step 2
```
### DEFINE ONE AND ONLY ONE OF THE SWITCH ENCODING OPTIONS ##
# The TX and RX must be compiled with matching switch protocols!
# If neither of the below are set the code defaults to 1bit switches

#-DSEQ_SWITCHES
#-DHYBRID_SWITCHES_8
```
There are 3 available choices here. 
1. The default choice is to have 4 `1bit` switches (which corresponds to 2 position switches). 🥈 
 
2. Then there is `DSEQ Switches` where `5 bits` are used in each RC packet to encode `8 3 position switches`. The first `3 bits` are the switch ID, followed by `2 bits` for the switch value. Switches that have changed **are given priority**, otherwise each switch value is sent in a round-robin 🐦. Channel 4 is reduced to `10 bit resolution` in order to get the `5th bit` needed for sequential switch encoding. The advantage of this is that it maintains the highest ⬆️ possible resolution of sticks and can handle `8` switches

3. Then, finally is `DHYBRID_SWITCHES_8` where the first switch is treated as a **low-latency switch to be used for arm/disarm** 🏃 . It is sent with every packet. The remaining `7 switch channels` are sent in the same change-prioritized round-robin fashion as described for sequential switches above. All switches are encoded for `3 position` support. All analog channels 🤖 are reduced to `10 bit resolution` to free up space in the RC packet for switches. For all use cases besides *absolute speed* **we recommend using hybrid switches over sequential or 1-bit switches**. The only "downside" ⬇️  is the reduced channel resolution, but that turns out to not be important because _Betaflight only interprets channels as 10bit_, so no resolution is actually lost.

## Step 3
```
### Set your custom binding phrase here. This unique string is used to pair your ExpressLRS tx and rx. ###
-DMY_BINDING_PHRASE="default ExpressLRS binding phrase"
```
This step is simple but **important**. Both the TX and RX NEED to have the same binding phrase or **ExpressLRS WILL NOT WORK**. Set something memorable, and limit to alphanumeric phrases conforming to the Latin alphabet. 📜 

## Other Options
```
# Serial connection to module is inverted by default, uninvert (comment out by #) for some radios eg T8SG V2
-DUART_INVERTED
```
This **only works** with `ESP` based TXes (will not work with modules without built-in inversion/uninversion), but enables compatibility with radios that output inverted `CRSF`. ❌🔥 

```
# Wifi starts if no connection is found between 10 and 11 seconds after boot (for ESP8285 Modules)
-DAUTO_WIFI_ON_BOOT
```
This will automatically turn the wifi 📶 on for **any module** that has an `ESP8285` on it. This enables [WebSocket debugging](https://www.youtube.com/watch?v=jFou_fsjWbs) 🐜 and over the air updating. (listed as `env:XXX_XXXX__via_WiFi`).

```
# Beep only once (applies to TX modules with buzzer)
#-DJUST_BEEP_ONCE
```
For TXes like the R9M, this sets if the TX only beeps one-time **versus** playing a startup song. Currently, it is set to play the startup song 🎼 , but if you don't prefer it, uncomment this to turn it off. ✖️

```
# Uncomment to use UART2 for MSP comms on the TX module
-DUSE_UART2
```
This enables integration with Jye's **[FENIX rx5805 pro diversity module](https://github.com/JyeSmith/FENIX-rx5808-pro-diversity)** 👷 

```
#ESP8266 Backpack is a debugging tool mainly for use with R9M, most users will not have it
#-DUSE_ESP8266_BACKPACK
```
This enables communication with the **[ESP Backpack](https://github.com/AlessandroAU/ExpressLRS/wiki/ESP-Backpack-Addon)** for over-the-air updates (`env:FrSky_TX_R9M_via_WiFi`) 🖥️ and debugging via WebSocket 🔍.
```
# Uncomment to use the inverted sbus pad on the r9mm receiver and flight controller.  'set serialrx_inverted = ON' may also need to be set within Betaflight.
# TLM is not available.  Flashing via the BetaflightPassthrough target will not work!!!
#-DUSE_R9MM_R9MINI_SBUS
```
This is useful for `F4 FCs` which do not have an uninverted uart option 🔼. This is only one way, so you lose the telemetry downlink to your radio. This will output out of the default `S.BUS` 🚌 pin on your `R9MM/R9Mini`
```
# RF Mode Locking - Default mode is for the Rx to cycle through the available RF modes and find
# which mode the Tx transmitting.  LOCK_ON_FIRST_CONNECTION allows the Rx to cycle, but once a connection
# is made the Rx will no longer cycle through the RF modes.  LOCK_ON_50HZ sets the Rx to only 50Hz
# mode from the powerup.
#-DLOCK_ON_FIRST_CONNECTION
#-DLOCK_ON_50HZ
```
This one is relatively simple, and the description within the `.txt` defines it well❗ 