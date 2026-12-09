# SPS MCU V2 Pinmap

| Function | STM32 pin | Peripheral | Notes |
|---|---:|---|---|
| SBC UART TX | PA9 | USART1_TX | MCU transmits to Raspberry Pi |
| SBC UART RX | PA10 | USART1_RX | MCU receives from Raspberry Pi |
| Projector RS232 TX | PA2 | USART2_TX | Through MAX3232, 9600 8N1 |
| Projector RS232 RX | PA3 | USART2_RX | Through MAX3232, 9600 8N1 |
| LIGHT_MAIN | PB12 | GPIO output | Relay 1 |
| CURTAIN_OPEN | PB13 | GPIO output | Relay 2 |
| CURTAIN_CLOSE | PB14 | GPIO output | Relay 3 |
| SCREEN_UP | PB15 | GPIO output | Relay 4 |
| SCREEN_DOWN | PA15 | GPIO output | Relay 5 |
| IR carrier | PA8 | TIM1_CH1 PWM | 38 kHz, 33% duty |
| SWDIO | PA13 | SWD | debug/program |
| SWCLK | PA14 | SWD | debug/program |

Relay polarity is configured in `app/sps_board_config.h` with `SPS_RELAY_ACTIVE_HIGH`.
