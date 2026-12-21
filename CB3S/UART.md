# Treatlife DP10 CB3S-revision UART protocol

Verified from this unit's UART traffic, functional tests, and the exact-product
Tuya app panel captures on 2026-12-20. The module is CB3S-like, but the chip is
**BK7238**. These findings apply to product ID `uw479nzzvmtpppps`, product
`DP10-T1-3S_YY`; do not assume the older ESP8266 model has identical behavior.

DP101 and DP105 below are **verified app payload formats**. Their captures
come from the exact-product virtual device; scheduled execution on the physical
dimmer was not tested. No ESPHome schedule controls were implemented.

## UART and framing

- Module TX **P11**, module RX **P10**; cross TX to the dimmer MCU's RX.
- **115200 baud, 8N1**. This appliance rate was confirmed on mains.
- Standard Tuya MCU framing:

```text
55 AA | version:u8 | command:u8 | payload_length:u16be | payload | checksum:u8
```

The checksum is the low eight bits of the sum of all preceding frame bytes.
Module requests use version `00`; observed MCU frames use `03`.
Datapoint writes use command `06`; ordinary reports use command `07`.
Each datapoint inside the command payload has this wrapper:

```text
dp_id:u8 | type:u8 | data_length:u16be | data
```

Multiple datapoints can occupy one frame. RAW schedule bytes described below
are the `data` field, without this wrapper or the outer frame. Tuya cloud logs
display RAW data as **Base64**; decode it before constructing UART data.

For example, DP105 is ID `69` hex, RAW type `00`. Its six-byte data wrapper is
`69 00 00 06 <six bytes>`. DP101's ID is `65` hex.

The MCU product reply was
`{"p":"uw479nzzvmtpppps","v":"2.0.0","m":0}`. The MCU also requested local
time with command `1C`. Time synchronization behavior for schedules was not
investigated.

## Datapoints

| Decimal ID | Wire type | Data | Meaning |
| --- | --- | --- | --- |
| 1 | BOOL `01` | One byte, `00`/`01` | Load off/on; physically verified. |
| 2 | VALUE `02` | Four-byte unsigned big-endian, 10–1000 | Brightness; visually verified. Nominal percentage is raw / 10. |
| 3 | VALUE `02` | Four-byte unsigned big-endian, 10–1000 | Minimum brightness; MCU clamping verified. |
| 4 | ENUM `04` | One byte: 0 LED, 1 incandescent, 2 halogen | All values accepted; labels verified from exact-product schema. Bulb-specific behavior not tested. |
| 101 | RAW `00` | Variable; see below | Combined Wake up / Go to sleep routine list. |
| 102 | VALUE `02` | Four-byte unsigned big-endian, 0–86400 | Countdown **seconds**, zero cancels. Countdown and switch-off physically verified. |
| 103 | VALUE `02` | Schema range 10–1000 | Schema calls this brightness sent while the light is off; not observed/tested on this MCU. |
| 104 | VALUE `02` | Four-byte unsigned big-endian: 0 or 1 | Indicator: 0 opposite load, 1 follows load; visually verified. |
| 105 | RAW `00` | Variable; see below | Away mode: random on/off within a scheduled window. |

The cloud schema's countdown maximum of 1440 and DP104 scaling do not match
the tested MCU behavior. Use the functional findings above. Full test evidence
is in [VERIFICATION.md](VERIFICATION.md).

## Weekday masks

Combine selected days with bitwise OR (equivalently, add distinct day values).

| Day | Hex | Decimal |
| --- | --- | --- |
| Sunday | `01` | 1 |
| Monday | `02` | 2 |
| Tuesday | `04` | 4 |
| Wednesday | `08` | 8 |
| Thursday | `10` | 16 |
| Friday | `20` | 32 |
| Saturday | `40` | 64 |
| Every day | `7F` | 127 |

All individual bits were captured in DP105. Monday + Tuesday (`06`) and
every day (`7F`) were also captured. DP101 independently confirmed Monday,
Tuesday, and Sunday + Saturday (`41`). Bit 7 has no established meaning.

## DP101: Wake up / Go to sleep

Schema code `wake_up`, app log name `wake-up`. Both routine types share one
datapoint and one list:

```text
00 | count:u8 | record[0] | ... | record[count - 1]
```

The initial `00` is a fixed observed prefix; its semantic name is unknown.
Each record is **seven bytes**:

| Record offset | Size | Meaning |
| --- | --- | --- |
| 0 | 1 | Flags: bit 0 enabled; bit 1 selects Wake up rather than Go to sleep. |
| 1 | 1 | Weekday mask. |
| 2 | 1 | Start hour, numeric 24-hour clock. |
| 3 | 1 | Start minute. |
| 4 | 2 | Brightness, unsigned big-endian; captured 503 and 1000. Product brightness scale is 10–1000. |
| 6 | 1 | Fade duration in minutes. |

Observed flags: `03` enabled Wake up, `02` disabled Wake up, `01` enabled
Go to sleep. Disabled Go to sleep is predicted as `00` from the bit layout,
but was not separately captured. Higher flag bits are unknown.

