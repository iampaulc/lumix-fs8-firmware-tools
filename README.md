# lumix-fs8-firmware-tools

Firmware reverse-engineering, decryption, unpacking, repacking, and Ghidra 12.2 MN103S C decompilation for **Panasonic Lumix DMC-FS8** (`FS7__110.bin`, v1.10 (0x0110)).

> Part of the **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** project.

## Firmware Summary

| Field | Value |
| :--- | :--- |
| **Camera Model** | Panasonic Lumix **DMC-FS8** (Model ID: `FS7`) |
| **SoC / Architecture** | Venus Engine (MN103S / AM33, `mn10300:LE:32:default`) |
| **Firmware File** | `FS7__110.bin` (v1.10 (0x0110)) |
| **Container** | `UPD\0` `encMode=1 / hashMode=2` (MT19937 XOR + MD5) |
| **Partitions** | 11 partitions (100% bit-for-bit verified) |
| **Program VMA** | `0x55be0000` |
| **Support Status** | **CFW-FULL** (Decrypt, Unpack, Repack, Re-encrypt) |
| **Decompiled Functions** | **4,966** (Ghidra 12.2 Headless, `decompiled/fs8_program_all.c`) |

## Usage

```bash
node open-camera-firmware.mjs info FS7__110.bin
node open-camera-firmware.mjs decrypt FS7__110.bin FS7__110_DEC.bin
node open-camera-firmware.mjs unpack FS7__110_DEC.bin decrypted_partitions/
```
