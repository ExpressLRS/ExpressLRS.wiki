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
1. The default choice is to have 4 `1bit` switches (which corresponds to 2 position switches).
 
2. Then there is `DSEQ Switches` where `5 bits` are used in each RC packet to encode `8 3 position switches`. The first `3 bits` are the switch ID, followed by `2 bits` for the switch value. Switches that have changed **are given priority**, otherwise each switch value is sent in a round-robin. Channel 4 is reduced to `10 bit resolution` in order to get the `5th bit` needed for sequential switch encoding. The advantage of this is that it maintains the highest possible resolution of sticks and can handle `8` switches

3. Then, finally is `DHYBRID_SWITCHES_8` where the first switch is treated as a **low-latency switch to be used for arm/disarm**. It is sent with every packet. The remaining `7 switch channels` are sent in the same change-prioritized round-robin fashion as described for sequential switches above. All switches are encoded for `3 position` support. All analog channels are reduced to `10 bit resolution` to free up space in the rc packet for switches. For all use cases besides *absolute speed* **we recommend using hybrid switches over sequential or 1 bit switches**. The only "downside" is the reduced channel resolution, but that turns out to not be important because _Betaflight only interprets channels as 10bit_, so no resolution is actually lost

## Step 3
```
### Set your custom binding phrase here. This unique string is used to pair your ExpressLRS tx and rx. ###
-DMY_BINDING_PHRASE="default ExpressLRS binding phrase"
```
This step is simple but **important**. Both the TX and RX NEED to have the same binding phrase or **ExpressLRS WILL NOT WORK**. Set something memorable, and limit to alphanumeric phrases conforming to the Latin alphabet. 📜 

## Other Options
**TODO**