The app asks for start and end; the payload stores **start plus duration**,
not an end clock time. Durations of 10 and 20 minutes were captured. Wake up
gradually turns the light on; Go to sleep is the fade-out routine. The exact
brightness meaning during physical sleep execution was not tested.

### Captured examples

Enabled Wake up, Sunday + Saturday, 18:47 → 19:07, 100% brightness:

```text
Base64: AAEDQRIvA+gU
Hex:    00 01 | 03 41 12 2F 03 E8 14
```

`12` = 18 hours, `2F` = 47 minutes, `03 E8` = 1000 brightness, `14` =
20 minutes. This is one record, so the total length is 2 + 7 = 9 bytes.

Disabled Wake up followed by enabled Go to sleep, both Tuesday, 07:13 →
07:33, 100% brightness:

```text
Base64: AAICBAcNA+gUAQQHDQPoFA==
Hex:    00 02 | 02 04 07 0D 03 E8 14 | 01 04 07 0D 03 E8 14
```

Deleting the Wake up record left the Sleep record's flag unchanged:

```text
Base64: AAEBBAcNA+gU
Hex:    00 01 | 01 04 07 0D 03 E8 14
```

A brightness-only change from displayed 50% to 100% changed `01 F7` (503)
to `03 E8` (1000). Do not assume the rounded app slider label serializes as
exactly percentage × 10 at intermediate positions.

### List handling and remaining boundaries

Send the **complete list**, preserving both Wake up and Go to sleep records
when changing one. Count transitions 1 → 2 → 1 were captured. The expected
nonempty length is `2 + 7 × count`.

The app's clear-all payload for DP101 was not captured; do not infer it from
DP105. The physical MCU's original idle report was `00 00 00`, which does not
fit the two-byte-header interpretation for a zero-record app list. The maximum
routine count, supported duration limits, overnight behavior, and reserved
fields remain unspecified. Schema RAW max length is 128, not a tested routine
count limit.

## DP105: Away mode

Schema code `random_time`, app log name `离家模式`. The panel describes random
light on/off operation during the selected window.

For a nonempty list, concatenate **six-byte records with no list header or
count**:

```text
record[0] | record[1] | ...
```

| Record offset | Size | Meaning |
| --- | --- | --- |
| 0 | 1 | Enabled: `00` disabled, `01` enabled. |
| 1 | 1 | Weekday mask. |
| 2 | 2 | Start time, unsigned big-endian minutes since midnight. |
| 4 | 2 | End time, unsigned big-endian minutes since midnight. |

Convert time using `minutes = hour × 60 + minute`. Unlike DP101, DP105 stores
the **end time**, not a duration, and uses minute-of-day integers rather than
separate hour/minute bytes. Nonempty list length is `6 × routine_count`.

### Captured examples

Enabled Tuesday, 20:17 → 22:43:

```text
Base64: AQQEwQVT
Hex:    01 04 04 C1 05 53
```

`04 C1` = 1217 minutes = 20:17; `05 53` = 1363 minutes = 22:43.
Changing only start to 20:18 incremented `04 C1` to `04 C2`; changing only
end to 22:44 incremented `05 53` to `05 54`.

Two routines: disabled every-day 20:18 → 22:44, then enabled Saturday
11:55 → 13:55:

```text
Base64: AH8EwgVUAUACywND
Hex:    00 7F 04 C2 05 54 | 01 40 02 CB 03 43
```

The second record has `02 CB` = 715 minutes and `03 43` = 835 minutes.
Adding it preserved the entire first record without adding a header.

Enabled Wednesday, **23:40 → 00:20 across midnight**:

```text
Base64: AQgFjAAU
Hex:    01 08 05 8C 00 14
```

The app accepts end < start to encode an overnight window. Thursday-only
and Friday-only edits produced `ARAFjAAU` and `ASAFjAAU`, changing only the
day byte to `10` and `20`. Which calendar day owns the after-midnight part
of execution was not determined.

### Clearing and constraints

Deleting every Away routine sends a **special two-byte empty-list value**:

```text
Base64: AAA=
Hex:    00 00
```

This differs from a disabled six-byte record. Preserve the complete list when
editing or deleting an individual routine.

The app requires a window longer than 30 minutes according to its validation
message; the exact boundary was not tested. A 40-minute overnight window was
accepted. Maximum routine count and random switching cadence were not
determined. Schema RAW max length is 128, not a tested routine count limit.
The physical MCU's original idle report was `06 00 00`; its relationship to
the app's `00 00` clear command is unknown.

## Evidence

- Exact-product schema: `private/tuya-product-schema.json`.
- Sequential app capture payloads and requested settings:
  `private/virtual-panel-captures.json`.
- Original MCU status/product traffic: `private/mains-uart-115200-query.json`.
- Physical datapoint tests: [VERIFICATION.md](VERIFICATION.md).
- Firmware investigation and capture history: [DP101-DP105.md](DP101-DP105.md).

The virtual device's Report entries echo app Publish entries; they are not
an additional independent hardware observation. App formats above are based
on controlled changes to the panel fields.
