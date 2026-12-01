# Panasonic Lumix DMC-G2 - Reverse Engineering & Modding Blueprint

- **Firmware**: `G2___V11.bin` (v1.10, 17825826 bytes)
- **MD5**: `dcde6bc0614116304e96aef1065dbe9e` (verified)
- **SHA-256**: `ad6cc6acaa57ca6a08cdcde5c109a695eaad3aa628082e31355d96790ef3965f`
- **SDRAM VMA**: `0x40000000`
- **Ghidra 12.2 C**: **6,768 functions** (99.93% clean, 274,242 lines, 6.45 MB)

## Partitions (1)

| # | Name | File Offset | Size | Flash Address |
| :--- | :--- | :--- | :--- | :--- |
| `00` | `raw_firmware` | `0x0` | `0x1100022` (17408 KB) | `0x40000000` |

## X-Ray Scan

```text
Raw plaintext MN103S firmware image (no UPD container wrapper).
```
