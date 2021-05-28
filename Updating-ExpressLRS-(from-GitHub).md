![Setup-Banner](https://raw.githubusercontent.com/AlessandroAU/ExpressLRS/a5ba7ae0a72c8f6bc77f1fd3cffc7b8dd438e07a/img/software.png)
# Updating ExpressLRS from GitHub
You've cloned the repository and are now wondering how to get new updates down the line? Then this document is meant for you!  
Here's a primer on how to keep your local copy of the repository up-to-date.

Note that during the current pre-release development it's necessary to update both the TX and RX at the same time

## Method 1: The Clean Way - Fetch & Reset
Probably the **easiest and least troublesome method**, however, it'll **overwrite any changes you've made** to your local copy. :warning:

1. Open the terminal  
You can either straight up open `bash/cmd` and navigate to your project folder **or** open an integrated terminal in VSCode:  
   * Open the `command pallete` (using `Cmd+Shift+P` on MacOS or `Ctrl+Shift+P` on Windows)  
   * Enter: `Create New Integrated Terminal`  
![Screenshot command palette - creating new terminal](https://i.imgur.com/GfTOrNN.png)


2. In the terminal, type: `git fetch -pu && git reset --hard origin/master`  
This will get you the latest version and destroy any local changes you've made.


## Method 2: The lazy way - Commit, Pull & Merge
The advantage this method has over the first method is that all your changes to the user_defines.txt (or any other file, for that matter) will get merged together with any new updates. There's a *possibility* that, if changes are too big, you **could end up with a merge conflict**. If that doesn't appeal to you, stick to the first method.
1. Commit your changes to your local repository  
   * In VSCode open the `command pallete` (using `Cmd+Shift+P` on MacOS or `Ctrl+Shift+P` on Windows)  
   * Enter: `Git: Commit`  
VSCode will tell you that there are **unstaged changes** and ask if you want to add them to the commit. **Confirm** this! This will just commit your changes to the user_defines.txt to your **local** repository. No worries, you're not overwriting anything on github! :octocat:
2. Open the terminal, how-to is detailed in method 1
3. In the terminal, type: `git pull -f`  
This will pull a new revision of the remote repository to your own local repository and automatically merge it with your own changes.

# Actual Updating
Afterward, just flash your RX/TX using your preferred method (Remember, for RX you can use [Betaflight Passthrough](https://github.com/AlessandroAU/ExpressLRS/wiki/BF-Passthrough) after having flashed ExpressLRS once.)

If you have ESP-based hardware, you can also use [WiFi updating](https://github.com/AlessandroAU/ExpressLRS/wiki/WIFI-Updating) using the UART firmware.

# UART Updating
In case you need to update your for example Happy Model EP1 and EP2 RX by UART (USB-RS232) with a FTDI programmer.
![FTDI programmer 3.3 volt](http:\\www.jupacreations.com\elrs\rs232-usb ftdi converter.JPG)

Make sure you follow the next steps.

![Connections Happy Model EP1-EP2](http:\\www.jupacreations.com\elrs\HM-ep1.jpg)

* 1] Connect the programmer and receiver RX with TX and TX with RX (cross wired connection)
* 2] Select 3.3 volt on the programmer (5 volt will brick your receiver)
* 3] Short the BOOT pad with the GND pad.
* 4] Power the FTDI programmer to an USB port.
* 5] Release the short.
* 6] The yellow LED will be lit constant.
* 7] In the Configurator select the correct "_UART" target and click "build & flash".