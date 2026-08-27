cmake_minimum_required(VERSION 3.22)

project(BLE_Beacon LANGUAGES C ASM)

set(STM32_TARGET "stm32wb55rgvx" CACHE STRING
    "Hardware target: stm32wb55rgvx or stm32wb55cgu6")
set_property(CACHE STM32_TARGET PROPERTY STRINGS
  stm32wb55rgvx
  stm32wb55cgu6
)

set(_target_file "${CMAKE_CURRENT_SOURCE_DIR}/${STM32_TARGET}/target.cmake")
if(NOT EXISTS "${_target_file}")
  message(FATAL_ERROR
    "Unknown STM32_TARGET='${STM32_TARGET}'. Available targets: "
    "stm32wb55rgvx, stm32wb55cgu6.")
endif()
include("${_target_file}")

# Keep the CubeWB package outside this repository.  The default matches this
# workspace layout; pass -DSTM32CUBEWB_DIR=<path> for another installation.
set(STM32CUBEWB_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../STM32CubeWB" CACHE PATH
    "Root directory of STM32CubeWB")
option(ENABLE_RTT_LOG "Enable SEGGER RTT logs readable through J-Link" ON)
get_filename_component(STM32CUBEWB_DIR "${STM32CUBEWB_DIR}" ABSOLUTE)

set(_cube_sentinel "${STM32CUBEWB_DIR}/Middlewares/ST/STM32_WPAN/ble/core/ble_core.h")
if(NOT EXISTS "${_cube_sentinel}")
  message(FATAL_ERROR
    "STM32CubeWB was not found at '${STM32CUBEWB_DIR}'. "
    "Configure with -DSTM32CUBEWB_DIR=<STM32CubeWB root>.")
endif()

file(GLOB APP_SOURCES CONFIGURE_DEPENDS
  "${CMAKE_CURRENT_SOURCE_DIR}/Core/Src/*.c"
  "${CMAKE_CURRENT_SOURCE_DIR}/STM32_WPAN/App/*.c"
)
list(APPEND APP_SOURCES
  STM32_WPAN/Target/hw_ipcc.c
  STM32CubeIDE/Application/User/Core/syscalls.c
  STM32CubeIDE/Application/User/Core/sysmem.c
  ${STM32_TARGET_STARTUP_FILE}
)

if(ENABLE_RTT_LOG)
  list(APPEND APP_SOURCES
    log/log.c
    log/SEGGER_RTT.c
  )
endif()

# CubeWB HAL sources are selected automatically.  Disabled HAL modules compile
# to empty translation units, so this remains aligned with stm32wbxx_hal_conf.h
# while avoiding a brittle manually maintained file list.
file(GLOB HAL_SOURCES CONFIGURE_DEPENDS
  "${STM32CUBEWB_DIR}/Drivers/STM32WBxx_HAL_Driver/Src/stm32wbxx_hal*.c"
  "${STM32CUBEWB_DIR}/Drivers/STM32WBxx_HAL_Driver/Src/stm32wbxx_ll_rcc.c"
)
# The timebase files ending in _template.c are CubeMX templates, not drivers.
list(FILTER HAL_SOURCES EXCLUDE REGEX ".*_template\\.c$")

set(WPAN_SOURCES
  interface/patterns/ble_thread/tl/hci_tl.c
  interface/patterns/ble_thread/tl/hci_tl_if.c
  interface/patterns/ble_thread/tl/shci_tl.c
  interface/patterns/ble_thread/tl/shci_tl_if.c
  interface/patterns/ble_thread/tl/tl_mbox.c
  interface/patterns/ble_thread/shci/shci.c
  utilities/dbg_trace.c
  utilities/otp.c
  utilities/stm_list.c
  utilities/stm_queue.c
  ble/core/template/osal.c
  ble/core/auto/ble_gap_aci.c
  ble/core/auto/ble_gatt_aci.c
  ble/core/auto/ble_hal_aci.c
  ble/core/auto/ble_hci_le.c
  ble/core/auto/ble_l2cap_aci.c
  ble/svc/Src/svc_ctl.c
)
list(TRANSFORM WPAN_SOURCES PREPEND "${STM32CUBEWB_DIR}/Middlewares/ST/STM32_WPAN/")

