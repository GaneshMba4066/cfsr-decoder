# cfsr-decoder

A zero-dependency ARM Cortex-M fault status register decoder for embedded systems students, hobbyists, and firmware engineers.

Whenever an STM32, RP2040, NXP, or SAM microcontroller locks up in an infinite `HardFault_Handler` loop, the CPU writes the failure cause into the ARM core registers (`CFSR`, `HFSR`, `BFAR`, `MMFAR`).

Decoding those bitmasks manually from the ARM Architecture Reference Manual is slow. `cfsr-decode` turns raw hex register dumps into clear, plain-English diagnostics and recovery steps.

---

## Quick Start (Zero Dependencies)

Runs directly with standard Python 3.6+:

```bash
# General syntax
python cfsr_decode.py <CFSR_HEX> [BFAR_HEX] [MMFAR_HEX] [HFSR_HEX]

# Try a realistic unaligned access fault
python cfsr_decode.py 0x00010200 0x20001FF7

# View all built-in examples
python cfsr_decode.py --example

## Commercial Support & Custom Firmware Audits

Need help debugging a production HardFault, bringing up a custom STM32/RP2040/NXP/ESP32 board, or optimizing a Yocto BSP?

- **Fault & Crash Root-Cause Audit (Fixed-Scope, 48-hr turnaround):** Stack unwinding, GDB/OpenOCD isolation, and verified patch.
- **Board Bring-Up & Low-Level Drivers:** SPI, I2C, UART, Ethernet, SMBus/PMBus, bootloaders, and custom JTAG/SWD/SPI flashers.
- **Embedded Linux / Yocto BSP & HIL Validation:** Custom images, kernel drivers, and automated Python test pipelines.

For inquiries or a Pro GDB/ELF-mapping integration license, open an issue or reach out via GitHub profile.
