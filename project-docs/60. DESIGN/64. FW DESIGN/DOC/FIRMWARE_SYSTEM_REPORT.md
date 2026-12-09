# Bao cao he thong firmware MCU - Smart Podium System PCD

Ngay lap bao cao: 2026-06-01  
Du an: Smart Podium System - SPS  
Thiet bi: Podium Control Device - PCD  
MCU: STM32F401 Blackpill, device detected la STM32F401xD/E  
Firmware version: 0.2.0  
RTOS: FreeRTOS  
Toolchain: arm-none-eabi-gcc tu STM32CubeIDE 2.1.1  

## 1. Muc tieu firmware

Firmware MCU duoc xay dung de STM32F401CCU6/Blackpill thuc hien cac chuc nang real-time cho PCD:

- Nhan lenh tu Raspberry Pi/SBC qua UART1.
- Dieu khien projector qua UART2/RS232 theo dang lenh Epson ESC/VP21.
- Dieu khien relay den, rem, man chieu.
- Phat IR 38 kHz tren PA8 cho may lanh.
- Gui response va telemetry ve SBC.
- Ho tro OTA theo kien truc bootloader + metadata + app slot A/B.
- Co co che kiem tra CRC, pending boot, confirm image va rollback.

Firmware khong xu ly HMI, RFID, Web, Database hoac Wake-on-LAN. Cac phan do thuoc SBC/Raspberry Pi.

## 2. Cau truc source da hoan thien

Project hien tai la Makefile project co the import vao STM32CubeIDE nhu Makefile project va build bang PowerShell hoac External Tools.

Thu muc chinh:

| Thu muc | Noi dung |
|---|---|
| `app/` | App entry, config, protocol, error code, type chung |
| `drivers/` | Driver CMSIS/register-level cho clock, UART, GPIO relay, PWM IR, flash, watchdog |
| `middleware/` | Ring buffer, CRC16, CRC32, frame parser, command queue, timebase |
| `services/` | Dispatcher, telemetry, projector, relay, IR, OTA manager |
| `bootloader/` | A/B bootloader, flash, metadata, CRC, jump-to-app |
| `linker/` | Linker script app slot A va slot B |
| `tools/` | CLI UART SBC, pack OTA, CRC tool |
| `docs/` | Tai lieu pinmap, flash layout, protocol, build/flash, test plan |
| `Core/`, `Middlewares/` | Startup, CMSIS, FreeRTOS va file ho tro tu STM32Cube structure |

File runtime quan trong:

| File | Vai tro |
|---|---|
| `app/app_main.c` | Init he thong, tao FreeRTOS tasks, start scheduler |
| `app/sps_config.h` | Baudrate, timeout, flash layout, queue size, firmware version |
| `app/sps_board_config.h` | Pin map UART, relay, IR PWM |
| `app/sps_protocol.h` | Dinh nghia binary protocol SBC-MCU |
| `drivers/uart_ll.c` | UART1 SBC va UART2 projector bang register/CMSIS |
| `drivers/gpio_relay_ll.c` | GPIO relay active-high/active-low |
| `drivers/pwm_ir_ll.c` | PWM IR carrier 38 kHz tren TIM1 CH1/PA8 |
| `drivers/flash_ll.c` | Erase/write flash noi bo STM32 |
| `services/command_dispatcher.c` | Route command theo device_id |
| `services/relay_control_service.c` | Interlock, dead-time, auto-stop relay |
| `services/projector_service.c` | ESC/VP21 UART2 state machine |
| `services/ir_control_service.c` | IR queue, assumed AC state |
| `services/ota_update_manager.c` | OTA start/block/end/abort, verify CRC |
| `bootloader/boot_main.c` | Chon slot boot, pending image, rollback |
| `tools/sbc_uart_cli.py` | Tool test tu laptop/Raspberry Pi |
| `tools/ota_pack.py` | Dong goi `.bin` thanh `.spsfw` |

## 3. Cau hinh ky thuat firmware

Thong so trong `app/sps_config.h`:

