# SPS MCU UART Protocol

Frame format:

| Field | Size | Value |
|---|---:|---|
| SOF0 | 1 | `0xA5` |
| SOF1 | 1 | `0x5A` |
| version | 1 | `0x01` |
| seq | 1 | request sequence |
| msg_type | 1 | command/response/telemetry/OTA |
| device_id | 1 | target device |
| command_id | 1 | command |
| payload_len | 2 | little-endian |
| payload | N | binary payload |
| crc16_ccitt | 2 | little-endian, over version through payload |

Message types: `0x01 COMMAND`, `0x02 RESPONSE`, `0x03 TELEMETRY`, `0x04 ERROR`, `0x10 OTA_START`, `0x11 OTA_BLOCK`, `0x12 OTA_END`, `0x13 OTA_ABORT`, `0x7E PING`, `0x7F PONG`.

Response payload starts with:

| Field | Size |
|---|---:|
| status_code | 1 |
| error_code | 2 little-endian |
| optional data | N |

Status codes: `OK=0x00`, `ACCEPTED=0x01`, `BUSY=0x02`, `ASSUMED_SUCCESS_OPEN_LOOP=0x03`, `UNSUPPORTED=0x04`, `FAIL=0x05`.

Important device IDs: `SYSTEM=0x00`, `PROJECTOR=0x01`, `LIGHT=0x02`, `CURTAIN=0x03`, `SCREEN=0x04`, `AC_IR=0x05`, `OTA=0x06`, `RELAY_RAW=0x07`.

OTA payloads:

`OTA_START`: `version u32`, `image_size u32`, `crc32 u32`, `target_slot u8`.

`OTA_BLOCK`: `offset u32`, `block_index u32`, `block_crc16 u16`, `data`.

`OTA_END`: no payload. A successful response means metadata is set to pending and the MCU is ready for reboot.
