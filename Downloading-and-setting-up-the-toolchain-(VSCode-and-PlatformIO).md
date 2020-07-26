# Toolchain

ExpressLRS is written in C++ using the Arduino framework. Rather than use the Arduino IDE (which let's face it, is pretty clunky), we use [platformio](https://platformio.org/) which is a plugin for [vscode](https://code.visualstudio.com/).

## Downloading and Installing the toolchain
1. Download a copy of [vscode](https://code.visualstudio.com/) for you specific OS.
2. Open vscode,and click on the "Extensions" icon in the toolbar on the right (see [Managing Extensions](https://code.visualstudio.com/docs/editor/extension-gallery) for more info).
3. In the search box, enter "platformio", and install the extension (see [the pio install docs](https://platformio.org/install/ide?install=vscode) for more info).

All done, toolchain installed!

# First Build

1. Using your favourite git tool, clone the ExpressLRS [repo](https://github.com/AlessandroAU/ExpressLRS.git). After cloning is complete, make sure you checkout the right branch. At the time of writing that would be 'master-dev', but you may want to confirm which branch to use by asking on our Discord. At the command line "git checkout master-dev".
2. When you first launch vscode, you should see the platformio home page in a tab. Select the "Open Project" button, and navigate to the ExpressLRS repo directory, then into the src folder (i.e. /ExpressLRS/src/), then press the Open button.
3. Edit the file /ExpressLRS/src/user_defines.txt to define user specific variables.
4. In the toolbar on the left, click the "PlatformIO" icon, which will show the list of tasks.
5. Under "PROJECT TASKS", click the "Build" row. This will run the build (compile) for all supported targets.
6. After a few minutes, you should see the passing build results in the terminal panel.
