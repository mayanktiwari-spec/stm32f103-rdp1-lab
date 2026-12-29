Blue Pill PC13 LED Blink Firmware
=================================

Target: STM32F103C8T6 / STM32F103 medium-density Blue Pill
Flash layout: links at 0x08000000; configured for 64 KiB Flash and 20 KiB SRAM.
Function: configures PC13 as a 2 MHz push-pull output and toggles it in a loop.
The usual Blue Pill onboard PC13 LED is active-low. The delay is software-based
and approximate; exact blink timing depends on the MCU clock and compiler.

FILES
-----
BluePill_PC13_Blink.hex  Intel HEX image; recommended for OpenOCD programming.
BluePill_PC13_Blink.elf  ELF image with symbols/addresses.
BluePill_PC13_Blink.bin  Raw binary image (requires an explicit Flash address).
main.c                   Source code.
linker.ld                Linker script.

PROGRAM USING THE EXISTING PICO 2 W CMSIS-DAP PROBE
---------------------------------------------------
Keep the existing wiring:
  Pico physical pin 3  GND      -> Blue Pill GND
  Pico physical pin 4  GP2      -> Blue Pill SWCLK
  Pico physical pin 5  GP3      -> Blue Pill SWDIO
  Pico physical pin 36 3V3 OUT  -> Blue Pill 3.3V

Keep BOOT0=0 and BOOT1=0. The Pico powers the Blue Pill through 3V3 OUT; do not
connect a second supply to the same 3.3 V rail.

Open PowerShell in the directory containing the HEX file and run:

openocd -f interface/cmsis-dap.cfg -f target/stm32f1x.cfg -c "program BluePill_PC13_Blink.hex verify reset exit"

Expected result: OpenOCD reports that programming and verification completed.
The board should reset and the onboard PC13 LED should blink. If it does not,
inspect the OpenOCD output before repeating any programming operation.

IMPORTANT RDP NOTE
------------------
This firmware is intended to be programmed while RDP is Level 0. Do not run
stm32f1x unlock 0 after programming: on an RDP Level 1 device, regression to
Level 0 causes a mass erase of main Flash. After the LED has been confirmed
working at Level 0, use the already-discussed RDP Level 1 enable procedure.

This is a minimal demonstration firmware, not a diagnostic of every MCU
peripheral. It does not configure UART or use USB.