| Hang muc | Gia tri |
|---|---:|
| System clock | 84 MHz |
| APB1 clock | 42 MHz |
| APB1 timer clock | 84 MHz |
| APB2 clock | 84 MHz |
| APB2 timer clock | 84 MHz |
| UART SBC | 115200, 8N1 |
| UART Projector | 9600, 8N1 |
| Telemetry period | 1000 ms |
| Relay dead-time doi chieu | 500 ms |
| Curtain auto-stop | 30000 ms |
| Screen auto-stop | 60000 ms |
| Projector default timeout | 3000 ms |
| Projector source timeout | 5000 ms |
| Projector power off timeout | 10000 ms |
| Projector power on timeout | 40000 ms |
| IR carrier | 38000 Hz |
| IR duty | 33% |
| Max frame payload | 512 bytes |
| UART RX ring | 1024 bytes |
| OTA block data | 192 bytes |
| Boot confirm stable time | 5000 ms |
| Pending boot max attempts | 1 |

## 4. Pin mapping

| Chuc nang | STM32 pin | Ngoai vi | Ghi chu |
|---|---|---|---|
| UART SBC TX | PA9 | USART1_TX | Noi toi RX cua FT232/SBC |
| UART SBC RX | PA10 | USART1_RX | Noi toi TX cua FT232/SBC |
| Projector TX | PA2 | USART2_TX | Noi toi RX cua MAX3232/projector gia |
| Projector RX | PA3 | USART2_RX | Noi toi TX cua MAX3232/projector gia |
| LIGHT_MAIN | PB12 | Relay 1 | Da test bang LED |
| CURTAIN_OPEN | PB13 | Relay 2 | Da test bang LED |
| CURTAIN_CLOSE | PB14 | Relay 3 | Da test bang LED |
| SCREEN_UP | PB15 | Relay 4 | Da test bang LED |
| SCREEN_DOWN | PA15 | Relay 5 | Da test bang LED |
| IR PWM | PA8 | TIM1_CH1 | Can logic analyzer/IR receiver de do tan so |

Macro `SPS_RELAY_ACTIVE_HIGH` dang de `1`, nghia la GPIO high thi relay/LED ON. Neu module relay that kich muc thap, doi macro nay thanh `0` roi build lai.

## 5. Kien truc RTOS

Firmware dung FreeRTOS scheduler va tao task tinh:

| Task | Vai tro | Bang chung source |
|---|---|---|
| `uart_parser` | Doc byte tu UART1 ring buffer, ghep frame, check CRC/version/length | `app/app_main.c` |
| `dispatcher` | Route command den projector/relay/IR/OTA/system | `services/command_dispatcher.c` |
| `projector` | Gui lenh ESC/VP21 qua UART2, doi `:`/`ERR`/timeout | `services/projector_service.c` |
| `ir` | Xu ly queue IR, phat raw pulses qua PA8/TIM1 | `services/ir_control_service.c` |
| `ota` | Xu ly OTA_START/BLOCK/END/ABORT, ghi flash, verify CRC | `services/ota_update_manager.c` |
| `telemetry` | Gui telemetry moi 1 s, confirm image sau 5 s chay on dinh | `services/telemetry_status_manager.c` |
| `watchdog` | Feed IWDG moi 500 ms | `app/app_main.c`, `drivers/watchdog_ll.c` |

ISR khong thuc hien xu ly nang. UART ISR chi dua byte vao ring buffer. Parser/dispatcher/service chay trong task.

## 6. Giao thuc SBC <-> MCU

Frame binary:

| Truong | Kich thuoc | Gia tri |
|---|---:|---|
| SOF0 | 1 byte | `0xA5` |
| SOF1 | 1 byte | `0x5A` |
| version | 1 byte | `0x01` |
| seq | 1 byte | Sequence |
| msg_type | 1 byte | COMMAND/RESPONSE/TELEMETRY/OTA/PING |
| device_id | 1 byte | SYSTEM/PROJECTOR/LIGHT/... |
| command_id | 1 byte | Lenh theo tung device |
| payload_len | 2 byte LE | Do dai payload |
| payload | N byte | Du lieu |
| crc16_ccitt | 2 byte LE | Tinh tu `version` den het payload |

Device da implement:

