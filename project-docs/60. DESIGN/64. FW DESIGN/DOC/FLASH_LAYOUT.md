# SPS MCU V2 Flash Layout

STM32F401CCU6 flash sectors:

| Region | Address | Size | Sector |
|---|---:|---:|---|
| Bootloader | `0x08000000` | 16 KB | 0 |
| Metadata | `0x08004000` | 16 KB | 1 |
| App Slot A | `0x08008000` | 96 KB | 2, 3, 4 |
| App Slot B | `0x08020000` | 128 KB | 5 |

Slot A is intentionally limited to 96 KB by `linker/app_slot_a.ld`. Current app build is far below that limit. Slot B is larger because STM32F401 sector 5 is a single 128 KB sector.

Metadata contains active slot, confirmed slot, pending slot, rollback slot, image size, image CRC32, version and boot attempt counter. Bootloader verifies pending image CRC32 before jumping. If the pending app does not confirm after reboot, bootloader rolls back after the configured attempt count.
