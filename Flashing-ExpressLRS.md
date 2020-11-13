# How to Flash ExpressLRS?

Once you had the time of your life setting up the [toolchain](https://github.com/AlessandroAU/ExpressLRS/wiki/Downloading-and-setting-up-the-toolchain-(VSCode-and-PlatformIO)) 🧰 you are **ready** to ⚡ ExpressLRS to supported [hardware](https://github.com/AlessandroAU/ExpressLRS/wiki/Supported-Hardware).

## By Building Targets using PlatformIO!

1. 📂 When you first launch `Visual Studio Code`, you should see the `PlatformIO Home Page` in a tab.
Click the `Open Project` button. Navigate to the `ExpressLRS` repo directory. Navigate into the `src` folder (i.e. `./ExpressLRS/src/`). Finally, press the `Open` button.
2. ✏️ Edit the file [`./src/user_defines.txt`](https://github.com/AlessandroAU/ExpressLRS/blob/master-dev/src/user_defines.txt) [**to define user-specific variables**](https://github.com/AlessandroAU/ExpressLRS/wiki/user-defines). 😈 Please make sure you did edit the file according to __your__ needs! 
3. 📊 In the toolbar on the left, click the `PlatformIO` icon, which will show the list of tasks. Now, select `Project Tasks` followed by a click on the `Build` row. This will run the build (compilation) for all supported targets. Alternatively, you can build single targets on your selection. After a few minutes or hours depending on the jank-level of your 🖥️ you should see the passing build results in the `Terminal` Panel.
4. 🙃 If something went wrong - please check the `Terminal`, too. It will contain at least a hint on what the issue is. Please ask the [community](https://github.com/AlessandroAU/ExpressLRS/wiki#community) for further help🧑‍🔧!

## Void of Warranty 

👾👾👾 You are __voiding any warranty__ in regards to the vendor of the product you are flashing. We will try to help you out if something goes bad but this is **AT YOUR OWN RISK**! Don't fret, this is worth it! ⭐ 

## FrSky TXes

### Flashing a Stock R9M 🙈 

Here is a 2min demo showing the steps below https://youtu.be/DG3f-lnNlms

An updated build of Opentx will be required to flash the .elrs file https://github.com/AlessandroAU/ExpressLRS/tree/master-dev/OpenTX

Compile ExpressLRS and copy `\src\.pio\build\Frsky_TX_R9M_via_STLINK\firmware.elrs` along with [`r9m_elrs_bl.frk`](https://github.com/AlessandroAU/ExpressLRS/blob/master-dev/src/bootloader/r9m_elrs_bl.frk) onto the SD card.  **OPEN LINK AND THEN PRESS DOWNLOAD**

Flash `r9m_elrs_bl.frk` to your module, then flash `firmware.elrs`.  You should now hear the ELRS startup tones and you are finished.

Unless you have a QX7 or other Radio which allows a selectable baud-rate of `115200` you **WILL** need to do the resistor mod to enable `400k` baud on the [R9M 2018](https://github.com/AlessandroAU/ExpressLRS/wiki/Inverter-Mod-for-R9M-2018)

### Flashing an R9M Lite
For now, [flashing with an STLink V2](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-TX-with-STLink#r9m-lite) is the supported method for the R9M Lite. This will hopefully be changed once dual bootloader support is added

## FrSky RXes

- The R9MM / Mini can be flashed via many methods depending on available hardware and preferences. However, **[Flashing With TX](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9MM-R9MINI-with-TX)** is the current easiest method.

- The R9MX can be flashed using similar methods to the R9MM / Mini, and again **[Flashing with a TX](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9mx-with-TX)** is the current easiest method.

- The R9 Slim+ can also be **[flashed using a TX](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9slim-with-TX)**.


## ✅ Congratulations! You are getting close!

🤜 [Next Up: Setup Radio and FC](https://github.com/AlessandroAU/ExpressLRS/wiki/OpenTX-and-Betaflight-Setup)