| Device | ID | Trang thai |
|---|---:|---|
| SYSTEM | `0x00` | Da test ping/status |
| PROJECTOR | `0x01` | Da implement, chua test hardware UART2 |
| LIGHT | `0x02` | Da test bang LED |
| CURTAIN | `0x03` | Da test bang LED |
| SCREEN | `0x04` | Da test bang LED |
| AC_IR | `0x05` | Da test command path, chua do song 38 kHz |
| OTA | `0x06` | Da test hop le va loi |
| RELAY_RAW | `0x07` | Da implement |
| COMPUTER_WOL_UNSUPPORTED_ON_MCU | `0x08` | Tra unsupported |

Status code quan trong:

| Code | Ten | Y nghia |
|---:|---|---|
| `0x00` | OK | Lenh thuc hien thanh cong |
| `0x01` | ACCEPTED | Lenh da nhan va dua vao worker |
| `0x03` | ASSUMED_SUCCESS_OPEN_LOOP | Thanh cong open-loop, khong co feedback vat ly |
| `0x05` | FAIL | Lenh that bai |

Error code quan trong:

| Code | Ten |
|---:|---|
| `0x0000` | NONE |
| `0x000C` | OTA_INVALID_BLOCK |
| `0x000D` | OTA_VERIFY_FAIL |
| `0x000E` | UNSUPPORTED_ON_MCU |

## 7. Flash layout va OTA

Layout firmware dang dung:

| Vung | Dia chi bat dau | Kich thuoc | Ghi chu |
|---|---:|---:|---|
| Bootloader | `0x08000000` | 16 KB | Sector 0 |
| Metadata | `0x08004000` | 16 KB | Sector 1 |
| App Slot A | `0x08008000` | 96 KB | Sector 2-4 |
| App Slot B | `0x08020000` | 128 KB | Sector 5 |
| Flash end used | `0x08040000` | 256 KB boundary | Firmware chi dung vung 256 KB dau |

Ghi chu phan cung: STM32CubeProgrammer detect board la `STM32F401xD/E`, NVM size `384 KBytes`. Layout hien tai van chi dung vung den `0x08040000`, nen an toan cho muc tieu 256 KB.

OTA flow da implement:

1. SBC gui `OTA_START`: version, image_size, checksum, target_slot.
2. MCU kiem tra slot inactive, size hop le, erase inactive slot.
3. SBC gui tung `OTA_BLOCK`: offset, block_index, block_crc, data.
4. MCU kiem tra CRC16 tung block va thu tu offset/index.
5. SBC gui `OTA_END`.
6. MCU tinh CRC32 toan image trong flash.
7. Neu dung: ghi metadata pending slot.
8. Reset MCU.
9. Bootloader boot slot pending.
10. App chay on dinh 5 s thi confirm image.
11. Neu pending image fail/khong confirm theo gioi han, bootloader rollback ve slot truoc.

## 8. Ket qua build

Build slot B thanh cong voi log:

```text
Memory region         Used Size  Region Size  %age Used
RAM:                  30368 B    64 KB        46.34%
FLASH:                13540 B    128 KB       10.33%

text                  13472
data                  56
bss                   30320
dec                   43848
hex                   ab48
file                  build/sps_pcd_mcu_app_slot_b.elf
```

Artifacts hien co trong `build/`:

| File | Kich thuoc |
|---|---:|
| `sps_pcd_mcu_bootloader.bin` | 1904 bytes |
| `sps_pcd_mcu_app_slot_a.bin` | 13540 bytes |
| `sps_pcd_mcu_app_slot_b.bin` | 13540 bytes |
| `app_a.spsfw` | 13560 bytes |
| `app_b.spsfw` | 13560 bytes |

Thong tin OTA packages:

| Package | Target | Version | Image size | CRC32 |
|---|---|---:|---:|---:|
| `build/app_b.spsfw` | Slot B | `0x00020000` | 13540 | `0x63668388` |
| `build/app_a.spsfw` | Slot A | `0x00020100` | 13540 | `0x6ADE9B85` |

## 9. Ket qua nap firmware

ST-Link V2 da ket noi thanh cong:

```text
ST-LINK FW  : V2J37S7
Voltage     : 3.25V - 3.28V
Device ID   : 0x433
Device name : STM32F401xD/E
NVM size    : 384 KBytes
Device CPU  : Cortex-M4
BL Version  : 0xD1
```

Bootloader da nap tai `0x08000000`:

```text
File          : sps_pcd_mcu_bootloader.bin
Size          : 1.86 KB
Address       : 0x08000000
Erasing internal memory sector 0
Download verified successfully
```

