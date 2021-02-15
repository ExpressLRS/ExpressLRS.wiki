![Setup-Banner](https://raw.githubusercontent.com/AlessandroAU/ExpressLRS/master-dev/img/quick-start.png)
# Updating ExpressLRS from GitHub
You've cloned the repository and are now wondering how to get new updates down the line? Then this document is meant for you!  
Here's a primer on how to keep your local copy of the repository up-to-date.

Note that during the current pre-release development it's often necessary to update both the rx and tx together to keep them compatible, so keep in mind that if you update your tx you may have to update all of your rx to match.

## Method 1: The clean way - Fetch & Reset
Probably the **easiest and least troublesome method**, however it'll **overwrite any changes you've made** to your local copy.

1. Open the terminal  
You can either straight up open bash/cmd and navigate to your project folder or alternatively, open an integrated terminal in VSCode:  
   * Open the `command pallete` (using `Cmd+Shift+P` on MacOS or `Ctrl+Shift+P` on Windows)  
   * Enter: `Create New Integrated Terminal`  
![Screenshot command palette - creating new terminal](https://i.imgur.com/GfTOrNN.png)


2. In the terminal, type: `git fetch -pu && git reset --hard origin/master-dev`  
This will get you the latest version and destroy any local changes you've made.


## Method 2: The lazy way - Commit, Pull & Merge
The advantage this method has over the first method is that all your changes to the user_defines.txt (or any other file, for that matter) will get merged together with any new updates. There's a *possibility* that, if changes are too big, you **could end up with a merge conflict**. If that doesn't appeal to you, stick to the first method.
1. Commit your changes to your local repository  
   * In VSCode open the `command pallete`
   * Enter: `Git: Commit`  
VSCode will tell you that there are **unstaged changes** and ask if you want to add them to the commit. **Confirm** this! This will just commit your changes to the user_defines.txt to your **local** repository. No worries, you're not overwriting anything on github!
2. Open the terminal, how-to is detailed in method 1
3. In the terminal, type: `git pull -f`  
This will pull a new revision of the remote repository to your own local repository and automatically merge it with your own changes.

# Actual Updating
Afterwards just flash your RX/TX. (Remember, for RX you can use [Betaflight Passthrough](https://github.com/AlessandroAU/ExpressLRS/wiki/BF-Passthrough) after having flashed ExpressLRS once.)

If you have ESP-based hardware, you can also use [WiFi updating](https://github.com/AlessandroAU/ExpressLRS/wiki/WIFI-Updating) using the UART firmware.