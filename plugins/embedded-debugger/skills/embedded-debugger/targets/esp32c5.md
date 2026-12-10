# Target profile: ESP32-C5 (Espressif, RISC-V, CLIC)

**Read `esp32-family.md` first.** This file is only what is specific to the C5.

Measured 2026-11-28 on an ESP32-C5NR4 module, chip revision v1.0, with ESP-IDF
v6.1.1 and esp-emu 1.3.0 (and 1.4.0 on 2026-12-05), running a U-mode trap test
(the since-deleted `Issue/` project of ESP32-S31-Protected-Mode-Sample). Only that was exercised: no GDB or OpenOCD
session has been run on this part yet.

## Connection and console `(measured)`

| Port (macOS, this board) | What it is | Use |
|---|---|---|
| `/dev/cu.usbmodem1101` | built-in USB-Serial/JTAG | flashing (`idf.py -p ... flash`) |
| `/dev/cu.usbserial-10` | external UART bridge | console, UART0 at 115200 |

`idf.py flash` over USB-JTAG reset the chip into a normal boot afterwards,
while the console port was held open, so the family file's capture recipe works
here. That is unlike the C6, where the same reset parks the chip in download
mode.

## Interrupt controller `(measured)`

A CLIC with the **standard** CSRs, `mintthresh` at `0x347` and `mintstatus` at
`0xFB1`, as IDF's `riscv/csr_clic.h` lists for the C5. Code written for the S31
ran unchanged: a private vector in CLIC mode (`mtvec` mode 3), `mcause` written
before `mstatus` because of the `mpp`/`mpie` aliasing, and the threshold raised
for the U-mode window. None of the pre-rev3 P4 differences in `esp32p4.md`
apply.

## Privilege `(measured)`

IDF 6.1.1's default PMP layout (`CONFIG_ESP_SYSTEM_MEMPROT=y`) lets U-mode
execute code in internal RAM (`0x4080xxxx`). U-mode `ecall`, an illegal
instruction and `ebreak` arrive at the firmware's vector with codes 8, 2 and 3,
and `mtval` is 0 for `ecall` and `ebreak`. The hardware stack guard left on did
not fire around those windows.

Under esp-emu the `ecall` and illegal-instruction checks match the board. The
U-mode `ebreak` ended the run in 1.3.0 and traps with code 3, as on the board,
in 1.4.0 (see the family file).

## Not yet measured

- OpenOCD board cfg, hardware trigger count, and whether `monitor reset halt`
  clears triggers.
- Memory map beyond the internal RAM addresses above.
