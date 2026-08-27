# STM32WB55CGU6 custom-board target

This folder contains the CPU1 (Cortex-M4) target configuration for the
48-pin, 1 MB Flash `STM32WB55CGU6`.

## Board configuration applied

- `target.cmake`: selects the startup file, linker script and the
  `BOARD_STM32WB55CGU6` compile definition.
- `startup_stm32wb55xx_cm4.s`: CPU1 startup code.
- `stm32wb55xx_flash_cm4.ld`: CPU1 linker script with 1 MB Flash.
- `test.ioc`: custom-board CubeMX configuration.
- CPU1: 64 MHz, HSI -> PLL.
- CPU2 BLE low-speed clock: external 32 MHz HSE divided by 1024.
- RTC: LSI.
- USART1: PA9 (TX), PA10 (RX); LPUART1: PA2 (TX), PA3 (RX).
- Nucleo LED/button support is disabled; this board has no assigned LED/button
  GPIOs in this project.

The code logs its boot state, CPU2 state, BLE MAC address and advertising state
over SEGGER RTT. It does not use the USART pins for RTT.

## Build CPU1 firmware

Run from the project root:

```powershell
cmake -S . -B build-cgu6 -G Ninja `
  --toolchain cmake/arm-none-eabi-gcc.cmake `
  -DSTM32_TARGET=stm32wb55cgu6 `
  -DENABLE_RTT_LOG=ON
cmake --build build-cgu6
```

Resulting files:

- `build-cgu6/BLE_Beacon.elf`
- `build-cgu6/BLE_Beacon.hex` - program this file to CPU1.
- `build-cgu6/BLE_Beacon.bin`

## CPU2 BLE stack installed on this board

The CPU2 wireless stack is separate from the CMake build. The board was set up
with these ST binaries from the CubeWB installation:

```text
D:\Embedded\Project\stm32wb55\STM32CubeWB\Projects\STM32WB_Copro_Wireless_Binaries\STM32WB5x\stm32wb5x_FUS_fw.bin
D:\Embedded\Project\stm32wb55\STM32CubeWB\Projects\STM32WB_Copro_Wireless_Binaries\STM32WB5x\stm32wb5x_BLE_Stack_full_fw.bin
```

Installed state:

- FUS: v2.2.0
- Wireless stack: `stm32wb5x_BLE_Stack_full_fw.bin`
- Stack Flash location: `0x080D0000`

Use the normal `BLE_Stack_full_fw.bin`, not
`BLE_Stack_full_extended_fw.bin`. This project uses legacy advertising
(`CFG_BLE_OPTIONS_NO_EXT_ADV`) and its shared-RAM linker layout is for the
normal Full stack. The Extended stack requires a different RAM mailbox layout.

## Reproduce FUS and BLE-stack installation

> Warning: FUS operations through SWD program ST's temporary **FUS Operator**
> at `0x08000000`. It erases the CPU1 application. Always perform the final
> **Program CPU1** step below.

The commands below use the connected J-Link serial number. Change it when using
another probe. They require STM32CubeProgrammer 2.20 or newer and a valid SWD
connection.

```powershell
$JLinkSerial = '69400043'
$CubeWB = 'D:\Embedded\Project\stm32wb55\STM32CubeWB'
$Fus = "$CubeWB\Projects\STM32WB_Copro_Wireless_Binaries\STM32WB5x\stm32wb5x_FUS_fw.bin"
$BleStack = "$CubeWB\Projects\STM32WB_Copro_Wireless_Binaries\STM32WB5x\stm32wb5x_BLE_Stack_full_fw.bin"
```

### 1. Start FUS and identify its version

```powershell
STM32_Programmer_CLI -c port=JLINK sn=$JLinkSerial mode=UR -startfus
STM32_Programmer_CLI -c port=JLINK sn=$JLinkSerial mode=HOTPLUG `
  -r32 0x20030024 32
```

For a FUS-running CPU2, the FUS version is the word at `0x20030030`:

- `0x01020000` = FUS v1.2.0
- `0x02020000` = FUS v2.2.0

This board originally reported `0x01020000`, so it required the FUS upgrade
below before accepting the current CubeWB BLE stack.

If the FUS version is not v1.2.0 or v2.2.0, stop and follow the incremental
upgrade table in `STM32WB5x/Release_Notes.html`. In particular, FUS v0.5.3
requires `stm32wb5x_FUS_fw_for_fus_0_5_3.bin` first; do not skip directly to
FUS v2.2.0.

### 2. Upgrade FUS v1.2.0 to v2.2.0

Skip this command when FUS is already v2.2.0.

```powershell
STM32_Programmer_CLI -c port=JLINK sn=$JLinkSerial mode=UR `
  -fwupgrade $Fus 0x080EE000 -v
```

Start FUS and read `0x20030030` again. Continue only after it reports
`0x02020000`.

### 3. Install and start the CPU2 BLE stack

```powershell
STM32_Programmer_CLI -c port=JLINK sn=$JLinkSerial mode=UR `
  -fwupgrade $BleStack 0x080D0000 firstinstall=1 startstack=1 -v
```

The expected final line is `Firmware Upgrade Success`. The FUS option-byte
state then shows `SFSA : 0xD0 (0x080D0000)`, confirming the installed stack
boundary.

If the stack is already installed and only needs starting:

```powershell
STM32_Programmer_CLI -c port=JLINK sn=$JLinkSerial mode=UR `
  -startwirelessstack
```

`FUS_STATE_IMG_NOT_FOUND` was seen when this board had FUS v1.2.0 and was
given a FUS-v2 BLE stack. Upgrade FUS first; changing only the stack address
does not solve that mismatch.

### 4. Program CPU1 application last

```powershell
STM32_Programmer_CLI -c port=JLINK sn=$JLinkSerial mode=UR `
  -w build-cgu6\BLE_Beacon.hex -v -rst
```

This erases only the CPU1 application sectors used by the HEX file and leaves
the CPU2 stack at `0x080D0000` intact.

## Read RTT log using J-Link

```powershell
& 'C:\Program Files\SEGGER\JLink_V948\JLinkRTTLogger.exe' `
  -Device STM32WB55CG -If SWD -Speed 4000 -RTTChannel 0 rtt.log
```

Expected boot log:

```text
BLE Beacon boot
Waiting for CPU2 wireless stack
CPU2 ready event received
CPU2 wireless firmware running
CPU2 BLE stack ready
BLE MAC: 00:80:E1:26:46:A1
Advertising: iBeacon
```

The MAC shown is derived from the device's unique information and therefore
will differ on another chip.
