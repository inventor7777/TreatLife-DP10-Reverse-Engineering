# DP10 BK7238 datapoint verification

Tested on the assembled unit on mains, 2026-12-20. The module was initially
called CB3S; chip probing and the original bootloader identify **BK7238**.
Firmware target: `generic-bk7238-tuya`. Appliance UART: P11 TX, P10 RX,
**115200 baud, 8N1**, confirmed with checksum-valid packets in both directions.

| DP | Type | Function / configuration | Evidence and limits |
| --- | --- | --- | --- |
| 1 | Boolean | Load on/off, integrated into the dimmer light | Physical button changed DP 1 false → true → false. Explicit UART writes also switched it and read back correctly. |
| 2 | Value | Brightness, raw scale 10–1000; linear ESPHome percentage | 200 → 800 → 200 → 1000 read back exactly. User observed dim → bright → dim → full, no flicker. MCU clamps requests below DP 3. |
| 3 | Value | Minimum brightness, raw 10–1000, displayed as 1–100% | A brightness request of 10 was clamped to 100, then 300, then 100 as DP 3 changed. Endpoints 10 and 1000 were accepted. The user did not observe this stage visually; clamping is established from MCU reports. |
| 4 | Enum | Dimming mode: 0 LED, 1 Incandescent, 2 Halogen | All three enum values were written/read back with the load off and the original 0 restored. Labels come from the original DP10 schema and related Treatlife documentation; electrical waveforms and alternate bulb loads were not measured. |
| 102 | Value | Countdown, **seconds**, 0 cancels; configured 0–86400 | Value 5 reported 5 → 4 → 3 → 2 → 1 → 0 at about one-second intervals and switched DP 1 off. A 86400-second setting read back as 86398 after about two seconds; it was immediately cancelled. The older unit's minutes label must not be reused. |
| 104 | Value, not Enum | Indicator Mode: 0 Opposite Load, 1 Follow Load | Written and read back in both load states; user visually confirmed that 1 follows and 0 opposes. Config uses native Tuya select `int_datapoint: 104`. |
| 101 | Raw, 3 bytes observed | Wake-up; read-only raw diagnostic | Exact-PID schema code `wake_up`. Observed `00 00 00`; byte encoding unverified, no writes. |
| 105 | Raw, 3 bytes observed | Away/random-time mode; read-only raw diagnostic | Exact-PID schema code `random_time`, name Away mode. Observed `06 00 00`; byte encoding unverified, no writes. |

No writable control is exposed for the unresolved raw payload encoding.
The [exact-product schema lookup](DP101-DP105.md) subsequently established
DP101 as wake-up and DP105 as away mode. The deployed entity names still
say Unidentified; no firmware/config changes were made during that lookup.

The dimmer does not set `min_value_datapoint`: that option would synchronize
its own minimum to the MCU at startup and compete with the separately exposed
Minimum Brightness setting. The MCU retains and enforces DP 3 itself.

## Evidence

Private captures and test harnesses are in `private/`:

- `mains-uart-115200-query.json`: handshake and complete eight-DP status dump.
- `mains-uart-115200-button-confirm.json`: physical button correlation.
- `brightness-test.json`: brightness commands, readbacks, and restored state.
- `minimum-test.json`: minimum-floor clamping.
- `indicator-test.json`: both indicator modes in both load states.
- `countdown-test.json` and `countdown_five-test.json`: expiry and tick timing.
- `limits-test.json`: minimum endpoints, 24-hour timer acceptance and cancellation.
- `mode-test.json`: accepted bulb-mode enum values with the load off.

Each functional test queried the initial settings and restored the tested
values in a `finally` block. All seven saved final snapshots matched their
baselines for DPs 1, 2, 3, 4, 102, and 104. Original state after these tests:
load off, brightness 100, minimum 100, mode 0, countdown 0, indicator mode 1.

One MCU quirk: a bulk status query can return countdown 0 while a countdown is
active. Subsequent unsolicited per-second reports contain the running value.
The five-second expiry was verified from these unsolicited reports and DP 1's
automatic transition to off, rather than relying on a single status query.

## Enabled firmware and runtime verification

The active YAML passed ESPHome MCP validation. Install compilation
`901a1285dba5` and OTA upload `fad6c489636b` both completed successfully.
ESPHome 2026.12.1 build time: 2026-12-20 15:55:16 -0600; deployed config hash:
`0d08a3da`. Dashboard discovery subsequently confirmed the unit online at
192.168.50.60 with that deployed hash and no pending configuration changes.

An encrypted native API connection enumerated all seven configured entities
and received their states after restart, saved in
`private/enabled-entity-states.json`: Dimmer off at 10%, Minimum Brightness 10%,
Countdown 0 s, Dimming Mode LED, Indicator Mode Follow Load, and raw diagnostics
`00:00:00` / `06:00:00`. These are runtime state checks; functional write and
visual evidence is described in the table above. Native entity commands were
not separately exercised after installation.

## Supporting references

- [Original local DP10 schema](../ESP8266/UART.md): bulb-mode labels and old-model ranges.
- [DP10 Tasmota configuration](https://templates.blakadder.com/treatlife_DP10.html): brightness and minimum mapping.
- [Independent DP10 UART capture](https://www.elektroda.com/rtvforum/topic3993247.html): same eight IDs/types and indicator behavior.
- [Related Treatlife dimmer configuration](https://aaronredding.com/esphome-treatlife-smart-dimmer-switch-ds02s/): bulb-mode and indicator conventions; not a substitute for unit-specific tests.
