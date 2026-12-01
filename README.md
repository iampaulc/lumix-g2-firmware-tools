# Panasonic Lumix DMC-G2 - Full Firmware Reverse Engineering, Decompilation & Modding Toolkit

Complete reverse engineering and full **Ghidra MN103S C decompilation (6,768 functions / 274,242 lines of C)** for the **Panasonic Lumix DMC-G2** (v1.10, MN103S / AM33, uITRON RTOS), powered by our universal **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`lumix_fw_tool.mjs`).

## Highlights

- **Firmware Format (Raw Plaintext M4/3)**:
  - Container format: **Raw plaintext MN103S firmware image** (no `UPD\0` encryption wrapper — direct flash image).
  - MD5: `dcde6bc0614116304e96aef1065dbe9e`.
  - SHA-256: `ad6cc6acaa57ca6a08cdcde5c109a695eaad3aa628082e31355d96790ef3965f`.
- **Full C Decompilation Included (`decompiled/g2_program_all.c`)**:
  - `G2___V11_DECRYPTED.bin` mapped at exact SDRAM execution base **`0x40000000`** (`mn10300:LE:32:default`).
  - **6,768 functions** decompiled (**99.93% clean**, **274,242 lines of C**, ~6.45 MB) + searchable index (`decompiled/functions_index.txt`).

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `lumix_fw_tool.mjs` | Universal zero-dependency CLI ([open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)) |
| `decompiled/g2_program_all.c` | Full Ghidra 12.2 C decompilation of `G2___V11_DECRYPTED.bin` (`@0x40000000`) |
| `decompiled/functions_index.txt` | Address, size, and name index of all discovered functions |
| `G2___V11.bin` | Official v1.10 firmware image |
| `G2_MODDING_BLUEPRINT.md` | Memory map, SDRAM base & modding targets |
| `HANDOFF.md` | Quick-start guide to resume modding on any PC |
| `ghidra_scripts/ExportAllC.java` | Headless Ghidra 12.x C export script |

---

## Quick Usage

```bash
node lumix_fw_tool.mjs wrap-elf G2___V11.bin g2_program.elf auto
```
