![Setup-Banner](https://raw.githubusercontent.com/AlessandroAU/ExpressLRS/master-dev/img/quick-start.png)
# How to Flash ExpressLRS?

Once you had the time of your life setting up the [toolchain](https://github.com/AlessandroAU/ExpressLRS/wiki/Toolchain-and-Git-Setup) 🧰 you are **ready** to Flash ⚡ ExpressLRS to supported [hardware](https://github.com/AlessandroAU/ExpressLRS/wiki/Supported-Off-The-Shelf-Hardware).

## Building Targets using PlatformIO

1. 📂 When you first launch `Visual Studio Code`, you should see the `PlatformIO Home Page` in a tab.
Click the `Open Project` button. Navigate to the `ExpressLRS` repo directory. Navigate into the `src` folder (i.e. `./ExpressLRS/src/`). Finally, press the `Open` button.
2. ✏️ Edit the file [`./src/user_defines.txt`](https://github.com/AlessandroAU/ExpressLRS/blob/master-dev/src/user_defines.txt) [**to define user-specific variables**](https://github.com/AlessandroAU/ExpressLRS/wiki/user-defines). 😈 Please make sure you did edit the file according to __your__ needs! 
3. 📊 In the toolbar on the left, click the `PlatformIO` icon, which will show the list of tasks. Now, select `Project Tasks` followed by a click on the `Build` row. This will run the build (compilation) for all supported targets. Alternatively, you can build single targets on your selection. After a few minutes or hours depending on the jank-level of your 🖥️ you should see the passing build results in the `Terminal` Panel.
4. 🙃 If something went wrong - please check the `Terminal`, too. It will contain at least a hint on what the issue is. Please ask the [community](https://github.com/AlessandroAU/ExpressLRS/wiki#community) for further help🧑‍🔧!

## Void of Warranty 

👾👾👾 You are __voiding any warranty__ in regards to the vendor of the product you are flashing. We will try to help you out if something goes bad but this is **AT YOUR OWN RISK**! Don't fret, this is worth it! ⭐ 

## FrSky TXes

- For a stock R9M use the **[TX Method](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9M-TX)**  
  - If you previously flashed your device with an **[STLink]** you will need to use the **[old method](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-TX-with-STLink#r9m)**

- For a stock R9M Lite use the **[TX Method](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9M-TX)**, with the R9M bootloader and R9M_Lite Target in platformio  
  - As with the regular R9M, if you've previously flashed your device with an **[STLink]**, you will need to use the **[old method](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-TX-with-STLink#r9m-lite)**.

## FrSky RXes

- The R9MM / Mini can be flashed via many methods depending on available hardware and preferences. However, **[Flashing With TX](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9MM-R9MINI-with-TX)** is the current easiest method.

- The R9MX can be flashed using similar methods to the R9MM / Mini, and again **[Flashing with a TX](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9mx-with-TX)** is the current easiest method.

- The R9 Slim+ can also be **[flashed using a TX](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9slim-PLUS-(2-Antennas)-with-TX)**.

## ImmersionRC RXes

- The Atto / Zepto can be flashed using the **[StLink Method](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-Ghost-Rx)**


## ✅ Congratulations! You are getting close!

🤜 [Next Up: Setup Radio and FC](https://github.com/AlessandroAU/ExpressLRS/wiki/OpenTX-and-Betaflight-Setup)