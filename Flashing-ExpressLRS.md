![Setup-Banner](https://raw.githubusercontent.com/AlessandroAU/ExpressLRS/master-dev/img/quick-start.png)
# How to Flash ExpressLRS?

## Void of Warranty 

👾👾👾 You are __voiding any warranty__ in regards to the vendor of the product you are flashing. We will try to help you out if something goes bad but this is **AT YOUR OWN RISK**! Don't fret, this is worth it! ⭐ 

## 900 MHz Hardware
### FrSky TXes

- For a stock R9M use the **[TX Method](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9M-TX)**  
  - If you previously flashed your device with an **`STLink`** you will need to use the **[old method](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-TX-with-STLink#r9m)**

- For a stock R9M Lite use the **[TX Method](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9M-TX)**, with the R9M bootloader and R9M_Lite Target in platformio  
  - As with the regular R9M, if you've previously flashed your device with an **`STLink`**, you will need to use the **[old method](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-TX-with-STLink#r9m-lite)**.

### FrSky RXes

- The R9MM / Mini can be flashed via many methods depending on available hardware and preferences. However, **[Flashing With TX](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9MM-R9MINI-with-TX)** is the current easiest method. Updating is easiest via **[Passthrough](https://github.com/ExpressLRS/ExpressLRS/wiki/BF-Passthrough)**

- The R9MX can be flashed using similar methods to the R9MM / Mini, and again **[Flashing with a TX](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9mx-with-TX)** is the current easiest method. Updating is easiest via **[Passthrough](https://github.com/ExpressLRS/ExpressLRS/wiki/BF-Passthrough)**

- The R9 Slim+ can also be **[flashed using a TX](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-R9slim-PLUS-(2-Antennas)-with-TX)**. Updating is easiest via **[Passthrough](https://github.com/ExpressLRS/ExpressLRS/wiki/BF-Passthrough)**

### Jumper RXes

- The R900mini can be flashed using the **[StLink Method](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-Jumper-R900-Mini-with-STLink)** and updated via **[Passthrough](https://github.com/ExpressLRS/ExpressLRS/wiki/BF-Passthrough)**

### DIY 900M RXes

- All DIY RXes can be flashed using the **[FTDI Method](https://github.com/ExpressLRS/ExpressLRS/wiki/Building-an-Esp-Rx#flashing-custom-rx)** and updated via **[WiFi](https://github.com/ExpressLRS/ExpressLRS/wiki/WIFI-Updating)**

## 2.4 GHz Hardware

### ImmersionRC RXes

- The Atto / Zepto can be flashed using the **[StLink Method](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-Ghost-Rx)** and updated via **[Passthrough](https://github.com/ExpressLRS/ExpressLRS/wiki/BF-Passthrough)**

### ImmersionRC TXes

- The GHOST TX can be flashed using the **[StLink Method](https://github.com/AlessandroAU/ExpressLRS/wiki/Flashing-Ghost-TX)** (currently only supported on the `develop` branch)

### DIY 2.4G RXes

- All DIY RXes can be flashed using the **[FTDI Method](https://github.com/ExpressLRS/ExpressLRS/wiki/Building-an-Esp-Rx#flashing-custom-rx)** and updated via **[WiFi](https://github.com/ExpressLRS/ExpressLRS/wiki/WIFI-Updating)**

### DIY 2.4G TXes

- All DIY TXes can be flashed using the **[USB Method](https://github.com/ExpressLRS/ExpressLRS/wiki/Flashing-DIY-TXes-via-USB)** and updated via **[WiFi](https://github.com/ExpressLRS/ExpressLRS/wiki/WIFI-Updating)**


## ✅ Congratulations! You are getting close!

🤜 [Next Up: Setup Radio and FC](https://github.com/AlessandroAU/ExpressLRS/wiki/OpenTX-and-Betaflight-Setup)







## PlatformIO Method - Not Needed if using Configurator

Once you had the time of your life setting up the [toolchain](https://github.com/AlessandroAU/ExpressLRS/wiki/Toolchain-and-Git-Setup) 🧰 you are **ready** to Flash ⚡ ExpressLRS to supported [hardware](https://github.com/AlessandroAU/ExpressLRS/wiki/Supported-Off-The-Shelf-Hardware).

## Selecting the Latest Release
Before we can do any building, you need to select the latest release build of ELRS. The current release is [0.1.3-RC2](https://github.com/AlessandroAU/ExpressLRS/releases/tag/0.1.3-RC2), therefore in Visual Studio Code you should select that branch. The location of the selector is shown below. 🖱️ 

<img src="https://media.discordapp.net/attachments/738450139693449258/796510597041881088/Screen_Shot_2021-01-06_at_2.48.38_PM.png?width=2330&height=1456" width=40%>
<img src="https://cdn.discordapp.com/attachments/738450139693449258/796510905605029918/Screen_Shot_2021-01-06_at_2.49.52_PM.png" width=38.5%>

Click the selector, and then type in the name of the Tag, currently `0.1.3-RC2` (0.1.0-RC1 shown). If you want to run something more at the cutting edge, `master` will contain bugfixes and `develop` will be on the cutting edge with new features (and more bugs)

## Building Targets using PlatformIO

1. 📂 When you first launch `Visual Studio Code`, you should see the `PlatformIO Home Page` in a tab.
Click the `Open Project` button. Navigate to the `ExpressLRS` repo directory. Navigate into the `src` folder (i.e. `./ExpressLRS/src/`). Finally, press the `Open` button.
2. ✏️ Edit the file [`./src/user_defines.txt`](https://github.com/AlessandroAU/ExpressLRS/blob/master-dev/src/user_defines.txt) [**to define user-specific variables**](https://github.com/AlessandroAU/ExpressLRS/wiki/user-defines). 😈 Please make sure you did edit the file according to __your__ needs! 
3. 📊 In the toolbar on the left, click the PlatformIO icon, which will show the list of tasks. Now, select Project Tasks, expand your desired target and select Build/Upload (depending on the method). You should see the result in the terminal.
4. 🙃 If something went wrong - please check the `Terminal`, too. It will contain at least a hint on what the issue is. Please ask the [community](https://github.com/AlessandroAU/ExpressLRS/wiki#community) for further help🧑‍🔧!