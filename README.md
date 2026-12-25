# FRESHDATA RELAY V2.1 REV D

Altium Designer hardware files for the FRelay v2.1 Rev D board, a battery-powered wireless relay built around the RAK3172 LoRa module.

## Main parts

- RAK3172 module with an SMA antenna connector
- USB-C with an FT232RNL USB-to-serial converter
- BM70 and HM-11 Bluetooth modules
- M24M01E EEPROM and SP3485 RS-485 transceiver
- 87 mm x 78 mm FR4 board, 1.6 mm thick

## Files

| Path | Purpose |
|---|---|
| `FRelay v2.1 Rev D.PrjPcb` | Altium project; open this first |
| `*.SchDoc` | Schematic sheets |
| `FRELAY v2.1 Rev D.PcbDoc` | PCB layout |
| `FRelay v2.1.pdf` | Schematics as PDF |
| `Production/` | Gerber files, bill of materials, pick-and-place data and production notes |

The PDF also shows Bluetooth (`BLE`, `BLE2`, `BLE3`) and `RS485` sheets whose source files are not in this repository.
