<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

DTC130 is a 6-bit digital-to-time converter with an on-chip measurement engine.
It occupies 2x2 Tiny Tapeout tiles (334.88 by 225.76 micrometres) and uses
digital I/O exclusively. The custom GDS integrates the R08 DTC core, A4G
phase generator, C01 controller, A0G buffers, R16 ring and capture circuit,
R04B digital backend, and startup interface.

The input is a 10-bit grouped capacitor code. For a desired 6-bit code `c`
from 0 to 63, the firmware computes
`groups = (c & 7) | (((1 << (c >> 3)) - 1) << 3)`.
The three least significant groups are binary and the seven upper groups
are thermometer coded. At a nominal 50 MHz MASTER clock, the conversion
sequence takes eight delivered phase-clock cycles (160 ns). The C01
controller handles code admission and HOLD at the defined commit phase.

R16 samples the core EVAL and OUT events into two 27-bit capture banks.
The backend processes the held digital outputs, maintains H/N/Q/L counters,
and returns a frozen snapshot with metadata and CRC. The backend
PRBS/SAFE_FALL synchronization path drives production MODE.

### Digital pin map

| Signal | DTC130 function |
| --- | --- |
| `clk` | MASTER clock, nominal 50 MHz |
| `rst_n` | Global active-low reset |
| `ena` | Tile enable |
| `ui_in[7:0]` | Group code bits 7 through 0 |
| `uio_in[1:0]` | Group code bits 9 and 8 |
| `uio_in[3:2]` | Profile or route payload during an inactive route transaction |
| `uio_in[4]` | HOLD request |
| `uio_in[5]` | Acquisition request |
| `uio_in[6]` | STEP or route strobe |
| `uio_in[7]` | REWIND or route strobe |
| `uo_out[3:0]` | Snapshot readout nibble |
| `uo_out[4]` | ACTIVE |
| `uo_out[5]` | DONE |
| `uo_out[6]` | ERROR |
| `uo_out[7]` | READY, driven by the same internal signal as DONE |
| `uio_out[7:0]`, `uio_oe[7:0]` | Driven LOW so the bidirectional pins operate as inputs |

## How to test

Use the `ME_HOST_R08_C01_RESET` firmware and host interface from the DTC130
design bundle. Its M27/Q24 configuration uses 24-bit H, 18-bit N, 24-bit Q,
and 24-bit L counters. It supports acquisition blocks up to 30,800
microseconds and uses the V5 host protocol.

1. Follow the firmware's reset sequence. Supply 4 microseconds of reset
   priming clocks, stop MASTER LOW, release `rst_n`, wait 2 microseconds,
   and restart from a LOW PIO instruction. Allow the 2 millisecond
   initialization interval.
2. To update the code, finish any acquisition, request HOLD, wait for the
   firmware's park interval, set the grouped code and profile, and release
   HOLD. Use simultaneous STEP and REWIND with the profile pins as payload
   for an inactive route transaction.
3. Raise ACQ, observe ACTIVE, and lower ACQ after the requested block.
   Keep MASTER running through DRAIN and CRC.
4. When DONE and READY are HIGH and ACTIVE is LOW, read the 64 nibbles
   twice. Compare the snapshots and validate the metadata, sequence token,
   counters, and CRC. The firmware allocates at least 100 RP2350 system
   cycles for each STEP HIGH and LOW period.

The uploaded GDS and LEF passed all 17 checks in a standalone TTSKY26d
Precheck. The DTC130 design bundle records the revision-specific physical
checks and the status of electrical qualification and board testing.
The Verilog file in `src/project.v` declares the custom GDS interface.

## External hardware

The firmware targets the Tiny Tapeout DBv3 RP2350B setup with a 4 MiB link
map. It uses the board's digital connection and a USB host interface.
