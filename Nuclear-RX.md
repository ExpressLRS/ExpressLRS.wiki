The Nuclear RX is designed to be as small as possible, using the same software target as the DIY Nano RX, and assembled by JLCPCB. It uses the 2400MHz band and ExpressLRS firmware.

Features:  
20x20 stack mounting with break-off tabs for compact applications  
[SMD Antenna](https://github.com/ExpressLRS/ExpressLRS/wiki/SMD-Antenna)  
[Wi-Fi updating](https://github.com/ExpressLRS/ExpressLRS/wiki/Wi%E2%80%90Fi-Updating)  
Up to 500Hz packet rate  

<img src="https://media.discordapp.net/attachments/738450139693449258/834252910422392832/IMG_0665.JPG?width=910&height=682" width="40%">

When you get your Nuclear RX, it will likely be on the latest release firmware. You'll probably have to update it to work with your TX. To update, follow the steps in the [Wi-Fi updating](https://github.com/ExpressLRS/ExpressLRS/wiki/Wi%E2%80%90Fi-Updating) page. Alternatively, [betaflight passthrough](https://github.com/ExpressLRS/ExpressLRS/wiki/BF-Passthrough) should work, but the boot jumper must be bridged while applying power to the RX.

When building, use one of the `DIY_2400_RX_ESP8285_SX1280_via_X` targets. To use `via_wifi`, put your RX in binding mode, connect your computer to the RX's Wi-Fi, and hit upload.

LED Status:  
Blinking Slowly - Waiting for Connection  
Fast Double Blink - Binding Mode  
Super Fast Blink - Wi-Fi Updating Mode  
Solid On - Connected  

If for some reason the RX needs to be in boot mode, bridge the jumpers circled here while powering it up.

<img src="https://cdn.discordapp.com/attachments/738450139693449258/858365975489019974/Capture.PNG" width="40%">