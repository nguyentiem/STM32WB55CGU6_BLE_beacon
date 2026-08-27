# BLE Beacon trên STM32WB55

Project này là BLE Beacon dựa trên STM32CubeWB. Firmware ứng dụng chạy trên
CPU1 (Cortex-M4); wireless stack BLE chạy độc lập trên CPU2 (Cortex-M0+).

## Build bằng CMake

Yêu cầu: CMake, Ninja và Arm GNU Toolchain (`arm-none-eabi-gcc`) có trên
`PATH`.

```powershell
cmake -S . -B build -G Ninja --toolchain cmake/arm-none-eabi-gcc.cmake
cmake --build build
```

Mặc định, CMake tìm STM32CubeWB ở thư mục cùng cấp với project:

```text
stm32wb55/
├── BLE_Beacon/
└── STM32CubeWB/
```

Nếu STM32CubeWB nằm ở nơi khác, truyền đường dẫn khi cấu hình:

```powershell
cmake -S . -B build -G Ninja --toolchain cmake/arm-none-eabi-gcc.cmake `
  -DSTM32CUBEWB_DIR=D:/path/to/STM32CubeWB
```

Kết quả nằm trong `build/`: `BLE_Beacon.elf`, `BLE_Beacon.hex`,
`BLE_Beacon.bin` và `BLE_Beacon.map`.

Trước khi chạy ứng dụng, phải nạp wireless stack cho CPU2 bằng
STM32CubeProgrammer. Với BLE stack đầy đủ, file nằm tại:

```text
STM32CubeWB/Projects/STM32WB_Copro_Wireless_Binaries/STM32WB5x/
stm32wb5x_BLE_Stack_full_fw.bin
```

## Chuyển sang STM32WB55CGU6

STM32WB55CGU6 là STM32WB55 package UFQFPN48, Flash 1 MB. Core, HAL, CMSIS và
STM32_WPAN vẫn thuộc family `STM32WB55xx`; thay đổi lớn nhất là linker memory,
pinout và hardware board.

### 1. Tạo cấu hình CubeMX đúng chip

Mở/copy file `.ioc`, chọn device `STM32WB55CGUx` (CPN
`STM32WB55CGU6`) rồi cấu hình lại theo schematic board:

- các chân GPIO, LED, button và UART debug;
- clock HSE 32 MHz, LSE 32.768 kHz nếu mạch có dùng;
- nguồn và SMPS;
- cấu hình BLE / low-power.

Nên generate một project STM32CubeIDE tạm thời. Nó cung cấp startup và linker
script đúng cho chip để đưa vào CMake.

### 2. Dùng linker script của CGU6

Project hiện tại dùng `STM32WB55RGVX_FLASH.ld`, trong đó vùng Flash là 512 KB.
Không dùng script này cho CGU6. Thay bằng linker script CubeMX sinh cho target
mới, thường có tên `STM32WB55CGUX_FLASH.ld`, rồi cập nhật CMake:

```cmake
set(LINKER_SCRIPT
    "${CMAKE_CURRENT_SOURCE_DIR}/STM32CubeIDE/STM32WB55CGUX_FLASH.ld")
