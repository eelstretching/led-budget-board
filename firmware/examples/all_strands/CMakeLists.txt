# Every output the same: STRAND_LEN pixels green (or a count typed on USB serial, up to
# ALL_STRANDS_MAX) with every TICK_EVERY-th one red, on GP0-15 (OUT1 J2 + OUT2 J3), for seeing a
# whole prop lit at once. Ported from led-processor-board's all_strands (32 outputs there).
# Override with e.g. -DALL_STRANDS_BRIGHTNESS=32.
set(ALL_STRANDS_LEN 200 CACHE STRING "Pixels lit on every strand")
set(ALL_STRANDS_MAX 1000 CACHE STRING "Most pixels a typed count can light")
set(ALL_STRANDS_TICK 10 CACHE STRING "Every Nth pixel is red (0 = no ticks)")
set(ALL_STRANDS_BRIGHTNESS 16 CACHE STRING "all_strands starting brightness out of 256")

add_executable(all_strands main.cpp)

pico_generate_pio_header(all_strands ${CMAKE_CURRENT_LIST_DIR}/ws2811_parallel.pio)

target_compile_definitions(all_strands PRIVATE
    STRAND_LEN=${ALL_STRANDS_LEN}
    MAX_PIXELS=${ALL_STRANDS_MAX}
    TICK_EVERY=${ALL_STRANDS_TICK}
    BRIGHTNESS=${ALL_STRANDS_BRIGHTNESS}
)
target_compile_options(all_strands PRIVATE -Wall -Wextra)

target_link_libraries(all_strands
    PRIVATE
        pico_stdlib
        hardware_pio
        hardware_dma
)

# USB serial on, so the board shows up as a tty and `picotool load -f -x` can reboot it into
# BOOTSEL without the buttons.
pico_enable_stdio_usb(all_strands 1)
pico_enable_stdio_uart(all_strands 0)

pico_set_program_name(all_strands "led-budget-board all_strands")
pico_add_extra_outputs(all_strands)