App slot A da nap tai `0x08008000`:

```text
File          : sps_pcd_mcu_app_slot_a.bin
Size          : 13.22 KB
Address       : 0x08008000
Erasing internal memory sector 2
Download verified successfully
MCU Reset
```

Doc vector slot A:

```text
Address 0x08008000:
0x08008000 : 20010000 0800B24D
```

Giai thich:

- `0x20010000`: initial MSP nam trong SRAM hop le.
- `0x0800B24D`: reset handler nam trong flash slot A hop le.

## 10. Ket qua test UART SBC

Thiet bi test:

- FT232RL USB-to-UART Type-C.
- COM3 tren laptop.
- Baudrate 115200.
- Ket noi: FT232 TX -> PA10, FT232 RX -> PA9, GND chung.

Loopback FT232RL truoc khi noi STM32:

```powershell
python -c "import serial; s=serial.Serial('COM3',115200,timeout=1); s.write(b'abc'); print(s.read(3)); s.close()"
```

Ket qua:

```text
b'abc'
```

USART1 register sau khi firmware chay:

```text
0x40011008 USART1_BRR : 000002D9
0x4001100C USART1_CR1 : 0000202C
```

Ping test:

```powershell
python tools\sbc_uart_cli.py --port COM3 ping
```

Ket qua:

```text
seq=1 type=0x7F dev=0x00 cmd=0x05 crc_ok=True payload=
```

Danh gia: PASS. MCU nhan frame tu UART1, parser hop le, gui PONG ve laptop.

## 11. Ket qua test relay/LED mo phong

Do chua co module relay that, da dung LED + dien tro tren breadboard de mo phong output relay.

Cach dau LED:

```text
GPIO STM32 -> dien tro 330 ohm hoac 1k -> chan dai LED
chan ngan LED -> GND
```

### 11.1 LIGHT_MAIN PB12

Lenh test:

```powershell
python tools\sbc_uart_cli.py --port COM3 light_on
python tools\sbc_uart_cli.py --port COM3 light_off
```

Ket qua UART:

```text
light_on:
seq=1 type=0x02 dev=0x02 cmd=0x01 crc_ok=True payload=0000000100
status=0x00 error=0x0000 data=0100

light_off:
seq=1 type=0x02 dev=0x02 cmd=0x02 crc_ok=True payload=0000000000
status=0x00 error=0x0000 data=0000
```

Doc GPIOB ODR:

```text
Sau light_on:
0x40020414 : 00001000

Sau light_off:
0x40020414 : 00000000
```

Giai thich: bit 12 cua GPIOB set khi `light_on`, clear khi `light_off`.  
Danh gia: PASS.

### 11.2 SCREEN_UP PB15 va SCREEN_DOWN PA15

Lenh test:

```powershell
python tools\sbc_uart_cli.py --port COM3 screen_up
python tools\sbc_uart_cli.py --port COM3 screen_down
python tools\sbc_uart_cli.py --port COM3 screen_stop
```

Ket qua UART:

```text
screen_up:
seq=1 type=0x02 dev=0x04 cmd=0x01 crc_ok=True payload=0000000100
status=0x00 error=0x0000 data=0100

screen_down:
seq=1 type=0x02 dev=0x04 cmd=0x02 crc_ok=True payload=0000000000
status=0x00 error=0x0000 data=0000

screen_stop:
seq=1 type=0x02 dev=0x04 cmd=0x03 crc_ok=True payload=0000000000
status=0x00 error=0x0000 data=0000
```

Quan sat breadboard:

- LED SCREEN_UP sang khi gui `screen_up`.
- Khi gui `screen_down`, firmware tat chieu cu, cho dead-time 500 ms, sau do moi bat chieu moi.
- `screen_stop` tat ca hai LED.

Luu y: response `screen_down` co `data=0000` vi response duoc gui ngay luc bat dau dead-time, truoc khi relay down duoc bat sau 500 ms. Hanh vi nay dung voi interlock safety.

Danh gia: PASS.

### 11.3 CURTAIN_OPEN PB13 va CURTAIN_CLOSE PB14

Lenh test:

```powershell
python tools\sbc_uart_cli.py --port COM3 curtain_open
python tools\sbc_uart_cli.py --port COM3 curtain_close
```

