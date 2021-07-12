![Software-Banner](https://raw.githubusercontent.com/AlessandroAU/ExpressLRS/a5ba7ae0a72c8f6bc77f1fd3cffc7b8dd438e07a/img/software.png)

Jupa Creations has created a great guide for flashing the FM30, so this page is mostly an overview of the process and other information. ➡️ [ExpressLRS with SIYI FM30 TX and RX](http://www.jupacreations.com/ExpressLRS_with_SIYI_FM30_TX_and_RX-23-4-2021.pdf) ⬅️ 

# Flashing FM30 TX

The only way to flash the FM30 series is using STLINK. Luckily, their pads are pretty generous on the TX and easy to connect. Note this is a one-way process, there is no returning to the stock firmware after flashing.

![TX Flashing](https://user-images.githubusercontent.com/677183/111034272-cbcd2980-83e2-11eb-889c-bfa684dfb8f5.JPG)

* Connect wires to SWDIO, SWCLK, NRST, and GND to the header points on the TX. Attach 5V to the VCC pad, not the 3.3V pad!
* Connect the other side to an STLINK programmer
* Flash using the `FM30_TX_via_STLINK` environment
* If the flash fails with "Unable to connect to target device" (not "No STLINK found!") it is likely your STLINK clone does not have the RST line connected, but you can trigger the needed reset manually with a little more effort. The reason this is needed is that SIYI have disabled "Software Reset" to protect you from stealing their firmware binary.
  * First verify your wiring 
  * Make sure the TX board is powering up (the LEDs light up)
  * Use the [STM32CubeProgrammer](https://www.st.com/content/st_com/en/products/development-tools/software-development-tools/stm32-software-development-tools/stm32-programmers/stm32cubeprog.html) or [STLINK GUI](https://www.st.com/en/development-tools/stsw-link004.html) to connect see next step.
  * Before you press CONNECT. Short the RST line from the TX to GND. Press CONNECT and quickly remove the wire from the GND pad.
  * If it works, the GUI will tell you that the board is readout protected and must be disabled. Do this.

## Updating FM30 TX

Updating the TX is a lot easier and can be done via DFU without needing an STLINK.

* Remove the module from your handset. ⚠️ DO NOT plug in USB while the module is still in the handset. There is no protection to prevent connecting the USB's power directly to your handset.
* Hold the button on the FM30 TX. Plug in USB. There should be a "ExpressLRS DFU bootloader" device. If not, the STM32 DFU drivers may need to be installed.
* Flash using the `FM30_TX_via_DFU` environment
* Note that the process **always reports failure** but this occurs after flashing, so check for the message "File downloaded successfully", not what follows it:
```
Download        [======================== ]  97%        46080 bytes
Download        [=========================] 100%        47340 bytes
Download done.
File downloaded successfully
Invalid DFU suffix signature
A valid DFU suffix will be required in a future dfu-util release!!!
Error during download get_status
*** [upload] Error 74
```

## TX functionality

* 100mW output power 500Hz
* Green LED: Power, Red LED: Connected to RX
* The button does nothing at this time
* The 16 pos switch does nothing at this time
* The bluetooth module is currently disabled but will be enabled in 1.1 for sending CRSF telemetry (tested and working with Android Telemetry Viewer). No, the bluetooth can not be used as a bluetooth HID joystick, it is serial only.
* There is a second antenna input inside the TX, but this is not used either. ExpressLRS does not support transmitter antenna diversity. I have put an FrSky wire antenna inside the case to have no external antenna, but it reduces RSSI by at least 10dBm and becomes slightly deaf when the handset is between the module and the model, so I don't think this is a great idea but hey if you have a better idea let us know.

# Flashing FR Mini RX (FM30 Mini)

What ExpressLRS calls the "FM30 Mini RX" is actually called the "FR Mini" RX. Sorry that is my bad. Flashing the RX is a little more challenging due to the smaller pads that need to be soldered to, but the procedure is the same. This also is a one-way trip, there is no returning to stock firmware after flashing.

![RX Flashing](https://user-images.githubusercontent.com/42233240/105626341-4b9d3580-5e2f-11eb-8b77-9ec8f9bd90be.jpg)

* Connect wires to DIO (SWDIO), CLK (SWCLK), RST, and GND to the header points on the RX. Attach 5V to the VIN pad on the pinheader, not the VDD pad on the RX!
* Connect the other side to an STLINK programmer
* Flash using the `FM30_RX_MINI_via_STLINK` environment

## FR Mini RX to Flight Controller

Power wires go to VIN and GND pinheader pins as expected. Unfortunately, we can not use the OUT pin on the Mini's pinheader to send data to the flight controller. This pin is unidirectional. Solder wires to the TX2 and RX2 pads. Note that the 0402 resistors adjacent to each pad are connected to them, so one end of them is also a valid soldering target. Recommended: ziptie the TX/RX wires to the power wires to provide strain relief.

## RX functionality

* Currently the best long-range Team2.4 RX, as the RX has the same RF blocks as the TX
* 100mW full power telemetry
* +12.5dB LNA (amplifier) on the receive side
* Antenna diversity supported in ExpressLRS 1.0. Enable USE_DIVERSITY to use both, else just the left antenna will be used (looking at the side with the IPEX connectors with the antennas furthest away from you).
* Debug logging sent out OUT pin at 420000 baud
* Voltage range 3.3V to 5.5V. The LDO is _extremely_ low drop out, with just a handful of millivolts of drop so powering with 3.3V via the VIN pin is fine, no real need to bypass the regulator for low voltage operation. There may be an insignificant increase in output power if powered from 3.35V?
* RSSI, UAV, and TX3/RX3 pads not used

# FR Mini RX as TX

The RX has the same RF components as the TX does, making it a possible candidate for a small 100mW TX module. STLINK initial firmware programming, OpenTX .elrs file for updates. Until this is merged into ExpressLRS mainline, you must flash the TX with [fm30-rx-as-tx branch](https://github.com/CapnBry/ExpressLRS/tree/fm30-rx-as-tx). Wiring to the JR Module Bay requires only 3 pins (JR pins are starting from the top down)
JR Module Pin | FR Mini Pin | Description
|--|--|--|
| CPPM | None | |
| Heartbeat | None | |
| VMain | VIN | Use the VIN pin on the pinheader (middle pin), 3.3-3.4V. Do not connect directly to handset battery voltage-- this will burn out the 3.3V regulator even at 10mW output. The LDO has a very small dropout voltage, so there's not much benefit to bypassing this soldering directly to the VDD pad on the programming header. Use either a 3.3V boost converter (to raise voltage from 1S provided by the handset) or 3.3V buck converter (to lower 2S or 3S handset voltage). Expect over 250mA current draw in practice at 100mW. |
| GND | GND | Use either the GND pin on the pinheader (outermost pin) or the GND pad on the programming header.
| SPORT | TX2 | Use the TX2 pad on the receiver and remove the 4.7K pullup resistor. Without removing the resistor, the module will work okish as a transmitter, but firmware updates through OpenTX will fail with NoSync

![FR Mini RX as TX Wiring](https://cdn.discordapp.com/attachments/738450139693449258/864205774251229224/frmini-rx-as-tx-wiring.jpg)

# Technical Information

* SIYI FM30 TX pinouts reverse-engineered pinouts and information [Support for SIYI FM30 TX](https://github.com/ExpressLRS/ExpressLRS/issues/381) #381
* SIYI FR Mini RX reverse-engineered pinouts and information [SiYI Rx compatability](https://github.com/ExpressLRS/ExpressLRS/issues/308) #308
* SIYI FM Mini RX as TX is a planned feature for ExpressLRS 1.1 and will be a good fit for Lite radios

# Linux Flashing

Before both the TX and RX can be flashed using the `st-flash` utility used by PlatformIO on Linux, the STM32 chip must have its "Readout Protection" (RDP) disabled, which was set by SIYI at the factory to make our lives more difficult. If you do not disable readout protection you'll get this cryptic error when flashing:
```
2021-07-06T21:08:42 ERROR flash_loader.c: flash loader run error
2021-07-06T21:08:42 ERROR common.c: stlink_flash_loader_run(0x8000000) failed! == -1
stlink_fwrite_flash() == -1
```
The only way I know of to disable the RDP is to use the STM32CubeProgrammer for Linux, or use a Windows VM / machine to use the ST-LINK.exe GUI / CLI to clear the RDP.
![STM32CubeProgrammerSteps](https://cdn.discordapp.com/attachments/798006228450017290/862145434311196682/unknown.png)
* Click the "Connect" button to connect to the ST-LINK device. You'll probably get a popup error **Error: Data read failed**. That's normal. If it says it can't connect or no device is present, you'll have to figure that out first.
* Click the "OB" button on the left.
* Expand the "Read Out Protection" section.
* Select RDP = "AA"
* Click the "Apply" button at the bottom.
* You should get a message indicating the "Option bytes successfully programmed". If so you're good to go. Click "Disconnect" at the top and flash from PlatformIO now. You can also flash directly from this GUI if you have the binaries and know their target addresses.