```

Không chỉ sửa kích thước Flash bằng tay nếu có thể: linker script được CubeMX
sinh cũng giữ layout RAM/mailbox chính xác cho CPU1 và CPU2.

### 3. Dùng startup file mới

Thay startup assembly hiện có bằng startup CubeMX sinh cho CGU6 (thường là
`startup_stm32wb55xx.s`) và sửa path của nó trong `APP_SOURCES`.

### 4. Bỏ BSP của P-NUCLEO-WB55 nếu dùng board tự thiết kế

`USE_STM32WBXX_NUCLEO` và source
`Drivers/BSP/P-NUCLEO-WB55.Nucleo/stm32wbxx_nucleo.c` chỉ dành cho Nucleo.
Với board CGU6 tự thiết kế, bỏ hai phần này khỏi CMake:

```cmake
# Xóa USE_STM32WBXX_NUCLEO khỏi target_compile_definitions()
# Xóa stm32wbxx_nucleo.c khỏi add_executable()
```

Sau đó sửa phần board-specific trong các file sau theo schematic:

- `Core/Src/main.c`
- `Core/Src/stm32wbxx_hal_msp.c`
- `Core/Src/app_debug.c`
- `Core/Inc/main.h`
- `Core/Inc/app_conf.h`

### 5. Kiểm tra mạch RF và nguồn

CGU6 có 48 chân, khác package của project gốc. Không giữ nguyên pin mapping của
board Nucleo. Board phải theo reference design RF/antenna của ST, gồm matching
network, nguồn VDDA/VDDRF và clock phù hợp. Chỉ bật `CFG_USE_SMPS` khi hardware
thực sự có mạch SMPS tương ứng.

### 6. Giữ define family

Không đổi `STM32WB55xx` thành `STM32WB55CGU6`: CMSIS/HAL dùng define theo
family. Các compiler flags Cortex-M4/FPU cũng không đổi.

Sau mỗi thay đổi, build lại:

```powershell
cmake -S . -B build -G Ninja
cmake --build build
```
# kiến trúc 

Nếu CMake cache vẫn giữ linker/startup cũ, xóa riêng thư mục `build` rồi cấu
hình lại.

Đây là kiến trúc dual-core wireless coprocessor nội bộ của STM32WB, không phải NCP/RCP kiểu hai
  chip nối UART/SPI.

  CPU1: Cortex-M4                         CPU2: Cortex-M0+
  Firmware ứng dụng                       FUS hoặc Wireless Stack
  - main, iBeacon, GATT service           - BLE radio/PHY/Link Layer
  - logic sản phẩm                         - BLE protocol stack
  - GAP/GATT commands                     - xử lý RF thời gian thực
            │                                         │
            └── Shared RAM + IPCC interrupt ──────────┘

  - CPU1 (M4) chạy file BLE_Beacon.hex do CMake build. Nó làm logic ứng dụng: khởi tạo beacon,
    thiết lập MAC/GAP, dữ liệu advertising, xử lý event BLE.

  - CPU2 (M0+) chạy một trong hai firmware:
      - FUS: firmware hệ thống của ST để xác thực, cài/xóa/nâng cấp wireless stack.
      - Wireless stack: firmware BLE thực sự, điều khiển radio 2.4 GHz và xử lý các phần BLE thời
        gian thực.

  FUS không phải BLE stack. FUS giống “bootloader + package manager bảo mật” dành cho CPU2:

  FUS chạy
    ├─ kiểm tra chữ ký/mã hóa image của ST
    ├─ cài hoặc xóa BLE stack vào vùng Flash CPU2
    ├─ cập nhật chính FUS
    ├─ cấu hình vùng Flash bảo mật / điểm boot CPU2
    └─ khởi động wireless stack

  Trong board này, ban đầu FUS là v1.2.0. BLE stack v1.24 yêu cầu FUS v2, nên FUS cũ không hiểu
  image mới và trả FUS_STATE_IMG_NOT_FOUND. Sau khi nâng FUS v2.2.0, stack cài được tại
  0x080D0000.

  CPU1 và CPU2 giao tiếp như sau:

  CPU1                         Shared RAM / IPCC                  CPU2
  SHCI_C2_BLE_Init() ────────► command buffer ─────────────────► BLE stack
  aci_gap_set_discoverable() ─► HCI/ACI command ───────────────► BLE stack
                               ◄── event buffer + IPCC IRQ ───── radio event
  hci_user_evt_proc() ◄─────── event processing ◄────────────── HCI event

  Cụ thể trong project:

  - Shared RAM: mailbox/buffer dùng chung ở SRAM2.
  - IPCC: phần cứng “Inter-Processor Communication Controller”; nó gửi tín hiệu/interrupt rằng
    buffer đã có command hoặc event.

  - HSEM: hardware semaphore, dùng đồng bộ và wake-up giữa hai core.
  - TL (TL_Init, TL_MM_Init): lớp transport của STM32_WPAN, quản lý buffer và packet.
  - SHCI: System HCI của ST, dùng quản lý trạng thái CPU2/FUS/wireless stack, ví dụ
    SHCI_C2_BLE_Init() và event SHCI_SUB_EVT_CODE_READY.

  - HCI + ACI: giao diện command/event cho BLE. HCI là mô hình chuẩn Bluetooth; ACI là các lệnh
    mở rộng của ST như aci_gap_*, aci_hal_*.

  Luồng boot của project hiện tại:

  1. CPU1 boot firmware BLE_Beacon.hex
  2. CPU2 boot wireless stack đã cài
  3. CPU2 → IPCC → CPU1: “wireless firmware running”
  4. CPU1 gửi SHCI_C2_BLE_Init()
  5. CPU1 gửi HCI/ACI: reset, đặt MAC, cấu hình GAP/GATT
  6. CPU1 gửi lệnh advertising iBeacon
  7. CPU2 điều khiển radio phát beacon

  Về thuật ngữ:

  - Không phải RCP: RCP thường là radio coprocessor cho 802.15.4/Thread, host giữ phần network
    stack bên ngoài.

  - Không phải NCP theo nghĩa thông thường: NCP thường là chip/module riêng giao tiếp với host
    qua UART/SPI/USB.

  - STM32WB gần nhất với mô hình wireless coprocessor nội bộ: M4 là application host, M0+ là
    wireless coprocessor, nhưng chúng giao tiếp qua Shared RAM + IPCC thay vì UART/SPI.