Ket qua UART:

```text
curtain_open:
seq=1 type=0x02 dev=0x03 cmd=0x01 crc_ok=True payload=0000000100
status=0x00 error=0x0000 data=0100

curtain_close:
seq=1 type=0x02 dev=0x03 cmd=0x02 crc_ok=True payload=0000000000
status=0x00 error=0x0000 data=0000
```

Quan sat breadboard:

- LED CURTAIN_OPEN sang khi gui `curtain_open`.
- Khi gui `curtain_close`, firmware tat chieu open, cho dead-time 500 ms, sau do bat chieu close.
- Khong co thoi diem hai chieu cung bat theo quan sat LED.

Danh gia: PASS.

## 12. Ket qua test IR command path

Thiet bi test:

- Dung command qua UART1/COM3.
- Chua co logic analyzer, IR receiver hoac may lanh that de do carrier vat ly.

Lenh test:

```powershell
python tools\sbc_uart_cli.py --port COM3 ac_on
python tools\sbc_uart_cli.py --port COM3 ac_off
```

Ket qua:

```text
ac_on:
seq=1 type=0x02 dev=0x05 cmd=0x01 crc_ok=True payload=010000
status=0x01 error=0x0000 data=

ac_off:
seq=1 type=0x02 dev=0x05 cmd=0x02 crc_ok=True payload=010000
status=0x01 error=0x0000 data=
```

Giai thich:

- `status=0x01` la ACCEPTED.
- Dispatcher da nhan lenh AC_IR va dua vao IR worker.
- IR worker se dung TIM1/PA8 de phat raw sequence.

Danh gia hien tai: PASS cho command path.  
Chua pass vat ly tan so 38 kHz vi chua co thiet bi do.

## 13. Ket qua test OTA hop le

Board dang chay slot A, da build slot B va dong goi:

```powershell
python tools\ota_pack.py build\sps_pcd_mcu_app_slot_b.bin -o build\app_b.spsfw --version 0.2.0 --target b
```

Ket qua package:

```text
output=build\app_b.spsfw
version=0x00020000
target_slot=B
size=13540
crc32=0x63668388
```

Gui OTA:

```powershell
python tools\sbc_uart_cli.py --port COM3 --timeout 10 ota build\app_b.spsfw
```

Ket qua tom tat:

```text
OTA_START:
status=0x00 error=0x0000

OTA_BLOCK:
seq=2 den seq=72 deu status=0x00 error=0x0000

OTA_END:
seq=73 type=0x02 dev=0x06 cmd=0x00 crc_ok=True payload=010000
status=0x01 error=0x0000 data=
```

Reset MCU va test lai:

```powershell
python tools\sbc_uart_cli.py --port COM3 ping
python tools\sbc_uart_cli.py --port COM3 status
```

Ket qua:

```text
ping:
seq=1 type=0x7F dev=0x00 cmd=0x05 crc_ok=True payload=

status:
seq=1 type=0x02 dev=0x00 cmd=0x02 crc_ok=True payload=000000
status=0x00 error=0x0000 data=
```

Doc VTOR:

```powershell
& $prog -c port=SWD mode=HotPlug -r32 0xE000ED08 4
```

Ket qua:

```text
0xE000ED08 : 08020000
```

Giai thich: VTOR = `0x08020000`, nghia la MCU dang chay app tu Slot B sau OTA.

Danh gia: PASS.

## 14. Ket qua test OTA loi

Sau khi da chay Slot B, da tao package target A:

```powershell
python tools\ota_pack.py build\sps_pcd_mcu_app_slot_a.bin -o build\app_a.spsfw --version 0.2.1 --target a
```

Ket qua package:

```text
output=build\app_a.spsfw
version=0x00020100
target_slot=A
size=13540
crc32=0x6ADE9B85
```

### 14.1 Invalid block CRC

Lenh test:

```powershell
python tools\sbc_uart_cli.py --port COM3 --timeout 10 ota build\app_a.spsfw --corrupt-block 0
```

Ket qua:

```text
injected_corrupt_block=0
seq=2 type=0x02 dev=0x06 cmd=0x00 crc_ok=True payload=050c000000000000000000
status=0x05 error=0x000C data=0000000000000000
seq=3 type=0x02 dev=0x06 cmd=0x00 crc_ok=True payload=000000
status=0x00 error=0x0000 data=
```

