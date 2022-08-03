All tests performed at constant 8.00V input, 500Hz 1:128. To estimate maximum theoretical battery life, divide battery capacity (Wh) by Total wattage (W) from table. e.g. 900mAh * 2S * 3.7V = 6.66Wh / 2.62W (for Zorro 10mW) = 2.54 hours
![image](https://user-images.githubusercontent.com/677183/154974958-0dbf35c3-e8c3-459b-8617-a28a1b852a4a.png)

## Taranis Q X7
Baseline (no RF) Backlight 20 = 0.384W, Backlight 0 = 0.360W

### HappyModel ES24TX Pro Series
| TX power | Total | Module Only |
|--|--|--|
| 25mW | 2.320W | 1.936W |
| 50mW | 2.480W | 2.096W |
| 100mW | 2.720W | 2.336W |
| 250mW | 4.160W | 3.776W |
| 500mW | 4.800W | 4.416W |
| 1000mW | 6.240W | 5.856W |

### SIYI FM30 TX
| TX power | Total | Module Only |
|--|--|--|
| 10mW | 0.960W | 0.576W |
| 25mW | 1.000W | 0.616W |
| 50mW | 1.080W | 0.696W |
| 100mW | 1.240W | 0.856W |
| 250mW (150mW actual) | 1.440W | 1.056W |

## RadioMaster TX16S
Baseline (no RF) backlight 1/3rd 1.520W. Backlight 0 = 1.200W, Backlight 1 = 1.240W, Backlight full = 2.480W

### Internal ELRS (TX16S MK II ver 0)
| TX power | Total | Module Only |
|--|--|--|
| 10mW | 2.800W | 1.280W |
| 25mW | 2.840W | 1.320W |
| 50mW | 2.960W | 1.440W |
| 100mW | 3.120W | 1.600W |
| 250mW | 3.520W | 2.000W |

## RadioMaster Zorro 
Baseline (no RF) Backlight 20 = 0.728W, Backlight 0 = 0.640W, Backlight 100 = 1.096W
Backpack 0.360W idle

### Internal ELRS
| TX power | Total | Module Only (backpack off) |
|--|--|--|
| 10mW | 2.62W | 1.532W |
| 25mW | 2.72W | 1.632W |
| 50mW | 2.80W | 1.712W |
| 100mW | 2.96W | 1.872W |
| 250mW | 3.44W | 2.352W |

## RadioMaster TX12 MarkII 
Baseline (no RF) Backlight 20 = 0.696W, Backlight 0 = 0.632W, Backlight 100 = 1.128W

### Internal ELRS
| TX power | Total | Module Only (with backpack on) |
|--|--|--|
| 10mW | 2.06W | 1.36W |
| 25mW | 2.14W | 1.45W |
| 50mW | 2.26W | 1.57W |
| 100mW | 2.44W | 1.74W |
| 250mW | 2.74W | 2.05W |

## Jumper T-Lite V2
Because the radio uses 1S battery, the supplied voltage was set to 4.0v. Other parameters were set the same (500Hz 1:128).

Baseline (no RF) Backlight 0 = 0.392W, Backlight 50 = 0.588W, Backlight 100 = 0.820W

### Internal ELRS
| TX power | Total | Module Only |
|--|--|--|
| 10mW | 0.86W | 0.468W |
| 25mW | 0.93W | 0.536W |
| 50mW | 1.00W | 0.608W |
| 100mW | 1.16W | 0.764W |


# Effect of Module configuration
The following tests compare the power consumption of modules with various hardware configurations, at min/max telemetry ratios. When the module receives a telemetry packet, it does not emit RF radiation; therefore, a more frequent telemetry rate (up to 1:2) will reduce power consumption. Note: 1/128 telemetry ratio was not different from no telemetry within the accuracy of the measuring device (10 mA resolution).

A bench power supply powered the modules exclusively, regulated at 7.4V. The tests were performed on 500Hz packet rate, ELRS v2.2. 

### HappyModel ES24TX (with an additional fan always on)
The fan consumed about 350 mW additionally. This module equips a backpack, but no OLED screen.

| TX power | Telemetry Off | Telemetry 1:2 |
|--|--|--|
| 10 mW | 1.628 W | 1.258 W |
| 25 mW | 1.702 W | 1.332 W |
| 50 mW | 1.776 W | 1.406 W |
| 100 mW | 1.924 W | 1.406 W |
| 250 mW | 2.220 W | 1.628 W |

### Namimno Flash OLED version
The fan was turned on when >250mW power, consumed 350 mW. This module equips a backpack and an OLED screen, which is a maximally equipped one in the current market.

| TX power | Telemetry Off | Telemetry 1:2 |
|--|--|--|
| 25 mW | 1.554 W | 1.036 W |
| 50 mW | 1.776 W | 1.184 W |
| 100 mW | 1.924 W | 1.258 W |
| 250 mW | 3.108 W | 2.146 W |
| 500 mW | 3.774 W | 2.516 W |
| 1000 mW | 4.218 W | 2.738 W |

### Vantac 2.4GHz ELRS TX
This module has no fan, no backpack, and no OLED. This module could be considered as a bare minimum ELRS module.

| TX power | Telemetry Off | Telemetry 1:2 |
|--|--|--|
| 10 mW | 0.740 W | 0.518 W |
| 25 mW | 0.814 W | 0.518 W |
| 50 mW | 0.888 W | 0.592 W |
| 100 mW | 1.184 W | 0.740 W |
| 250 mW | 1.628 W | 0.962 W |

### Jumper Aion Nano TX
This module has no fan, no backpack, but has an OLED screen.

| TX power | Telemetry Off | Telemetry 1:2 |
|--|--|--|
| 10 mW | 0.888 W | 0.518 W |
| 25 mW | 0.962 W | 0.518 W |
| 50 mW | 1.036 W | 0.592 W |
| 100 mW | 1.110 W | 0.666 W |
| 250 mW | 1.480 W | 0.814 W |
| 500 mW | 2.294 W | 1.332 W |