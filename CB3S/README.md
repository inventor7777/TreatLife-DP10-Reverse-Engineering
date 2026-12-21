# Treatlife DP10 — CB3S revision

This unit was initially identified by its module as CB3S, but serial probing and
the stock bootloader fingerprint identify the actual chip as **BK7238**, with
2 MiB flash and a separate dimmer MCU. Use `generic-bk7238-tuya`, not `cb3s`.
The original ESP8266 DP10's observations are in `../ESP8266/UART.md`.

See [UART.md](UART.md) for this model's UART framing, datapoint map, and
verified app encodings for Wake/Sleep (DP101) and Away mode (DP105).

## Board-specific reset

CEN measured approximately 0.2 ohms to 3.3 V on this assembled board. Do not
short CEN to ground: this shorts the supply and caused the USB adapter to
disconnect. Enter the bootloader by starting ltchiptool and power-cycling the
board's 3.3 V supply while keeping the USB adapter connected. Flash access
was successful at 115200 baud using this procedure.

## Backup and analysis

The full stock backup is `private/dp10-stock-full-20261220-145200.bin`,
2,097,152 bytes. SHA-256:
`d900ac996f198fc97d73e0acc818ffd961ba2930774ce612cbac1f109c3b4736`.
Keep firmware, UART captures, analysis projects, and credentials private.

The application starts at raw flash offset 0x11000. Removing the documented
2-byte CRC framing following each 32-byte payload yields a coherent ARMv5
image with executable addresses beginning at 0x10000. The reset vector branches
from 0x10000 to 0x10040. No decryption was performed.

Ghidra 12.1.3 ARM:LE:32:v5t analysis, decompiled functions, scripts, and projects
are under `private/ghidra/`. The CRC-unframed image is
`private/app-without-crc.bin`. Relevant findings:

| Executable address | Finding |
| --- | --- |
| 0x000BDD80 | Initializes the generic Tuya MCU bridge. |
| 0x000CFF4C | Builds a two-rate UART probe list: 0x2580 (9600) and 0x1C200 (115200). |
| 0x000CFD78 | Reads `baud_cfg`, parses JSON field `baud`, and prioritizes the stored rate when available. |
| 0x000CFEC0 | Saves a successful rate under `baud_cfg` and transitions to the connected state. |
| 0x000D03B0–0x000D0408 | Processes a valid frame and logs `lock baud rate %d`. |
| 0x00074D58 | Loads a stored schema through the storage interface. |
| 0x000757EC | Allocates and parses the schema into runtime datapoint descriptors. |
| 0x000CF10C | Looks up the requested DP in the runtime descriptor table and builds a Tuya command 0x06 packet using its type and length. |

The captured stock module emitted valid 115200-baud Tuya requests. This does
**not** establish the working dimmer-MCU rate: the firmware probes both rates,
and no dimmer-MCU acknowledgment was established by these captures. The
adapter TX was still attached during the original captures; that connection
can affect MCU-to-module traffic. Interference was not proven.

No device-specific saved datapoint schema was recovered from plaintext data.
The later functional tests below established the usable mappings independently;
see [datapoint verification](VERIFICATION.md) for evidence and remaining limits.

## Current ESPHome configuration

Authoritative configuration: `/Volumes/config/esphome/treatlife-dp10-cb3s.yaml`.
A private snapshot is `private/esphome-candidate.yaml`; it contains an API key.

The Tuya integration and verified controls are **enabled and installed**:

- BK7238 target `generic-bk7238-tuya`; UART TX P11, RX P10, 115200 baud, 8N1.
- Dimmer light: DP 1 switch and DP 2 brightness, raw scale 10–1000.
- Minimum Brightness: DP 3, displayed as 1–100%.
- Dimming Mode: DP 4. All values accepted; bulb labels follow the old schema.
- Countdown: DP 102, **seconds**, 0–86400; 0 cancels.
- Indicator Mode: DP 104 integer, 0 Opposite Load, 1 Follow Load.
- DP 101 wake-up and DP 105 away/random-time mode: read-only RAW diagnostics.
  Their app payload formats are documented in [UART.md](UART.md), including
  multiple routines, day masks, times, and Away-list clearing. Deployed entity
  names still say Unidentified; schedule controls were not implemented.
- Serial logging disabled; UART debug shares the active Tuya receiver.
- `remote_shell: !remove` excludes the shared component's unsupported BK7238 backend.

See [VERIFICATION.md](VERIFICATION.md) for the functional tests, visual
observations, unverified details, and deployment evidence. The enabled config
passed MCP validation, compilation, and OTA installation on 2026-12-20.
Native API states confirmed all seven entities after restart, with the load
off, brightness and minimum at 10%, LED mode, countdown cancelled, and indicator
following the load.