Giai thich:

- `status=0x05` = FAIL.
- `error=0x000C` = OTA_INVALID_BLOCK.
- MCU da reject block co CRC16 sai.
- `seq=3` la OTA_ABORT thanh cong de dua OTA state ve idle.

Danh gia: PASS.

### 14.2 Sai image checksum CRC32

Lenh test:

```powershell
python tools\sbc_uart_cli.py --port COM3 --timeout 10 ota build\app_a.spsfw --bad-image-crc
```

Ket qua tom tat:

```text
OTA_START:
status=0x00 error=0x0000

OTA_BLOCK:
seq=2 den seq=72 deu status=0x00 error=0x0000

OTA_END:
seq=73 type=0x02 dev=0x06 cmd=0x00 crc_ok=True payload=050d00
status=0x05 error=0x000D data=

OTA_ABORT:
seq=74 type=0x02 dev=0x06 cmd=0x00 crc_ok=True payload=000000
status=0x00 error=0x0000 data=
```

Giai thich:

- Block khong sai nen MCU ghi du lieu vao inactive slot.
- Den OTA_END, MCU tinh CRC32 image trong flash va so voi checksum da bi lam sai.
- `error=0x000D` = OTA_VERIFY_FAIL.
- Metadata pending boot khong duoc set cho image sai.

Sau hai test loi, firmware van chay:

```text
ping:
seq=1 type=0x7F dev=0x00 cmd=0x05 crc_ok=True payload=

status:
seq=1 type=0x02 dev=0x00 cmd=0x02 crc_ok=True payload=000000
status=0x00 error=0x0000 data=
```

Danh gia: PASS.

## 15. Projector service

Da implement:

| Lenh CLI | Command ESC/VP21 gui qua UART2 |
|---|---|
| `projector_on` | `PWR ON\r` |
| `projector_off` | `PWR OFF\r` |
| `projector_status` | `PWR?\r` |
| `projector_hdmi` | `SOURCE 30\r` |
| `projector_vga` | `SOURCE 11\r` |
| `projector_mute_on` | `MUTE ON\r` |
| `projector_mute_off` | `MUTE OFF\r` |

Parser phan hoi:

- Ky tu `:` -> accepted/done.
- Chuoi bat dau bang `ERR` -> loi projector.
- Qua timeout -> `SPS_ERR_TIMEOUT`.

Trang thai test: chua test tren hardware UART2 vi hien chua co USB-UART thu hai hoac projector/MAX3232.

Can thiet bi de test:

- FT232RL/CP2102/CH340 USB-to-UART thu hai.
- Hoac MAX3232 + USB-RS232 neu muon test dung RS232 vat ly.

Ket noi mo phong projector:

```text
FT232RL #2 RXD -> PA2 USART2_TX
FT232RL #2 TXD -> PA3 USART2_RX
FT232RL #2 GND -> GND STM32
```

Mo PuTTY/TeraTerm tren COM cua FT232RL #2:

```text
Baudrate: 9600
Data: 8 bit
Parity: none
Stop: 1
Flow control: none
```

Gui lenh tu PowerShell qua COM3:

```powershell
python tools\sbc_uart_cli.py --port COM3 projector_on
```

Ky vong tren terminal projector gia:

```text
PWR ON
```

Neu terminal projector gia gui lai `:` thi MCU phai tra response OK. Neu gui `ERR\r` thi MCU phai tra projector error.

## 16. Nhung phan chua lam/chua test va ly do

