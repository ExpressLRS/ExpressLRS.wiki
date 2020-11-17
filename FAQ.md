![FAQ-Banner](https://raw.githubusercontent.com/AlessandroAU/ExpressLRS/master-dev/img/faq.png)
# 915/868mhz FAQ

* ## Why ExpressLRS?

ExpressLRS is competing with some of the best commercial solutions out there, but all are expensive 🙁. Well, eLRS is not 😄, it can be set up for around 60$ (Using second-hand r9 hardware). It also is better than many (higher sensitivity, lower latency👌)

* ## Is it better than the commercial solutions?

It is faster than most links out there with the lowest latency of 6.5ms (at 200hz). At 50hz 1W it is capable of ranges 30km+ (The tested record so far is 30km)

*  ## How do I flash the r9m module?

Currently, there are 2 good options: using the STlink V2 or using openTX. (Opentx is a lot easier 😉)

* ## How do I flash the receiver?

Right now there are 4 options but 3 currently work for flashing the bootloader. STlink V2 (bootloader ☑️), FTDI (bootloader ☑️), betaflight passthrough (bootloader ✖️), openTX on radio via the module bay (bootloader ☑️). We ARE working on making a pull request with BF for adding ”bootloader flash support“ so soon flash it with the BF passthrough will be possible

* ## What does RQLY, TQLY, RSSI x2, SNR x2, and VBAT mean?
    uplink_RSSI_1;
   uplink_RSSI_2;
    uplink_Link_quality;
    uplink_SNR;
    
  
  
    
    downlink_Link_quality;
    downlink_SNR;
