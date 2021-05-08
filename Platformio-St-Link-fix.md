### Platformio St-Link fix

Platformio has an older version of stlink. It is unable to communicate with the STM32L MCUs on some rx's.
Affected RX's:
-PP

Swapping out PIO's stlink folder contents with the current stlink will allow to use the configurator with these rx's.
requirements:

Go to your stlink folder
-copy contents of "ST-Link Utility"(see location in image)
"C:\Program Files (x86)\STMicroelectronics\STM32 ST-LINK Utility\ST-LINK Utility"


![](https://cdn.discordapp.com/attachments/738450139693449258/840702633383428096/stlink.jpg)




-paste in "stlink" folder in your users PIO location(see location in image)
"C:\Users\"username"\.platformio\packages\tool-stm32duino"


![](https://cdn.discordapp.com/attachments/738450139693449258/840702643320127528/pio.jpg)