| Hang muc | Trang thai | Ly do | Viec can lam tiep |
|---|---|---|---|
| Projector UART2 thuc te | Chua test | Chua co USB-UART thu hai/MAX3232/projector | Mua them FT232RL/CP2102 va test UART2 9600 8N1 |
| RS232 vat ly qua MAX3232 | Chua test | Hien moi test UART TTL | Lap MAX3232 va kiem tra muc RS232/DB9 |
| Projector response parser `:`/`ERR` | Chua test hardware | Can thiet bi gui du lieu vao PA3 | Dung FT232RL #2 de go `:` va `ERR\r` |
| IR carrier 38 kHz vat ly | Chua do | Chua co logic analyzer/oscilloscope/IR receiver | Do PA8, ky vong 38 kHz duty 33% |
| IR code Daikin thuc te | Chua xac minh | Bang raw hien la demo/configurable, chua capture remote Daikin FTKB50ZVMV | Capture remote bang IR receiver va thay bang raw table that |
| Relay module that | Chua test | Hien moi dung LED breadboard | Gan module relay, xac dinh active-high/active-low |
| Tai motor rem/man chieu | Chua test | Khong co tai that | Test voi relay/motor that va xac nhan interlock dien |
| Auto-stop 30 s/60 s | Chua ghi log day du | Test hien tai tap trung ON/OFF/chuyen chieu | Chay curtain 30 s va screen 60 s de xac nhan tu tat |
| Rollback khi app moi khong confirm | Chua forced-fail | Chua tao image loi co chu dich; da test reject invalid OTA | Tao build test khong confirm/hard fault de bootloader rollback |
| Long timeout projector power on 40 s | Chua test | Can projector gia/that | Test non-blocking behavior khi projector khong response |

## 17. Huong dan dieu khien firmware

### 17.1 Chuan bi PowerShell

Mo PowerShell tai thu muc project:

```powershell
cd D:\learn\CE410.Q21\FIRMWAVE_MCU_V2
```

Khai bao toolchain:

```powershell
$gcc="C:\ST\STM32CubeIDE_2.1.1\STM32CubeIDE\plugins\com.st.stm32cube.ide.mcu.externaltools.gnu-tools-for-stm32.14.3.rel1.win32_1.0.100.202602081740\tools\bin\arm-none-eabi-"

$make="C:\ST\STM32CubeIDE_2.1.1\STM32CubeIDE\plugins\com.st.stm32cube.ide.mcu.externaltools.make.win32_2.2.100.202601091506\tools\bin\make.exe"

$prog="C:\ST\STM32CubeIDE_2.1.1\STM32CubeIDE\plugins\com.st.stm32cube.ide.mcu.externaltools.cubeprogrammer.win32_2.2.400.202601091506\tools\bin\STM32_Programmer_CLI.exe"
```

Neu terminal bi "History restored" hoac mo terminal moi, can khai bao lai cac bien tren.

### 17.2 Build firmware

Build bootloader va app slot A:

```powershell
& $make CROSS_COMPILE=$gcc bootloader app-slot-a
```

Build app slot B:

```powershell
& $make CROSS_COMPILE=$gcc app-slot-b
```

Clean build:

```powershell
& $make CROSS_COMPILE=$gcc clean
& $make CROSS_COMPILE=$gcc all
```

### 17.3 Nap firmware bang ST-Link

Kiem tra ST-Link:

```powershell
& $prog -c port=SWD
```

Nap bootloader:

```powershell
& $prog -c port=SWD -w build\sps_pcd_mcu_bootloader.bin 0x08000000 -v
```

Nap app slot A:

```powershell
& $prog -c port=SWD -w build\sps_pcd_mcu_app_slot_a.bin 0x08008000 -v -rst
```

Doc VTOR de xem app dang chay o slot nao:

```powershell
& $prog -c port=SWD mode=HotPlug -r32 0xE000ED08 4
```

Ket qua:

- `0x08008000`: dang chay slot A.
- `0x08020000`: dang chay slot B.

### 17.4 Ket noi UART SBC gia lap

FT232RL #1:

```text
FT232 TXD -> PA10 USART1_RX
FT232 RXD -> PA9 USART1_TX
FT232 GND -> GND STM32
```

COM hien tai tren laptop: `COM3`.

Test ping:

```powershell
python tools\sbc_uart_cli.py --port COM3 ping
```

### 17.5 Lenh dieu khien co ban

System:

```powershell
python tools\sbc_uart_cli.py --port COM3 ping
python tools\sbc_uart_cli.py --port COM3 status
python tools\sbc_uart_cli.py --port COM3 version
```

Light:

```powershell
python tools\sbc_uart_cli.py --port COM3 light_on
python tools\sbc_uart_cli.py --port COM3 light_off
python tools\sbc_uart_cli.py --port COM3 light_toggle
```

Curtain:

```powershell
python tools\sbc_uart_cli.py --port COM3 curtain_open
python tools\sbc_uart_cli.py --port COM3 curtain_close
python tools\sbc_uart_cli.py --port COM3 curtain_stop
```

