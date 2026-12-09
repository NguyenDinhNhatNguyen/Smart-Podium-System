# Build And Flash

Build with GNU Arm Embedded toolchain:

```powershell
make app-slot-a
make app-slot-b
make bootloader
```

If `arm-none-eabi-gcc` is not in `PATH`, pass the CubeIDE toolchain prefix:

```powershell
$gcc="C:\ST\STM32CubeIDE_2.1.1\STM32CubeIDE\plugins\com.st.stm32cube.ide.mcu.externaltools.gnu-tools-for-stm32.14.3.rel1.win32_1.0.100.202602081740\tools\bin\arm-none-eabi-"
$make="C:\ST\STM32CubeIDE_2.1.1\STM32CubeIDE\plugins\com.st.stm32cube.ide.mcu.externaltools.make.win32_2.2.100.202601091506\tools\bin\make.exe"
& $make CROSS_COMPILE=$gcc app-slot-a bootloader
```

Flash bootloader and initial app with STM32CubeProgrammer CLI:

```powershell
STM32_Programmer_CLI -c port=SWD -w build\sps_pcd_mcu_bootloader.bin 0x08000000 -v
STM32_Programmer_CLI -c port=SWD -w build\sps_pcd_mcu_app_slot_a.bin 0x08008000 -v -rst
```

Quick UART tests:

```powershell
python tools\sbc_uart_cli.py --port COM5 ping
python tools\sbc_uart_cli.py --port COM5 light_on
python tools\sbc_uart_cli.py --port COM5 screen_up
python tools\sbc_uart_cli.py --port COM5 screen_down
python tools\sbc_uart_cli.py --port COM5 ac_on
python tools\sbc_uart_cli.py --port COM5 projector_on --timeout 45
```

Package and send OTA:

```powershell
python tools\ota_pack.py build\sps_pcd_mcu_app_slot_b.bin --target b --version 0.2.0
python tools\sbc_uart_cli.py --port COM5 ota build\sps_pcd_mcu_app_slot_b.spsfw --timeout 5
```
