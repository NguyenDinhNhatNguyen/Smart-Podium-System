# SPS MCU Hardware Test Plan

1. Reset board and verify PB12, PB13, PB14, PB15, PA15 are inactive.
2. Run `python tools/sbc_uart_cli.py --port COMx ping`; expect `PONG`.
3. Run `light_on` and `light_off`; measure PB12 relay output.
4. Run `screen_up`, then `screen_down`; verify PB15 and PA15 are never active simultaneously and a 500 ms dead-time occurs before direction change.
5. Run `curtain_open`, then `curtain_close`; verify PB13 and PB14 interlock and dead-time.
6. Run `ac_on`; verify PA8 outputs 38 kHz carrier bursts on logic analyzer or IR receiver.
7. Run `projector_on`; verify USART2 TX sends `PWR ON\r` at 9600 8N1 and response `:` is parsed as OK.
8. Send a frame with corrupted CRC; MCU must send ERROR and continue running.
9. Observe periodic telemetry every 1 s on USART1.
10. Send OTA block with bad block CRC; expect `OTA_INVALID_BLOCK`.
11. Send OTA image with wrong final CRC32; metadata must not mark it pending.
12. Boot a pending image and force reset before app confirmation; bootloader must rollback after the configured attempt.
