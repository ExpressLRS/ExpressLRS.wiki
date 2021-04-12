![Setup-Banner](https://raw.githubusercontent.com/AlessandroAU/ExpressLRS/master-dev/img/quick-start.png)

There two ways to build & flash ExpressLRS. The most user friendly way is to use our ExpressLRS Configurator application. It contains all required dependencies and works on all major operating systems. As an alternative, you can setup the development toolchain by yourself.

# Using ExpressLRS Configurator - Preferred Method

[Download](https://github.com/ExpressLRS/ExpressLRS-Configurator/releases) the latest ExpressLRS Configurator application for your platform, following the instructions written by jurgenlas.

<img src="https://raw.githubusercontent.com/ExpressLRS/ExpressLRS-Configurator/master/docs/readme/screenshots/main_screen.jpg" width="70%" />

## ✅ Done, Configurator installed! 

🤜 [Next Up: Flashing-ExpressLRS](Flashing-ExpressLRS)



# Alternate Method - Installing Git, Python, Platformio and VSCode by yourself 

## Toolchain and Git Setup

`ExpressLRS` is written in C++ using the Arduino framework. 

 * Rather than using the Arduino IDE (which let's face it, 🗿 is pretty clunky), we use [platformio](https://platformio.org/)
 * To ease the use of `pio` we recommend to use the [according extension](https://platformio.org/install/ide?install=vscode) for `Visual Studio Code`

## PlatformIO

Please

1. 🔽 **Download** a copy of [vscode](https://code.visualstudio.com/) for your computer 
2. 📂 **Open** vscode, and click on the "__Extensions__" icon in the toolbar on the right (see [Managing Extensions](https://code.visualstudio.com/docs/editor/extension-gallery) 📘)
3. 🔎 In the search box, enter `platformio`, and **install** the **extension** (see [the `pio install` documentation](https://platformio.org/install/ide?install=vscode) 📚)

## Git :octocat: 

We recommend using VSCode's built-in Git client, as it requires the least 3rd party software 🤖.

1. 🔽 **Download** a copy of [git](https://git-scm.com/downloads) (this is also needed for `PlatformIO`)
2. Install `git`, click **yes** to the default options (there are a **LOT** 💯)
3. IMPORTANT! Make sure you select this option during install, it adds git to PATH which is necessary for VScode cloning (the next step). 
<img src="https://raw.githubusercontent.com/AlessandroAU/ExpressLRS/master-dev/img/git_path_option.png" width=50%>


## Cloning
* In VSCode open the `command pallete` (using `Cmd+Shift+P` on MacOS or `Ctrl+Shift+P` on Windows)
* Enter `Git: Clone` 

<img src="https://cdn.discordapp.com/attachments/738450139693449258/771844893642457128/Screen_Shot_2020-10-30_at_2.15.56_PM.png" width=100%>

* Click that! 👈 
* Then, enter ExpressLRS Repo URL -> `https://github.com/AlessandroAU/ExpressLRS.git` 💻 
* Choose a folder for ExpressLRS. 📂 

## ✅ Done, toolchain installed! 

🤜 [Next Up: Flashing-ExpressLRS](Flashing-ExpressLRS)