## Historical bring-up notes

The following records describe earlier passive firmware and tests. They are
superseded by the current configuration and verification report above.

## First installation attempt — 2026-12-20

The supplied `private/treatlife-dp10-cb3s-firmware.uf2` targeted BK7231N/CB3S.
Serial connection identified BK7238. The write stopped at 0x28000 with no
response. Installation did not complete; do not treat the partial firmware as
bootable. The full original backup remains intact. Its first 257-byte CRC32
is 0xF42F8C32, matching bk7231tools' BK7238_T1_2_0_0 bootloader fingerprint.
The configuration was corrected to `generic-bk7238-tuya` before rebuilding.
The initial successful CB3S compilation above is historical and superseded.

## Corrected serial installation — 2026-12-20

Installed `private/updated-treatlife-dp10-cb3s-firmware.uf2`, verified by UF2
metadata as BK7238 / generic-bk7238-tuya, ESPHome 2026.12.1 / LibreTiny 1.14.0.
SHA-256: `2c0a90f29790a6d1ea8b2e799803c571dc8c9f83d0b9bc97f9866fa489a99a9f`.

ltchiptool flash write used /dev/cu.usbserial-0001 with linking and programming
both at 115200 baud, default CRC verification enabled. Connected at 57.066 s
after the user power-cycled 3.3 V. Programming completed successfully with exit
code 0 at 136.139 s (approximately 79 s after linking), with no retry/error lines.
The tool issued its firmware reboot at completion. Log:
`private/esphome-bk7238-flash.log`.

The shared basics package's remote_shell component was removed for this device
with `remote_shell: !remove`, as its Beken backend rejects BK7238. Other user
package edits were retained. The corrected config passed validation and
compilation (job a44a6a524ae4). Tuya controls remain disabled for passive UART logs.

Post-install verification: successfully connected through the encrypted ESPHome
API at treatlife-dp10-cb3s.local / 192.168.50.60. Runtime logs report ESPHome
2026.12.1 built 2026-12-20 15:13:09 -0600 and hardware UART1 TX11/RX10 at
9600 baud, 8N1. No incoming MCU UART data was captured during the 15-second
network log check. Datapoint mappings remain unverified.

## Standalone MCU verification — 2026-12-20

On mains, pressing the physical button turned the load on and off. At 9600 baud
only malformed bytes were captured (`private/mains-uart-9600.txt`). A baud-only
OTA changed UART to 115200 with Tuya controls still disabled; compilation
(job f129b11443a2) and upload (779d3ded895d) both succeeded. Runtime logs verified
115200 baud, and the MCU sent checksum-valid `55 AA 03 1C 00 00 1E` (local time request).

Using the existing `uart_write` API action, `private/query_mcu.py` sent only
heartbeat, product/mode/status queries, and a Wi-Fi-connected notification.
It never sends datapoint-write command 0x06. The resulting capture is
`private/mains-uart-115200-query.json`. Twenty checksum-valid MCU frames
were decoded, including these status datapoints (reported twice):

| DP | Wire type | Payload bytes | Reported value | Meaning status |
| --- | --- | --- | --- | --- |
| 1 | Bool (1) | 1 | false | Old-model load switch; physical correlation checked separately. |
| 2 | Value (2) | 4 | 100 | Old-model brightness; accepted range not established here. |
| 3 | Value (2) | 4 | 100 | Old-model minimum brightness; semantics/range not independently tested here. |
| 4 | Enum (4) | 1 | 0 | Old-model bulb type; enum labels not independently tested here. |
| 102 | Value (2) | 4 | 0 | Countdown interpretation remains unverified. |
| 104 | Value (2) | 4 | 1 | New to this unit's capture; unresolved. |
| 101 | Raw (0) | 3 | 00 00 00 | Unresolved. |
| 105 | Raw (0) | 3 | 06 00 00 | New to this unit's capture; unresolved. |

These replies confirm the UART wiring, 115200 appliance baud, Tuya protocol,
and listed datapoint IDs/types. They do not establish brightness limits or
resolve the extra datapoints. The normal firmware remains a passive logger;
the bounded host script supplies handshake/status queries only while running.

### Physical button correlation

`private/mains-uart-115200-button-confirm.json` captured a second manual on/off
cycle while the host supplied heartbeat queries every five seconds. Initially
DP 1 was false and DP 2 was 100. At capture time 42.139 s the MCU reported
DP 1 true and DP 2 value 99; at 47.834 s it reported DP 1 false and DP 2 still
99. All packets passed checksums. This confirms **DP 1 is the load switch**.
DP 2 is reported alongside switching, consistent with brightness, but these
observations do not establish its full scale or the minimum-brightness range.
No datapoint writes were sent. Tuya/light controls remain commented out.
