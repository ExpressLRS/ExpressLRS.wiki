ExpressLRS TX and RX modules generate RF signals based on an external clock source, such as a crystal oscillator (XO). For example, an ExpressLRS 2.4GHz module has an SX1280/1281 RF transceiver chip with a 52 MHz XO. Theoretically, XO is desired to be 52 MHz exactly to generate an accurate 2.4GHz RF signal. However, a real-world XO has deviation for various reasons, such as manufacturing error and ambient temperature.

Real-world TX and RX modules deviate from the reference frequency, depending on the quality of XO used and circuit design. Despite that, if the frequency difference is within a certain threshold, they can communicate to each other (working pair #1 and #2 in the picture). However, the last malfunctioning TX/RX pair will not communicate. In ELRS 2.4g@500Hz, the threshold is around 190 kHz.

<img width="927" alt="TX/RX frequency mismatch" src="https://user-images.githubusercontent.com/12195507/155923027-7eda810e-d874-432e-ac87-7833870f50f9.png">

We measured the frequency deviation of RX modules from various makers and samples. In the graph, 0 is the reference frequency, and the amount of frequency deviation is shown as the bars. Closer to zero is better. More than 200 kHz deviation is considered to be *out of tolerance*.

<img width="968" alt="A bar chart of frequency errors from various TX and RX modules" src="https://user-images.githubusercontent.com/12195507/163925580-58e2366f-e2ff-4cf5-aa56-9feb324f1086.png">


There are a few interesting points in the graph.

1) All three samples from JHEMCU have significantly deviated more than other makers. A TX module at the reference frequency will not bind to JHEMCU #3 (yellow bars). Also, a TX module with a slight positive frequency deviation will not bind to JHEMCU #1 and #2 as well.
2) Ambient temperature changes the operating frequency of a module. In the graph, Jumper Aion RX (blue bars) and JHEMCU #3 (yellow bars) were chilled and heated, and their operating frequencies were changed around +- 50 kHz.
3) A few makers added extra load capacitors to XO, which lowered their operating frequencies. In this graph, Matek (pink and green bars) and Jumper (blue bars) modules were shipped with the extra load caps. Removing them shifted the frequency to the higher side.
4) Overall frequency errors tend to shift toward the negative side. This might be caused by using XO designed for 8pF load, while the internal load capacitance of SX1280 is 10 pF.

To conclude, XO frequency error is unavoidable. However, a careful circuit design and good-quality parts can control the error within the tolerable amount.

Just to note, we've had some mismatching cases as follows:

 * JHEMCU (which are rebranded and sold as Flywoo, HiYounger as well) SP24S and EP24S units have frequently reported not being able to bind. (Their units tested here are bad as well)
 * A few cases were reported that Matek R24-D, R24-S, and Jumper Aion RX Mini units were not able to bind with some TXes (e.g., HappyModel ES24TX Pro). Removing the additional caps around 52 MHz XO solved the issue.

<img alt="The position of two caps to be removed" src="https://user-images.githubusercontent.com/45789971/148380518-4cf323d7-7741-4081-83c8-5e438a97b62d.png">

![jumper_aion_caps](https://user-images.githubusercontent.com/12195507/157823663-4f2f8982-0b6d-4626-b4c6-15ba4c24ffed.png)

How-to video:
https://youtu.be/gLLw2dC4Vt8

## Recommendation to ELRS hardware manufacturers
 - For SX1280/1281, use 52 MHz XO rated 10 ppm tolerance, 10 pF load capacitance.
 - Do not add unnecessary extra load capacitors.

## Testing TX RX Clock Offset
For 2.4Ghz users (900Mhz already does frequency correction), there is a way to determine the clock offset between TX and RX.

You'll need to use the [user defines section](https://www.expresslrs.org/3.0/software/user-defines/) in the configurator to add a define to enable a special debug mode. In addition to this debug mode flag, you should add any other user defines you need to get your TX/RX to connect. For example, this might look like:

```# For TX ONLY!
-DMY_BINDING_PHRASE="Squawk1200"
-DRegulatory_Domain_ISM_2400
-DENABLE_TELEMETRY
-DTLM_REPORT_INTERVAL_MS=320LU
-DFEATURE_OPENTX_SYNC
-DLOCK_ON_FIRST_CONNECTION
-DUART_INVERTED
-DDEBUG_FREQ_CORRECTION

# For RX ONLY!
-DMY_BINDING_PHRASE="Squawk1200"
-DRegulatory_Domain_ISM_2400
-DUSE_DIVERSITY
-DENABLE_TELEMETRY
-DTLM_REPORT_INTERVAL_MS=320LU
-DLOCK_ON_FIRST_CONNECTION
-DDEBUG_FREQ_CORRECTION
```

### Procedure

 - Using the configurator and user defines, include the `-DDEBUG_FREQ_CORRECTION` define for both TX and RX builds of any version of ELRS past v3.0.0 (Ie, V3.0.0 RC2)
 - After loading the new firmware on both TX and RX, go to the telemetry screen in your model settings on the TX side. Note the "RSNR" value. This is the relative difference between your TX and RX clocks.
 - *The closer this value is to 0, the better!*. Negative means the RX clock is slower than TX, positive means that it is faster.
 - +/- 20 ticks is nearly perfect. +/-60 ticks will still likely be completely fine, though not ideal. +/-70 ticks and further is marginal and not fit for flight. 