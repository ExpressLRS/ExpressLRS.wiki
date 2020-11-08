# Inverter mod to enable 400k baud **2018 Version ONLY**

To allow `400000` baud in OpenTX, you need to add a pullup resistor to the inverter for S-Port: 
- Connect a **500 Ohm resistor** between the `3.3V` and inverter pin as per the picture
- The X9D **only** does `400k` and **does not** allow lowering the baud rate to 115200
- The QX7 can be switched between `400k` and 115200 baud rates in the OpenTX hardware menu.  ELRS will work fine on `115200`, but if you use `400k` the inverter mod is required on the R9M **AND** on the [QX7](https://blog.seidel-philipp.de/fixed-inverter-mod-for-tbs-crossfire-and-frsky-qx7/).

<img src="https://raw.githubusercontent.com/AlessandroAU/ExpressLRS/master-dev/img/FrSky%20R9M%20(2018%20model)%20resistor%20mod.png" width="100%">