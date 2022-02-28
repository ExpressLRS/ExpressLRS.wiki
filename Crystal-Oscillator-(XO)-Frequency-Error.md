In ExpressLRS, the generation of RF signals relies on an external clock source, such as a crystal oscillator (XO). For example, an ExpresLRS 2.4GHz module has an SX1280/1281 RF transceiver chip with a 52 MHz XO. Theoretically, XO is expected to be 52 MHz exactly to generate an accurate 2.4GHz RF signal. However, a real-world XO has deviation for various reasons, such as manufacturing error and ambient temperature.

With LoRa modulation, slight frequency errors could be compensated. For example, ExpressLRS 2.4GHz modules at 500Hz link speed allow frequency error up to 200 kHz. In other words, the cumulated error from TX/RX modules should not exceed 200 kHz.

<img width="927" alt="TX/RX frequency mismatch" src="https://user-images.githubusercontent.com/12195507/155923027-7eda810e-d874-432e-ac87-7833870f50f9.png">

Real-world TX and RX modules deviate from the reference frequency, depending on the quality of XO used and circuit design. Despite that, if the frequency difference is within a certain threshold, they can communicate to each other (working pair #1 and #2 in the picture). However, the last malfunctioning TX/RX pair will not communicate.

We measured the frequency deviation of RX modules from various makers and samples. In the graph, 0 is the reference frequency, and the amount of frequency deviation is shown as the bars. Closer to zero is better. More than 200 kHz deviation is considered to be *out of tolerance*.

<img width="1109" alt="frequency errors of various RX modules" src="https://user-images.githubusercontent.com/12195507/155923143-4e879b4d-d71c-45fa-a121-ea7d0632e17e.png">

There are a few interesting points in the graph.

1) All three samples from JHEMCU have significantly deviated more than other makers. A TX module at the reference frequency will not bind to JHEMCU #3 (yellow bars). Also, a TX module with a slight positive frequency deviation will not bind to JHEMCU #1 and #2 as well.
2) Ambient temperature changes the operating frequency of a module. In the graph, Jumper Aion RX (blue bars) and JHEMCU #3 (yellow bars) were chilled and heated, and their operating frequencies were changed around +- 50 kHz.
3) A few makers added extra load capacitors to XO, which lowered their operating frequencies. In this graph, Matek (pink and green bars) and Jumper (blue bars) modules were shipped with the extra load caps. Removing them shifted the frequency to the higher side.

To conclude, XO frequency error is unavoidable. However, a careful circuit design and good-quality parts can control the error within the tolerable amount. Some manufacturers are known to deviate more than others (e.g., JHEMCU units, which are rebranded and sold as Flywoo, HiYounger as well). It is advised to avoid untrusty makers.