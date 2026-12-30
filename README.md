# Charan Nath Reddy Gopavaram

**VLSI Design Verification (DV) · Design for Testability (DFT)**

I’m pursuing a B.Tech in Electronics and Communication Engineering at Madanapalle Institute of Technology and Science, graduating in 2027. I’m looking for DV and DFT internships.

## Selected projects

| Project | What the simulation showed |
| --- | --- |
| [Signed Booth multiplier](https://github.com/gopavaramcharannath-cpu/booth-multiplier-verification) | Negating −32,768 exposed an overflow. After widening the accumulator and ALU to 17 bits, all 1,067 products matched the reference. |
| [UART verification](https://github.com/gopavaramcharannath-cpu/uart-verification) | All 256 byte values passed serial framing and shared-clock loopback checks. A separate receiver test rejected an invalid stop bit. |
| [Scan-chain fault injection](https://github.com/gopavaramcharannath-cpu/scan-chain-fault-injection) | A four-bit counter passed all 16 load, capture and unload patterns. The testbench detected all eight stuck-at faults modeled at the RTL register outputs. |

Each repository includes RTL, a self-checking testbench, simulation logs, waveform diagrams and instructions to reproduce the results.

## Technical skills

- **RTL design** — Verilog, finite state machines, arithmetic datapaths and shift registers
- **Verification** — SystemVerilog testbenches, boundary tests, reference comparisons and waveform analysis
- **DFT practice** — Scan shift and capture, stuck-at fault injection and detection
- **Tools** — Xilinx Vivado and Icarus Verilog

**Next learning goals** — SystemVerilog assertions, functional coverage and automatic test pattern generation (ATPG).