add_executable(${PROJECT_NAME}.elf
  ${APP_SOURCES}
  ${HAL_SOURCES}
  ${WPAN_SOURCES}
  ${STM32_TARGET_BOARD_SOURCES}
  ${STM32CUBEWB_DIR}/Utilities/lpm/tiny_lpm/stm32_lpm.c
  ${STM32CUBEWB_DIR}/Utilities/sequencer/stm32_seq.c
)

target_compile_definitions(${PROJECT_NAME}.elf PRIVATE
  STM32WB55xx
  USE_HAL_DRIVER
  ${STM32_TARGET_COMPILE_DEFINITIONS}
)
if(ENABLE_RTT_LOG)
  target_compile_definitions(${PROJECT_NAME}.elf PRIVATE LOG_ENABLE)
endif()

target_include_directories(${PROJECT_NAME}.elf PRIVATE
  Core/Inc
  log
  STM32_WPAN/App
  ${STM32CUBEWB_DIR}/Drivers/STM32WBxx_HAL_Driver/Inc
  ${STM32CUBEWB_DIR}/Drivers/STM32WBxx_HAL_Driver/Inc/Legacy
  ${STM32CUBEWB_DIR}/Drivers/CMSIS/Device/ST/STM32WBxx/Include
  ${STM32CUBEWB_DIR}/Drivers/CMSIS/Include
  ${STM32CUBEWB_DIR}/Drivers/BSP/P-NUCLEO-WB55.Nucleo
  ${STM32CUBEWB_DIR}/Middlewares/ST/STM32_WPAN
  ${STM32CUBEWB_DIR}/Middlewares/ST/STM32_WPAN/interface/patterns/ble_thread
  ${STM32CUBEWB_DIR}/Middlewares/ST/STM32_WPAN/interface/patterns/ble_thread/tl
  ${STM32CUBEWB_DIR}/Middlewares/ST/STM32_WPAN/interface/patterns/ble_thread/shci
  ${STM32CUBEWB_DIR}/Middlewares/ST/STM32_WPAN/utilities
  ${STM32CUBEWB_DIR}/Middlewares/ST/STM32_WPAN/ble
  ${STM32CUBEWB_DIR}/Middlewares/ST/STM32_WPAN/ble/core
  ${STM32CUBEWB_DIR}/Middlewares/ST/STM32_WPAN/ble/core/auto
  ${STM32CUBEWB_DIR}/Middlewares/ST/STM32_WPAN/ble/core/template
  ${STM32CUBEWB_DIR}/Middlewares/ST/STM32_WPAN/ble/svc/Inc
  ${STM32CUBEWB_DIR}/Utilities/lpm/tiny_lpm
  ${STM32CUBEWB_DIR}/Utilities/sequencer
)

set(MCU_FLAGS
  -mcpu=cortex-m4
  -mthumb
  -mfpu=fpv4-sp-d16
  -mfloat-abi=hard
)
target_compile_options(${PROJECT_NAME}.elf PRIVATE
  ${MCU_FLAGS}
  -ffunction-sections
  -fdata-sections
  -Wall
  -Wextra
  $<$<COMPILE_LANGUAGE:C>:-std=gnu11>
)

target_link_options(${PROJECT_NAME}.elf PRIVATE
  ${MCU_FLAGS}
  -T${STM32_TARGET_LINKER_SCRIPT}
  --specs=nano.specs
  --specs=nosys.specs
  -Wl,--gc-sections
  -Wl,-Map=${CMAKE_CURRENT_BINARY_DIR}/${PROJECT_NAME}.map
  -Wl,--print-memory-usage
)

add_custom_command(TARGET ${PROJECT_NAME}.elf POST_BUILD
  COMMAND ${CMAKE_OBJCOPY} -O ihex $<TARGET_FILE:${PROJECT_NAME}.elf>
          ${CMAKE_CURRENT_BINARY_DIR}/${PROJECT_NAME}.hex
  COMMAND ${CMAKE_OBJCOPY} -O binary $<TARGET_FILE:${PROJECT_NAME}.elf>
          ${CMAKE_CURRENT_BINARY_DIR}/${PROJECT_NAME}.bin
  COMMAND ${CMAKE_SIZE} $<TARGET_FILE:${PROJECT_NAME}.elf>
  BYPRODUCTS
    ${CMAKE_CURRENT_BINARY_DIR}/${PROJECT_NAME}.hex
    ${CMAKE_CURRENT_BINARY_DIR}/${PROJECT_NAME}.bin
  COMMENT "Generating HEX/BIN firmware images"
)
