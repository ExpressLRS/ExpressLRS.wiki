![Setup-Banner](https://raw.githubusercontent.com/AlessandroAU/ExpressLRS/master-dev/img/quick-start.png)

# Flashing Ghost Atto/Zepto RX's

Flashing the Ghost RX's is currently a 1 way flash once you flash ExpressLRS to these RX's you will not be able to use them with Ghost TX.  You will need a STLINK to flash the RX's

## Void of Warranty 

👾👾👾 You are __voiding any warranty__ in regards to the vendor of the product you are flashing. We will try to help you out if something goes bad but this is **AT YOUR OWN RISK**! Don't fret, this is worth it! ⭐ 

## Ghost Atto/Zepto Pinout.

![Ghost-pinout](https://github.com/AlessandroAU/ExpressLRS/raw/master-dev/img/GHST_ATTO_V1.1_PINOUT.png)

## Building Targets using PlatformIO

1. 📂 When you first launch `Visual Studio Code`, you should see the `PlatformIO Home Page` in a tab.
Click the `Open Project` button. Navigate to the `ExpressLRS` repo directory. Navigate into the `src` folder (i.e. `./ExpressLRS/src/`). Finally, press the `Open` button.
2. ✏️ Edit the file [`./src/user_defines.txt`](https://github.com/AlessandroAU/ExpressLRS/blob/master-dev/src/user_defines.txt) [**to define user-specific variables**](https://github.com/AlessandroAU/ExpressLRS/wiki/user-defines). 😈 Please make sure you did edit the file according to __your__ needs! 
3. 📊 In the toolbar on the left, click the `PlatformIO` icon, which will show the list of tasks. Now, select `Project Tasks` followed by a click on the `Build` row. This will run the build (compilation) for all supported targets. Alternatively, you can build single targets on your selection. After a few minutes or hours depending on the jank-level of your 🖥️ you should see the passing build results in the `Terminal` Panel.
4. 🙃 If something went wrong - please check the `Terminal`, too. It will contain at least a hint on what the issue is. Please ask the [community](https://github.com/AlessandroAU/ExpressLRS/wiki#community) for further help🧑‍🔧!

## Flashing Ghost RX's

After you've followed the directions above and have setup user_defines.txt you should be able to click upload via stlink using the ghost atto target.


