## TreatLife-DP10-Reverse-Engineering

The TreatLife DP10 is a popular smart (Tuya) dimming outdoor/indoor outlet that you can buy on Amazon. 
Normally it works with Tuya, but as one of those weirdos running a local server, I was not tolerating that. 

I actually had one of these long before I even knew what ESPHome was, back in 2020! That older hardware model was based on the ESP8266. 
Personally, I'd avoid that model generation because of the restore mode limitations. If ESPHome ever gives the ability to restore using NVS or FlashDB, then we're talking.
However, the newer MCU does have more features, which are nice.

The newer model (purchased in Dec 2026) uses a Tuya CB3S and a Beken BK7238, which has FlashDB.

Neither were read/write locked, which is very nice. ESPHome config examples are in the respective hardware folders.