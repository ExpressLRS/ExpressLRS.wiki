For quite some time we had the impression that the X9D(+) radio works well with high baud rates, needed for ExpressLRS.
However some users report it's not working as it should with ExpressLRS. Like:
* ExpressLRS Lua script just shows `Connecting...`
* ExpressLRS Lua script shows instable behaviour, especially on the higher packet rates. (e.g. 250/500Hz)

(The ExpressLRS Lua top bar should always show **a stable 0:[user selected packet rate]**)

What do we suspect might be the issue?

Maybe the X9D(+) radio also suffers from a slow inverter circuit that messes up the 400000 baud UART signals.
As you maybe know, for the Taranis QX7(S) you can do the [Crossfire inverter mod](https://blog.seidel-philipp.de/fixed-inverter-mod-for-tbs-crossfire-and-frsky-qx7/) or select a lower baud rate in the Hardware menu (Page 6/7) of OpenTX to fix the issue.

But what about a fix for the X9D(+) ?

Well, the final verdict is not out yet, but you might try any of the following.
* Do a harware mod as well on your X9D(+) as you can read all about here in [PR# 59](https://github.com/EdgeTX/edgetx/pull/59) for EdgeTX.
* Download [this OpenTX version](https://heatermeter.com/dl/elrs/), based on a recent 2.3.12 nightly build and enable `ONEBIT`
* Select `115200 baud` using the above OpenTX version. (ExpressLRS will lock you out on 500Hz packet rate, but below that rate might be stable now.)

The nice thing about the OpenTX build above is that it also adds two additional `Sync` lines to show the current OpenTX/UART behaviour.
![https://imgur.com/a/gkPEsBZ](Sync)
This will show in your Model memory (Page2/11) where you select the external module.
The first `Sync` line shows something like `L00002R04000u`. L and R indicates the microseconds of Lag and Rate.
The Lag is how much OpenTX is trying to compensate to nail the rate you selected. (Negative and positive values are OK, closer to zero is better.)
The R is just the Packet Rate you selected using the ExpressLRS Lua script.
The second `Sync` line shows something like `G11 C00 F00`. This stand for `G` (good packets), `C` (CRC error), `F` (Framing error)
Of course the goal is to have zero errors here. (Don't forget to power your vehicle so a link is established!)

* If this has helped you in any way (good or bad) with your X9D(+) radio, let us know on the ExpressLRS discord!
