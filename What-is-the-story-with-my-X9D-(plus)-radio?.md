For quite some time we had the impression that the X9D+ radio works well with high baud rates, needed for ExpressLRS.
However some users report it's not working as it should. Like:
* ExpressLRS Lua script just shows `Connecting...`
* ExpressLRS Lua script shows instable behaviour, especially on the higher packet rates.

(The ExpressLRS Lua top bar should always show a stable 0:[user selected packet rate])

What do we suspect might be the issue?

Maybe the X9D+ radio also suffers from a slow inverter circuit that messes up the 400000 baud UART signals.
As you maybe know, for the Taranis QX7(S) you can do the [Crossfire inverter mod](https://blog.seidel-philipp.de/fixed-inverter-mod-for-tbs-crossfire-and-frsky-qx7/) or select a lower baud rate in the Hardware menu (Page 6/7) of OpenTX.

But what about a fix for the X9D+ ?

Well, the final verdict is not out yet, but you might try any of the following.
* Do a harware mod as well on your X9D+ as you can read all about here in [PR# 59](https://github.com/EdgeTX/edgetx/pull/59) from EdgeTX.
* Download [THIS](https://heatermeter.com/dl/elrs/) OpenTX version, based of a recent 2.3.12 nightly build and enable `ONEBIT`