Screen:

```powershell
python tools\sbc_uart_cli.py --port COM3 screen_up
python tools\sbc_uart_cli.py --port COM3 screen_down
python tools\sbc_uart_cli.py --port COM3 screen_stop
```

AC IR:

```powershell
python tools\sbc_uart_cli.py --port COM3 ac_on
python tools\sbc_uart_cli.py --port COM3 ac_off
python tools\sbc_uart_cli.py --port COM3 ac_temp 24
```

Relay raw:

```powershell
python tools\sbc_uart_cli.py --port COM3 relay 1 1
python tools\sbc_uart_cli.py --port COM3 relay 1 0
```

Projector:

```powershell
python tools\sbc_uart_cli.py --port COM3 projector_on
python tools\sbc_uart_cli.py --port COM3 projector_off
python tools\sbc_uart_cli.py --port COM3 projector_status
python tools\sbc_uart_cli.py --port COM3 projector_hdmi
python tools\sbc_uart_cli.py --port COM3 projector_vga
python tools\sbc_uart_cli.py --port COM3 projector_mute_on
python tools\sbc_uart_cli.py --port COM3 projector_mute_off
```

OTA:

```powershell
python tools\ota_pack.py build\sps_pcd_mcu_app_slot_b.bin -o build\app_b.spsfw --version 0.2.0 --target b
python tools\sbc_uart_cli.py --port COM3 --timeout 10 ota build\app_b.spsfw
```

OTA invalid block:

```powershell
python tools\sbc_uart_cli.py --port COM3 --timeout 10 ota build\app_a.spsfw --corrupt-block 0
```

OTA bad checksum:

```powershell
python tools\sbc_uart_cli.py --port COM3 --timeout 10 ota build\app_a.spsfw --bad-image-crc
```

## 18. Checklist ket qua hien tai

| Yeu cau | Ket qua |
|---|---|
| Build clean duoc bang arm-none-eabi-gcc | PASS |
| Nap bootloader qua ST-Link | PASS |
| Nap app slot A qua ST-Link | PASS |
| Boot app va relocate VTOR | PASS |
| UART1 SBC PING/PONG | PASS |
| LIGHT ON/OFF | PASS |
| SCREEN UP/DOWN/STOP, co interlock | PASS bang LED |
| CURTAIN OPEN/CLOSE, co dead-time | PASS bang LED |
| Telemetry/status response | PASS |
| OTA hop le sang slot B | PASS |
| Xac nhan chay slot B bang VTOR | PASS, VTOR=`0x08020000` |
| OTA invalid block bi reject | PASS, error=`0x000C` |
| OTA checksum sai bi reject | PASS, error=`0x000D` |
| Firmware van chay sau OTA loi | PASS |
| IR command path | PASS |
| IR carrier vat ly 38 kHz | CHUA DO |
| Projector UART2 | DA IMPLEMENT, CHUA TEST PHAN CUNG |
| Projector RS232/MAX3232 | CHUA TEST |
| Relay module/motor that | CHUA TEST |
| Rollback forced fail | CHUA TEST |

## 19. Ket luan

Firmware MCU hien tai da dat cac muc tieu cot loi cho demo tren STM32F401 Blackpill:

- Build duoc bang Makefile/arm-none-eabi-gcc.
- Nap duoc qua ST-Link.
- Chay FreeRTOS voi cac task rieng cho parser, dispatcher, telemetry, OTA, IR, projector va watchdog.
- UART1 SBC command protocol hoat dong.
- Relay logic cho den/rem/man chieu hoat dong va da duoc kiem tra bang LED.
- OTA hop le hoat dong, boot thanh cong sang slot B.
- OTA loi duoc reject dung ma loi, firmware hien tai khong bi anh huong.

Cac phan con lai de dat muc "hardware validation" day du:

1. Them USB-UART thu hai de test projector UART2.
2. Them MAX3232/projector that de test RS232 thuc.
3. Dung logic analyzer/oscilloscope/IR receiver de do PA8 38 kHz.
4. Gan relay module va tai motor/den that de verify active-high/active-low va interlock dien.
5. Tao test firmware loi co chu dich de chung minh rollback khi app moi khong confirm.

