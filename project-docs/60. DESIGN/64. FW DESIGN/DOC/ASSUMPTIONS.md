# SPS MCU V2 - Assumptions

1. MCU target is STM32F401CCU6 Blackpill, 256 KB Flash, 64 KB RAM.
2. System clock uses HSI 16 MHz with PLL to 84 MHz. If the Blackpill board has a validated HSE source, `drivers/system_clock.c` can be adjusted without changing services.
3. UART naming follows STM32 function: PA9 is USART1_TX to SBC, PA10 is USART1_RX from SBC. If a schematic label says `UART_PI_RX` on PA9, that label is interpreted from Raspberry Pi perspective.
4. Relay default is active-high in `app/sps_board_config.h`. Change `SPS_RELAY_ACTIVE_HIGH` to `0` for active-low relay modules.
5. Epson source commands are assumed as `SOURCE 30\r` for HDMI and `SOURCE 11\r` for VGA. Confirm against the exact EB-X06 ESC/VP21 table used in the classroom.
6. Daikin FTKB50ZVMV raw IR codes are represented by demo pulse patterns that generate a valid 38 kHz carrier burst for hardware validation. Replace `services/ir_daikin_table.c` pulse arrays with captured codes from an IR receiver before production use.
7. MCU does not drive BOOT0 or NRST. External SBC may still use BOOT0/NRST for factory recovery.
8. No physical feedback sensors are present for relay-driven curtain/screen and AC. Telemetry marks those states as assumed.
