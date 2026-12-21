# Treatlife DP10 — CB3S revision

This DP10 has a CB3S-like Wi-Fi module, a **BK7238** processor with **2 MiB
flash**, and a separate Tuya dimmer MCU. Serial probing and the stock
bootloader fingerprint confirmed the chip identification.

The older [ESP8266 revision](../ESP8266/UART.md) is documented separately.

## Hardware and ESPHome

| Item | Value |
| --- | --- |
| ESPHome board target | `generic-bk7238-tuya` |
| Module UART TX | P11 |
| Module UART RX | P10 |
| Dimmer MCU connection | 115200 baud, 8N1 |
| Tuya product | `DP10-T1-3S_YY` |
| Tuya product ID | `uw479nzzvmtpppps` |

Use the BK7238 target rather than `cb3s`/BK7231N. See [esphome.yaml](esphome.yaml)
for the configuration reference.

ESPHome supports the dimmer, minimum brightness, bulb/dimming mode, countdown,
and indicator mode. Wake/Sleep and Away routines are exposed as read-only RAW
diagnostics; their app formats are documented, but schedule controls were not
implemented. Disable serial logging on the UART used by the Tuya connection.

## Serial flashing and reset

**Disconnect mains before connecting a USB serial adapter.** Use 3.3 V UART
levels and 115200 baud for serial flash access.

On this assembled board, **CEN measured approximately 0.2 ohms to 3.3 V**.
Do not short CEN to ground: it shorts the supply and caused the USB adapter
to disconnect during bring-up.

To enter the bootloader, start ltchiptool and power-cycle the board's 3.3 V
supply while keeping the USB adapter connected. Dumping and flashing succeeded
with this procedure at 115200 baud.

## Backup and research files

The original full-flash backup is
`private/dp10-stock-full-20261220-145200.bin` (2,097,152 bytes).
SHA-256: `d900ac996f198fc97d73e0acc818ffd961ba2930774ce612cbac1f109c3b4736`.

Firmware backups, captures, Ghidra projects, and credentials belong in the
ignored `private/` directory.

## Documentation

- [UART.md](UART.md): UART framing, datapoint definitions, and verified app
  encodings for Wake/Sleep and Away routine lists.
- [VERIFICATION.md](VERIFICATION.md): functional tests and observations.
- [DP101-DP105.md](DP101-DP105.md): firmware investigation and app-capture history.
