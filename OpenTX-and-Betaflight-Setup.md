# OpenTX
## CRSF Protocol
ExpressLRS uses the CRSF serial protocol to communicate between the transmitter and the TX module. To set this up, enter into your model settings, and on the "Model Setup" tab, enable your "External RF" and select "CRSF" as the protocol:
![](https://oscarliang.com/ctt/uploads/2018/03/setup-tbs-crossfire-tx-rx-micro-nano-taranis-betaflight-fc-internal-external-rf-mode.jpg)
![](https://oscarliang.com/ctt/uploads/2019/12/JUMPER-T16-EXTERNAL-RF-MODE-PROTOCOL-TBS-CROSSFIRE-CRSF.jpg)

## Serial Baud Rate
On some transmitters, the baud rate for comms between the opentx and the ExpressLRS module can be changed. The two rates available are 115200 and 400000. ExpressLRS supports both rates (auto switches to the correct rate on power up), however we have found that on the R9M modules, the inverter IC's that are used are not capable of reliably handling 400k baud. If you're using an R9M, select 115200 baud in OpenTX, or do the resistor mod described on the [Supported Hardware](https://github.com/AlessandroAU/ExpressLRS/wiki/Supported-Hardware) page.

## ADC Filter
![](https://fpvfrenzy.com/wp-content/uploads/2017/11/baud-rate.jpg)
The ADC filter is enabled by default in OpenTX, and is known to cause issues with RC Command data. This can result in "jagged" RC command responses in blackbox logs, caused by sequential RC packets that have the same command value (which were "smoothed" by the ADC filter).
We recommend turning the ADC filter OFF in OpenTX:
https://www.youtube.com/watch?v=ESr2H_EZ89Q