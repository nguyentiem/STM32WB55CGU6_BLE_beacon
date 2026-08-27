# Build with CMake

Prerequisites: CMake, Ninja (or another CMake generator), and Arm GNU Toolchain
with `arm-none-eabi-gcc` on `PATH`.

From the project root:

```powershell
cmake -S . -B build -G Ninja --toolchain cmake/arm-none-eabi-gcc.cmake `
  -DSTM32_TARGET=stm32wb55rgvx
cmake --build build
```

The default expects `STM32CubeWB` beside this repository.  To use another
location, add `-DSTM32CUBEWB_DIR=D:/path/to/STM32CubeWB` to the first command.

Output files are `build/BLE_Beacon.elf`, `.hex`, `.bin`, and `.map`.

Select the custom-board STM32WB55CGU6 target with
`-DSTM32_TARGET=stm32wb55cgu6`.

Before running the application, program CPU2 with the matching BLE wireless
stack using STM32CubeProgrammer.  For this CubeWB installation it is:

`Projects/STM32WB_Copro_Wireless_Binaries/STM32WB5x/stm32wb5x_BLE_Stack_full_fw.bin`.

The CPU2 wireless-stack binary is separate from the CMake-built CM4 firmware.
