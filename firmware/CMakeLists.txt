cmake_minimum_required(VERSION 3.13)

# == DO NOT EDIT THE FOLLOWING LINES for the Raspberry Pi Pico VS Code Extension to work ==
if(WIN32)
    set(USERHOME $ENV{USERPROFILE})
else()
    set(USERHOME $ENV{HOME})
endif()
set(sdkVersion 2.3.0)
set(toolchainVersion 15_2_Rel1)
set(picotoolVersion 2.3.0)
set(picoVscode ${USERHOME}/.pico-sdk/cmake/pico-vscode.cmake)
if (EXISTS ${picoVscode})
    include(${picoVscode})
endif()
# ====================================================================================

# Builds for the budget board by default: a Pico 2 W with the default UART on GP16/17 and I2C on GP20/21
# (boards/led_budget_board.h). Configure with
#   cmake -S firmware -B build -G Ninja
# (the VS Code Pico extension's ~/.pico-sdk supplies the SDK and compiler; without it add
# -DPICO_SDK_PATH=<pico-sdk 2.3.x> and have arm-none-eabi-gcc on the PATH).
set(PICO_BOARD_HEADER_DIRS ${CMAKE_CURRENT_LIST_DIR}/boards)
set(PICO_BOARD led_budget_board CACHE STRING "Board type")

include(pico_sdk_import.cmake)

project(led_budget_board_firmware C CXX ASM)

set(CMAKE_C_STANDARD 11)
set(CMAKE_CXX_STANDARD 17)

pico_sdk_init()

add_subdirectory(examples/bringup)
add_subdirectory(examples/all_strands)
add_subdirectory(examples/strand_order)
