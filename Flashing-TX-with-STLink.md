![Software-Banner](https://raw.githubusercontent.com/AlessandroAU/ExpressLRS/a5ba7ae0a72c8f6bc77f1fd3cffc7b8dd438e07a/img/software.png)

# Flashing FrSky TXes with STLink

This is the old method of flashing your TX. You can now also flash [from an updated OpenTX build](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9M-TX).

## R9M 

If you're the type of person that prefers a youtube video rather than written instructions, please see: https://www.youtube.com/watch?v=OyChwqE3Q0I otherwise, follow the instructions below.

Before flashing please disable 'Readout Protection'.  To do this download the [ST-LINK Utility](https://www.st.com/en/development-tools/stsw-link004.html) and follow this quick [how to video](https://youtu.be/SEYQ1HpRmk0). Or alternatively under linux you can use [openocd](https://github.com/ExpressLRS/ExpressLRS/wiki/Using-openocd-to-disable-Readout-Protection-on-an-R9M-or-an-R9MM).
   
1. Remove the top cover, unscrew the antenna SMA, remove the PCB from the base enclosure.
2. Solder patch wires to these 4 pads:
<img src="https://raw.githubusercontent.com/ExpressLRS/ExpressLRS-hardware/master/img/FrSky%20R9M%20(2018%20model)%20st%20link%20connection.png" width="70%">

3. Connect your STLink v2 to the 4 wires as follows:

   | STLink | R9M |
   |--------|-----|
   | 3.3V   | +   |
   | Clock  | C   |
   | Data   | D   |
   | GND    | -   |

4. To be safe, **attach an antenna** prior to powering up
5. Plug your STLink into your computer (install drivers if required)
6. In the platformio toolbar, expand the folder in the tree for `env:FrSky_TX_R9M_via_STLINK`, and click **Upload**
<img src="https://cdn.discordapp.com/attachments/738450139693449258/743892628256587781/Screen_Shot_2020-08-14_at_11.03.37_AM.png" width="30%">

7. If the upload was successful, you should see the success message in the terminal output, and the R9M will play the startup tones.

## R9M Lite

Before flashing, disable 'Readout Protection'.  To do this download the [ST-LINK Utility](https://www.st.com/en/development-tools/stsw-link004.html) and follow this quick [how to video](https://youtu.be/SEYQ1HpRmk0).

1. Remove the cover from module
2. Disconnect the cable from the larger circuit board, but leave the board in the case and leave antenna connected
3. Connect wires to STLink as shown
![](https://github.com/AlessandroAU/ExpressLRS/blob/de61d9f59d5b606ccd5b92ceb5f666d33646c938/img/stlink_connection_r9m_lite.JPG?raw=true)

4. Plug STLink into your computer and open ExpressLRS repo in vscode
5. In the platformio toolbar, expand the folder in the tree for `env:R9M_TX_Frsky_R9M_LITE_via_STLINK`, and click **Upload**
6. If the upload was successful, you should see the success message in the terminal output as shown here:
![](https://github.com/AlessandroAU/ExpressLRS/blob/de61d9f59d5b606ccd5b92ceb5f666d33646c938/img/flash_success_r9m_lite_stlink.PNG)