# Treatlife DP10 UART

The ESP8266 variant uses UART0 at 9600 baud, 8N1, with GPIO1 as TX and
GPIO3 as RX. The ESP sends heartbeat request `55 aa 00 00 00 00 ff`.
After reflowing the RX connection, the MCU replied `55 aa 03 00 00 01 01 04`
and reported DP 1 and DP 2. ESPHome's MCU Responding sensor monitors these
heartbeat replies and turns off after 45 seconds without one.

Three quick presses of the physical button produced the MCU-to-ESP frame
`55 aa 03 05 00 01 00 08` on this unit. This is `WIFI_SELECT` (`0x05`) with
payload `0x00` for EZ pairing. ESPHome acknowledged the command and sent
`WIFI_STATE` (`0x03`) updates with payloads `00`, `02`, `03`, and `04`. The MCU
acknowledged each update and replied to the next heartbeat.

The stock ESP8266 backup contains a cached Tuya schema at decrypted flash
offset `0x7d01a`. Ghidra's Xtensa disassembly identified the storage routine
and the generic datapoint parser. CRC-32 matched on all five decrypted
storage sectors. The schema marks all six datapoints as read/write.

| DP | Tuya type | Schema values | Meaning |
| --- | --- | --- | --- |
| 1 | Boolean (`0x01`) | Off/on | Load switch. The stock schedule stores DP 1 as a boolean. |
| 2 | Value (`0x02`) | 10–1000, step 1 | Brightness. |
| 3 | Value (`0x02`) | 10–1000, step 1 | Minimum brightness. |
| 4 | Enum (`0x04`) | `0` LED, `1` incandescent, `2` halogen | Dimming mode by bulb type. |
| 101 | Raw (`0x00`) | Byte payload | Meaning and format unresolved. |
| 102 | Value (`0x02`) | 0–1440, step 1 | Countdown in minutes is plausible. Function and units are unverified. |

The firmware indexes the schema's enum array with the one-byte UART value.
The DP10 template corroborates the DP 2 and DP 3 assignments. A separate
DP10 with a BK7231T Wi-Fi module reported DP 101 as three raw bytes and
DP 102 as a four-byte value, with both at zero in the published capture.
The ESP8266 schema establishes their types, while the capture is evidence for
that other unit's wire behavior.
[Tuya dimmer definitions](https://developer.tuya.com/en/docs/iot/dimmer?id=Kaof8t7swwnrm) ·
[DP10 template](https://templates.blakadder.com/treatlife_DP10.html) ·
[BK7231T DP10 UART capture](https://www.elektroda.com/rtvforum/topic3993247.html)
