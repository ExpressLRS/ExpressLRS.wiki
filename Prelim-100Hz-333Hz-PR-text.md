### Two new modes
* 100Hz Full - Lora SF7 (-112dBm sensitivity) Range = 150Hz LoRa mode. Ideal for general use servo output where every channel is full resolution. Great for new users coming from traditional systems, and the go-to mode for fixed wing with or without a flight controller.
* 333Hz Full - Lora SF5 (-105dBm sensitivity) Range = 500Hz LoRa mode. For aerobatic helicopters, 3D fixed wing pilots, and surface RCers who want to get the most of their insanely expensive servos.

### Selectable channel count
* 8ch mode - 8ch (CH1-CH4 and CH6-CH9) are sent 10-bit at the selected rate, along with AUX1 in 1-bit for arming
* 12ch mode - CH1-CH4 are sent 10-bit at the selected rate, along with AUX1 in 1-bit. CH6-CH13 are sent 10-bit at half rate

### Improved telemetry bandwidth
At our standard rate (4Hz telemetry) the current modes only have 10 bytes of telemetry bandwidth per second. The fatter packet means we can send ~2.4x more data per second at the basic rates. These modes also do not require a dedicated telemetry slot for LinkStats. The LinkStats is part of the telemetry package and therefore the RX can tell if the TX received the LinkStats-- it is now tranferred reliably. If the previous LinkStats is not acked then a fresh LinkStats will be sent in the next telemetry package, if it is acked then the extra bandwidth will be returned to the advanced telemetry pool for use in transferring FC telemetry.

### Always includes TPwr
The TX power level is included in the uplink packet in all Full modes, not just limited to Wide switch mode any more.

### Why half Rate Round Robin sucks
The simplest way to add more fullres channels is to just to halve our effective rate and just rotate though all the channels, right?!
* Our current OTA packet is 60% payload, 40% overhead
* Each packet transmission has also has overhead on our side, requiring around 200-400us of turnaround time between packets
* The smaller payload is reduced even further by our own protocol overhead, meaning an 8 byte OTA packet is only 5 bytes of telemetry payload
0.6 OTA x 0.8 tock slack x 0.625 protocol overhead -> 30% of each period is spent actually transferring usable data and the 70% is overhead. If we want to send 8 full channels, we'd have to split that in half, and 12 channels would reduce it to a third. 

A fatter packet just works better since all those overheads listed above are fixed per packet.
0.75 OTA x 0.8 tock slack x 0.77 protocol overhead -> 46% of time used actually transferring data or more than a 50% improvement in raw bandwidth. For transferring 8 full channels, that a 100% improvement over 500Hz with round robin!

### Downside
There's no denying that a packet that can be transferred more quickly is slightly more robust to random interference than a larger one. The technical term is putting all your eggs in one basket. In practice this doesn't appear to be significant, and nobody is complaining that our current lower rate modes perform worse, right?

### Y U NO make rate slower
This is not about range, this is about precision. What good is a 10-bit channel going to do for smoothness when it is operating at 30Hz or less? SF7 is a good balance between update rate and range-- 4dBm more sensitive than our 250Hz mode that has done 40km. The encoding was chosen to give 12ch at 100Hz+50Hz, or 8ch all at 100Hz. Upping to SF8 would mean 12ch at 34Hz for just 3dBm more sensitivity.

## Implementation Details

### Built on 1421
#1421 "OTA packets to use structure instead of direct byte handling" was used as the base for this PR.

### Prevent switch mode change while connected
It makes sense to put a check on the RX to prevent a switchmode change while connected, so this PR supercedes #1540 "More switchmode guard" and prevents the change.

### Switch mode changed to 1 bit
The OTA for even our regular modes has been changed to only be 1 bit for the switch mode, down from 2. We have so many RF modes that we needed more space in the sync packet and honestly I don't even think we need two switch modes on regular ELRS. Wide switch mode is now the default too. The 8ch/12ch flag is sent in every packet in full mode, so switch mode is irrelevant for full mode.

### Sync channel moved to (N/2)+1
The sync channel is at FHSS Hops / 2 currently, but our OTA structure is a different so I wanted to break compatibility with 2.0 systems and reduce the chance of them connecting. This can be removed if we can come up with something better, since it is possible that a 2.0 system can see a 3.0 syncspam packet and misinterpret it still.
