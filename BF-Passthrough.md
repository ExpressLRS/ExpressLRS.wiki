![Other-Banner](https://raw.githubusercontent.com/AlessandroAU/ExpressLRS/master-dev/img/other.png)
# Updating through BF Passthrough

Once you have Flashed ELRS onto your receivers they can be conveniently updating using the passthrough feature of Betaflight (and similar FC FW). This is a relatively simple process.  
1. Open VSCode and go to the PlatformIO tab in the sidebar.  
2. Plug in your FC to your computer, but do NOT connect to betaflight configurator.  
3. Select `env:YOUR_RX_via_Betaflight_Passthrough` and hit upload  
4. That's it!

## Troubleshooting

- If it fails to flash (may display a success message but has errors show up above the final success output), check if it is flashing the correct COM. Sometimes an ethernet adapter on your motherboard will populate a COM port, which will confuse the script and it will attempt to flash to that COM. 
   - The solution that could work would be manually editing the `UARTUpload.py` and `BetaflightinitPassthrough.py` files in `src/python`.
   - Another possible solution could be [changing the COM to a higher number](http://www.co2meters.com/Documentation/AppNotes/AN134-Change-COM-Ports.pdf) for the unnecessary COMs 
- Sometimes the boot jumper or button must be used while powering up the receiver.
