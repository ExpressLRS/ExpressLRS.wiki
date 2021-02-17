![Software-Banner](https://raw.githubusercontent.com/AlessandroAU/ExpressLRS/a5ba7ae0a72c8f6bc77f1fd3cffc7b8dd438e07a/img/software.png)

# WiFi Updating for ESP-based Hardware

1. Build your firmware with PIO's "build" option
2. Put your device in wifi updating mode 📶 
   a. For TX, open LUA script on the handset and select "WiFi Update"
   b. For RX, power the receiver by plugging in a battery or USB and wait for LED to be blinking fast 🙈 
3. Connect to the wifi network from your computer with the password `expresslrs` (if it doesn't show up, try moving the hardware right next to the computer's wifi antenna) 
4. Open a browser tab and navigate to `http://10.0.0.1`
5. Click "Choose File"
6. Select `firmware.bin` from your latest build(eg: ...ExpressLRS\src\.pio\build\[target]\firmware.bin)
7. Click "Update"
8. Wait till the page refreshes and your URL bar says 10.0.0.1/update (it'll look like the page is frozen for a bit)
9. Reboot TX/RX 

Done! You now have the latest version of ELRS on your hardware. Go Fly! 🚁